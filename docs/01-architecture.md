# Educates Architecture

How the Educates Training Platform works — components, custom resources, namespace lifecycle, and request flows.

## What is Educates?

Educates is a Kubernetes-native platform for delivering interactive workshops. Each user gets an isolated environment with a browser-based terminal, code editor, and workshop instructions — all running as pods in the cluster.

## Platform Components

When you run `educates deploy-platform`, these components are installed in the `educates` namespace:

| Component | Pod | Purpose |
|---|---|---|
| Session Manager | `session-manager` | The operator — watches custom resources, creates namespaces, deploys session pods |
| Secrets Manager | `secrets-manager` | Copies TLS secrets from `educates-secrets` into dynamic workshop namespaces |
| Image Puller | `image-puller` (DaemonSet) | Pre-pulls workshop base images to every node for faster session startup |

Supporting namespaces:

| Namespace | Lifecycle | Purpose |
|---|---|---|
| `educates` | Permanent | Operator components |
| `educates-secrets` | Permanent | Shared secrets (TLS certs) — survives platform reconfigs |
| `kyverno` | Permanent | Policy engine for workshop security |

## Custom Resources

Educates uses a hierarchy of Kubernetes custom resources:

```
Workshop (cluster-scoped)
  └── defines workshop content, applications, and behavior

TrainingPortal (cluster-scoped)
  └── entry point — references one or more Workshops
  └── creates:
       ├── Namespace: {portal-name}-ui
       │    └── training-portal pod (Django app)
       │    └── Ingress: {portal-name}-ui.{domain}
       │
       └── WorkshopEnvironment (per workshop)
            └── creates:
                 ├── Namespace: {portal-name}-w01, w02, ...
                 │
                 └── WorkshopSession (per user, on demand)
                      └── creates:
                           ├── Session pod (terminal + editor + instructions)
                           └── Ingress: {session-name}.{domain}
```

### Workshop

Defines **what** a workshop is — its content, which applications are enabled, and how sessions behave.

```yaml
apiVersion: training.educates.dev/v1beta1
kind: Workshop
metadata:
  name: lab-k8s-fundamentals
spec:
  title: "Kubernetes Fundamentals"
  description: "An interactive workshop on Kubernetes fundamentals."
  session:                          # REQUIRED in v3.x
    applications:
      terminal:
        enabled: true
        layout: split
      editor:
        enabled: true
      console:
        enabled: true
    namespaces:
      budget: medium                # resource quota for user namespace
      security:
        policy: restricted
  workshop:
    files:                          # workshop content
    - image:
        url: ghcr.io/educates/lab-k8s-fundamentals-files:8.4
      includePaths:
      - /workshop/**
      path: .
```

**Key rule:** The `spec.session` section is **required** in Educates 3.x. Workshops using the old `spec.content.image` format (from eduk8s v1) will fail with `KeyError: 'session'`.

### TrainingPortal

Defines **how** workshops are delivered — the portal UI, authentication, session limits.

```yaml
apiVersion: training.educates.dev/v1beta1
kind: TrainingPortal
metadata:
  name: educates-cli
spec:
  portal:
    password: "portal-password"
    registration:
      type: anonymous              # anonymous | one-step | none
    sessions:
      maximum: 5                    # max concurrent sessions across all workshops
  workshops:
  - name: lab-k8s-fundamentals     # must match a Workshop resource name
    expires: 60m                    # session auto-expires after this
    orphaned: 5m                    # idle session cleanup
    overdue: 5m                     # grace period after expiry
    reserved: 0                     # pre-warmed sessions
```

### WorkshopEnvironment (auto-managed)

Created automatically by the TrainingPortal operator. One per workshop. Manages capacity and the workshop namespace. You don't create these directly.

### WorkshopSession (auto-managed)

Created automatically when a user clicks "Start workshop". One per user. Creates the session pod and ingress. Deleted when the session expires or the user finishes.

## Namespace Lifecycle

This is critical to understand for troubleshooting:

```
TrainingPortal created
  → educates-cli-ui namespace created (portal pod + ingress)
  → educates-cli-w01 namespace created (for workshop 1 sessions)
  → educates-cli-w02 namespace created (for workshop 2 sessions)

TrainingPortal deleted
  → educates-cli-ui namespace DELETED (all pods, secrets, PVCs gone)
  → educates-cli-w01 namespace DELETED
  → educates-cli-w02 namespace DELETED

educates-secrets namespace: SURVIVES portal deletion
```

**Important:** Any secrets you manually create in `*-ui` or `*-w01` namespaces will be destroyed when the TrainingPortal is deleted. Only `educates-secrets` persists.

The `secrets-manager` component automatically copies TLS secrets referenced by `clusterIngress.tlsCertificateRef` from `educates-secrets` into the dynamic namespaces when they are created.

## Session Startup Flow

What happens when a user clicks "Start workshop":

```
1. Browser → POST to portal (start workshop)
2. Portal creates WorkshopSession resource
3. Session Manager sees the WorkshopSession, creates:
   - Deployment (session pod with terminal, editor, gateway)
   - Service
   - Ingress ({session-name}.{domain})
4. Portal redirects browser to session URL
5. Session gateway does OAuth handshake:
   a. Browser → GET {session}/oauth_handshake
   b. Gateway redirects browser → {portal}/oauth2/authorize/
   c. Portal authenticates, redirects browser → {session}/oauth_callback?code=XXX
   d. Gateway exchanges code for token via internal HTTP → {portal-service}/oauth2/token/
6. Session loads in the browser (instructions + terminal + editor)
```

**Why HTTPS matters here:** Steps 5b and 5c pass through the browser. If the browser doesn't trust the TLS certificate for either the portal or session domain, it silently blocks the redirect and the session times out.

## Ingress Architecture

Every educates component gets its own ingress:

| Ingress | Namespace | Hostname | Purpose |
|---|---|---|---|
| Portal | `{portal}-ui` | `{portal}-ui.{domain}` | Portal web UI |
| Session | `{portal}-w01` | `{session-name}.{domain}` | User's workshop session |
| Console | `{portal}-w01` | `console-{session-name}.{domain}` | Kubernetes dashboard |
| Editor | `{portal}-w01` | `editor-{session-name}.{domain}` | VS Code editor |

This is why **wildcard DNS** (`*.{domain}`) is required — every session creates unique subdomains.

## Configuration Flow

```
educates-config.yaml (your config file)
  → educates deploy-platform
    → ConfigMap: educates-config (namespace: educates)
    → Secret: educates-config-ver-N (namespace: educates, mounted by session-manager)
      → session-manager reads config and creates resources accordingly
```

**Never modify the secret or configmap directly.** Always use `educates deploy-platform --config` to update configuration.

## Session Pod Anatomy

Each workshop session runs a single pod with these containers:

| Container | Purpose |
|---|---|
| `workshop` (main) | Runs supervisord managing: gateway (Node.js OAuth + proxy), terminal (ttyd), editor (code-server), console (k8s dashboard) |

The gateway container handles:
- OAuth authentication with the portal
- Proxying requests to terminal, editor, and console
- Serving workshop instructions (rendered markdown)
- Activity heartbeats (keeps the session alive)
