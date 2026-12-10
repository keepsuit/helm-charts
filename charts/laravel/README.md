# Laravel Helm chart

A Helm chart for deploying Laravel applications and related workloads.

## Requirements

- Helm 3
- A Kubernetes cluster configured in the current context
- A Docker image compatible with the selected workload
- A values file containing global.image.repository and global.image.tag

The chart does not build or provide the application Docker image. The image must contain Laravel and its corresponding entrypoint.

## Installation

Create a values.yaml file:

~~~
global:
  image:
    repository: ghcr.io/example/my-laravel-app
    tag: "1.2.3"
    pullPolicy: IfNotPresent

app:
  port: 8080
  healthCheck:
    path: /up
    port: 8080
  resources:
    requests:
      cpu: 100m
      memory: 256Mi
    limits:
      cpu: 1
      memory: 1Gi
~~~

Install the chart:

~~~
helm upgrade --install my-laravel ./charts/laravel \
  --namespace my-laravel \
  --create-namespace \
  --values values.yaml
~~~

For a chart published in a Helm repository, replace ./charts/laravel with the configured repository reference.

## Configuration

### Application

The app section configures the main Deployment, Service, and health checks:

~~~
app:
  enabled: true
  replicas: 2
  port: 8080
  service:
    enabled: true
    type: ClusterIP
    port: 80
  healthCheck:
    enabled: true
    path: /up
    port: 8080
    initialDelaySeconds: 30
    periodSeconds: 30
    timeoutSeconds: 5
    failureThreshold: 3
  autoscaling:
    enabled: false
    minReplicas: 1
    maxReplicas: 10
    targetCPUUtilizationPercentage: 60
~~~

The chart uses the configured health check endpoint for the application's startup, readiness, and liveness probes. Startup allows up to two minutes for a cold boot; readiness starts immediately and checks every five seconds, while liveness keeps the configured timings. The endpoint should therefore be lightweight and reliable.

Customize `app.startupProbe`, `app.readinessProbe`, and `app.livenessProbe` independently.
Omitted or `null` values retain the generated probe; `false` disables that probe. An object
overrides its fields. Timing-only overrides retain the generated check, while an `httpGet`,
`exec`, `tcpSocket`, or `grpc` handler replaces it entirely. Specify at most one handler.
`app.healthCheck.enabled: false` disables all three probes, including in Octane mode.
Octane's generated probes use `php artisan octane:status` instead of an HTTP endpoint.

For a slow startup script, increase the overall startup budget rather than only the timeout
of an individual check:

~~~yaml
app:
  startupProbe:
    periodSeconds: 5
    failureThreshold: 120 # approximately ten minutes to complete initialization
    timeoutSeconds: 5
  progressDeadlineSeconds: 900
~~~

Readiness and liveness probes wait until startup succeeds. `progressDeadlineSeconds` controls
when Kubernetes reports a stalled rollout; omitted or `null` uses its 600-second default.
Also increase the deployment tool's timeout, for example `helm upgrade --install ... --wait
--timeout 15m`, to cover initialization and rollout time.

To check application readiness over HTTP even when Octane is enabled:

~~~yaml
app:
  readinessProbe:
    httpGet:
      path: /up
      port: http
~~~

Use a lightweight application route for readiness. Server Side Up's `/healthcheck` responds
directly from Caddy and does not verify that a Laravel worker can serve requests.

Application pods use a default topology spread constraint across `kubernetes.io/hostname` with `maxSkew: 1`, `whenUnsatisfiable: ScheduleAnyway`, and `nodeTaintsPolicy: Honor`. Override `app.topologySpreadConstraints` when needed; worker deployments do not receive this default.

### Environment variables and Secrets

Environment variables can be defined globally or for an individual workload:

~~~
global:
  env:
    - name: APP_ENV
      value: production
  envFrom:
    - secretRef:
        name: my-laravel-secrets

app:
  env:
    - name: LOG_CHANNEL
      value: stderr
~~~

Global environment variables are applied to the chart workloads. Chart-owned variables such as `APP_VERSION` and `CONTAINER_ROLE` cannot be overridden through `env`.

`APP_VERSION` defaults to `global.image.tag`; set `global.appVersion` when the released app version differs from the image tag (e.g. tags are commit shas):

~~~
global:
  appVersion: "v1.4.2"
~~~

To mount files from a Secret:

~~~
global:
  secretVolumes:
    - name: my-secret
      mountPath: /var/www/html/storage
      items:
        - key: credentials.json
          path: credentials.json
~~~

### Workers

Workers are defined in the workers array. Supported types are queue, horizon, scheduler, and combined:

~~~
global:
  workerCommand:
    useWrapper: true
    binary: docker-laravel-worker

workers:
  - name: default
    type: queue
    enabled: true
    replicas: 2
    queue: default
    queueOptions:
      sleep: 3
      tries: 3
      timeout: 90
      maxTime: 3600
    # omit to inherit workerResources.queue (see values.yaml)
    resources:
      requests:
        cpu: 25m
        memory: 256Mi
      limits:
        cpu: 500m
        memory: 768Mi

  - name: horizon
    type: horizon
    enabled: true
    replicas: 1
~~~

The combined type requires global.workerCommand.useWrapper: true. Commands are passed as arguments to the image entrypoint.

On SIGTERM `queue:work` finishes the current job and exits. Queue and combined workers get
`terminationGracePeriodSeconds` set to their effective `--timeout` plus 30 seconds (Laravel's
default timeout is 60), so a deploy or an eviction does not kill a job mid-run. Raise it on the
worker for jobs that set a longer `$timeout` than the worker's. Horizon, scheduler and workers with
`timeout: 0` keep the Kubernetes default of 30 seconds unless the worker sets
`terminationGracePeriodSeconds`. When it drains a node, the cluster autoscaler waits at most its
`--max-graceful-termination-sec` (600 by default).

### Queue autoscaling with KEDA

Workers of type queue and horizon can scale on queue depth instead of CPU, down to zero
replicas. This needs [KEDA](https://keda.sh) installed in the cluster and an image that
serves `GET /_metrics/queue-size` on port 8081.

Enable the endpoint, then switch the worker to the keda mode:

~~~
global:
  metrics:
    enabled: true

workers:
  - name: default
    type: queue
    queue: default
    autoscaling:
      enabled: true
      mode: keda
      minReplicas: 0     # default for mode keda
      maxReplicas: 5
      targetValue: 10    # queue depth per replica
      cooldownPeriod:    # seconds idle before scaling to zero, KEDA default is 300
~~~

global.metrics.enabled adds container port 8081 to the app pods, labels them
laravel.keepcloud.io/metrics: "true", and renders a dedicated <release>-metrics Service.
The ScaledObject polls that Service. For queue workers the worker queue is passed through
as ?queues=..., so the scaler counts exactly the queues the worker consumes; horizon workers
send no parameter and the endpoint discovers the queues from the horizon config.

Constraints, all enforced at render time:

- mode: keda requires global.metrics.enabled and app.enabled. The endpoint is served by the
  app pods, so a release without a web tier has nothing to poll.
- Only queue and horizon workers. Scheduler and combined workers cannot autoscale at all.
- mode: keda replaces the HorizontalPodAutoscaler, it is never rendered alongside one.

Workers in keda mode that scale to zero (minReplicas: 0) carry the
`cluster-autoscaler.kubernetes.io/safe-to-evict: "false"` pod annotation: they only run while the
queue has work, so the cluster autoscaler does not evict them mid-job to remove a node. Set the
annotation in the worker's podAnnotations to override it. It does not stop spot interruptions.

If the metrics endpoint fails, the ScaledObject falls back to 1 replica after 3 consecutive
failures, so a broken metric leaves a worker running rather than a queue unattended.

KEDA does not document whether this fallback also applies while a worker sits at zero
replicas. Verify it on the first app you roll this out to: with the worker scaled to zero and
a job queued, delete the app pods and confirm a worker still starts. If it does not, keep
minReplicas: 1 on any queue where a stall is not acceptable, queue-depth scaling is still a
better signal than CPU.

### FrankenPHP and Octane

To use Laravel Octane:

~~~
app:
  octane:
    enabled: true
    workers: auto
    logLevel: info
    extraArgs:
      - --max-requests=500
~~~

`app.octane.extraArgs` appends each string as a separate argument without shell expansion.
It supports server-specific options without duplicating Octane's options in the chart.
For example, use `--rr-config=/app/.rr.yaml` for RoadRunner or `--task-workers=2` for Swoole.
Avoid duplicating the chart-generated port, host, workers, and log-level options. Configure
`OCTANE_SERVER` in Laravel so startup, status probes, and the stop hook use the same server.
The image must include the selected server and any referenced configuration files.

With Server Side Up's FrankenPHP image, use `--caddyfile=/etc/frankenphp/Caddyfile` unless
your image already supplies it. Keep `CADDY_HTTP_PORT` aligned with `app.port`.

Always configure resources and health checks according to the number of threads/workers and the container memory limit.

### Reverb

Enable Reverb with a dedicated Deployment and Service:

~~~
reverb:
  enabled: true
  replicas: 1
  port: 8080
  service:
    enabled: true
    type: ClusterIP
    port: 8080
~~~

### Ingress

Ingress routes are configured through routing.ingress.routes:

~~~
routing:
  ingress:
    enabled: true
    className: nginx
    annotations:
      nginx.ingress.kubernetes.io/from-to-www-redirect: "true"
    routes:
      - service: app
        host: example.com
        paths:
          - path: /
            pathType: Prefix
    tls:
      - example.com
~~~

Routes can target the app or reverb Service.

### Gateway API

`routing.gateway` renders Gateway API `HTTPRoute`s, as an alternative or a companion to the
Ingress. By default (`listenerSet.create: true`) the chart also renders a `ListenerSet` that adds one HTTPS
listener per route and redirect host to a shared Gateway; cert-manager issues a single
`<fullname>-tls` certificate for all of them from the ListenerSet annotation:

~~~yaml
routing:
  gateway:
    enabled: true
    routes:
      - service: app
        host: example.com
        paths:
          - path: /
            pathType: Prefix
    redirects:
      - from: www.example.com
        to: example.com
    listenerSet:
      parentRef:
        name: traefik-gateway
        namespace: traefik
      port: 8443
      annotations:
        cert-manager.io/cluster-issuer: letsencrypt
~~~

HTTPRoutes are named after their position in `routes`, so reordering the list recreates them.
Routes target the app or reverb Service, one HTTPRoute per entry. `paths` defaults to a `/` prefix;
`pathType` is `Prefix` (default) or `Exact`. Each redirect answers
the `from` host with a 301 to `https://` and the `to` host, keeping path and query; a host cannot be both
routed and redirected.

A route's `rules` are appended to its HTTPRoute as given, after the rule built from `paths`;
`backendRefs` defaults to the route's Service. With `extraObjects`, which renders any manifest
as given, the release can also carry what the rules reference. For example, a Traefik rate limit for
one crawler:

~~~yaml
routing:
  gateway:
    routes:
      - service: app
        host: example.com
        rules:
          - matches:
              - path: { type: PathPrefix, value: / }
                headers:
                  - name: User-Agent
                    type: RegularExpression
                    value: ".*meta-externalads.*"
            filters:
              - type: ExtensionRef
                extensionRef: { group: traefik.io, kind: Middleware, name: ratelimit-crawler }
extraObjects:
  - apiVersion: traefik.io/v1alpha1
    kind: Middleware
    metadata:
      name: ratelimit-crawler
    spec:
      rateLimit:
        average: 3 # per Traefik replica
        burst: 10
        sourceCriterion:
          requestHost: true
~~~

A rule with more header matches takes precedence over one with the same path and fewer, so the
crawler rule wins over the main one. `ExtensionRef` only references objects in the route's namespace.

With `listenerSet.create: false`, the HTTPRoutes attach to `routing.gateway.parentRefs`, e.g. a
Gateway whose listeners and certificates are managed elsewhere.

Cluster requirements for the ListenerSet:

- Gateway API v1.5+ CRDs (`ListenerSet` in the standard channel).
- The parent Gateway allows ListenerSets from the release namespace (`spec.allowedListeners`).
- `port` is a port the controller listens on for HTTPS; with Traefik, the `websecure`
  entrypoint port (8443 in the Traefik Helm chart), not the Service port.
- cert-manager 1.20+ with `config.gatewayAPI.enableListenerSet` and the `ListenerSets` feature
  gate (alpha in 1.21).
- Only HTTPS listeners are rendered: the HTTP to HTTPS redirect is left to the controller,
  e.g. a Traefik entrypoint redirection on `web`.

`routing.ingress` and `routing.gateway` cannot be enabled together. With Traefik, a host on
both an Ingress and a ListenerSet ends up routed by the Ingress while the ListenerSet certificate
is served. Switch an app in one release: disable `routing.ingress` and enable
`routing.gateway`. The ListenerSet reuses the `<fullname>-tls` secret the Ingress left behind,
so cert-manager does not need to issue a new certificate.

### Pre-deploy hooks

To run checks before Helm upgrades the application, enable the pre-deploy hook.
Helm waits for the Job to complete; a failed command fails the Helm operation.
On the first install the Job runs after the release resources are created, because it needs the
release service account; the application can start before the commands complete:

~~~yaml
hooks:
  preDeploy:
    enabled: true
    commands:
      - php artisan about
      - php artisan migrate:status
~~~

The hook uses the configured application image, environment, `envFrom`, and global secret
volumes. Commands run in order and stop at the first failure.

### Post-deploy hooks

To run commands after deployment:

~~~
hooks:
  postDeploy:
    enabled: true
    commands:
      - php artisan migrate --force -n
      - php artisan db:seed --force -n
~~~

## Validation and rendering

Lint the chart:

~~~
helm lint ./charts/laravel -f values.yaml
~~~

Render manifests without applying them:

~~~
helm template my-laravel ./charts/laravel \
  --namespace my-laravel \
  --values values.yaml
~~~

Render manifests to a directory for inspection:

~~~
helm template my-laravel ./charts/laravel \
  --namespace my-laravel \
  --values values.yaml \
  --output-dir ./rendered
~~~

## Release management

~~~
helm list --namespace my-laravel
helm get values my-laravel --namespace my-laravel
helm get manifest my-laravel --namespace my-laravel
kubectl get deploy,svc,ingress --namespace my-laravel
~~~

Upgrade the release after changing the values:

~~~
helm upgrade my-laravel ./charts/laravel \
  --namespace my-laravel \
  --values values.yaml
~~~

Remove the release:

~~~
helm uninstall my-laravel --namespace my-laravel
~~~

## References

- [Default values](values.yaml)
- [Values schema](values.schema.json)
- [Changelog and version 0.7 migration guide](CHANGELOG.md)
- [Debug configuration](debug_values.yaml)
