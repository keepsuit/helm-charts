# Changelog

## 0.2.1

### Features

- `routing.gateway.routes[].rules`: extra HTTPRoute rules appended after the one built from
  `paths`, e.g. a header match with an `ExtensionRef` filter; `backendRefs` defaults to the
  app Service.
- `routing.gateway.routes[].paths` is optional and defaults to a `/` prefix.
- `extraObjects`: manifests rendered as given, e.g. a Traefik Middleware referenced by a rule.

## 0.2.0

### Features

- Added Gateway API routing under `routing.gateway`: one HTTPRoute per route, 301 host
  redirects (e.g. www to non-www), and a ListenerSet (on by default, `listenerSet.create`) with an HTTPS listener per host
  whose certificate cert-manager issues into `<fullname>-tls`, the Ingress secret. With
  `listenerSet.create: false`, the HTTPRoutes attach to `routing.gateway.parentRefs`. `routing.ingress` and
  `routing.gateway` cannot be enabled together.

## 0.1.1

### Features

- Added `hostAliases` on `global` and on every workload (app, workers, CronJobs, hooks),
  replaced by the workload's like `dnsConfig`.

## 0.1.0

### Features

- First release: an HTTP Deployment and Service for stateless apps on any runtime, with
  workers, CronJobs, pre/post-deploy hooks, Ingress, HPA, PodDisruptionBudget, optional
  metrics Service and ServiceMonitor, and the Node-only `NODE_OPTIONS` memory helper.
  Values follow the Laravel chart 0.7 layout.
