# Managing Workshops

How to deploy, update, remove, and create custom workshops in Educates 3.7.1.

## Deploying a workshop

### From a remote URL

```bash
educates deploy-workshop \
  -f https://github.com/educates/lab-k8s-fundamentals/releases/latest/download/workshop.yaml
```

This creates both the Workshop resource and a TrainingPortal (or adds to an existing one).

### From a local file

```bash
educates deploy-workshop -f workshop.yaml
```

### Using kubectl directly

```bash
kubectl apply -f workshop.yaml
```

Note: Using `kubectl apply` only creates the Workshop resource. You still need to create a TrainingPortal to make it accessible.

## Listing workshops

```bash
# Via educates CLI
educates list-workshops

# Via kubectl
kubectl get workshops
kubectl get trainingportal
kubectl get workshopenvironment -A
```

## Viewing portal credentials

```bash
educates view-credentials
# or
kubectl get trainingportal educates-cli
```

## Removing a workshop

```bash
educates delete-workshop --name <workshop-name>
```

Or remove it from the TrainingPortal spec:

```bash
kubectl edit trainingportal educates-cli
# Remove the workshop entry from spec.workshops[]
```

## Active sessions

```bash
# List all sessions
kubectl get workshopsessions -A

# Session details
kubectl get pods -n educates-cli-w01
```

## Workshop Definition Format (v3.x)

Educates 3.7.1 requires workshops to follow the v3.x spec format. The key requirement is the `spec.session` section.

### Minimal workshop

```yaml
apiVersion: training.educates.dev/v1beta1
kind: Workshop
metadata:
  name: my-workshop
spec:
  title: "My Workshop"
  description: "A description of the workshop."
  session:
    applications:
      terminal:
        enabled: true
  workshop:
    image: ghcr.io/your-org/your-workshop:latest
```

### Full-featured workshop

```yaml
apiVersion: training.educates.dev/v1beta1
kind: Workshop
metadata:
  name: my-full-workshop
spec:
  title: "Full Workshop"
  description: "A workshop with all features enabled."
  version: "1.0"
  session:
    applications:
      terminal:
        enabled: true
        layout: split           # split | lower
      editor:
        enabled: true
      console:
        enabled: true
      slides:
        enabled: true
        reveal.js:
          version: 3.x
    namespaces:
      budget: medium            # small | medium | large | x-large | xx-large
      security:
        policy: restricted      # restricted | baseline | privileged
  workshop:
    files:
    - image:
        url: ghcr.io/your-org/workshop-files:1.0
      includePaths:
      - /workshop/**
      - /templates/**
      path: .
```

### Key spec fields

| Field | Required | Purpose |
|---|---|---|
| `spec.session` | Yes (v3.x) | Defines applications and namespace config |
| `spec.session.applications` | Yes | Which tools are available (terminal, editor, console) |
| `spec.session.namespaces.budget` | No | Resource quota for user namespace |
| `spec.workshop.files` | No | Workshop content from an OCI image |
| `spec.workshop.image` | No | Custom base image for the session pod |

### Common mistake: old eduk8s format

This format does **not** work with Educates 3.x:

```yaml
# WRONG — eduk8s v1 format
spec:
  content:
    image: ghcr.io/old/workshop:latest
```

The operator will throw `KeyError: 'session'` and the workshop environment will never become ready.

## TrainingPortal configuration

### Registration types

| Type | Behavior |
|---|---|
| `anonymous` | Anyone can access with the portal password |
| `one-step` | Users register with just a password |
| `none` | Registration disabled — admin only |

```bash
# Change registration type
kubectl patch trainingportal educates-cli --type merge \
  -p '{"spec":{"portal":{"registration":{"type":"none"}}}}'
```

### Session limits

```yaml
spec:
  portal:
    sessions:
      maximum: 10          # total concurrent sessions across all workshops
  workshops:
  - name: my-workshop
    expires: 120m          # session auto-expires
    orphaned: 10m          # idle session cleanup
    overdue: 5m            # grace period after expiry
    initial: 0             # pre-created sessions at startup
    reserved: 2            # sessions kept warm and ready
```

### Adding a workshop to an existing portal

```bash
kubectl patch trainingportal educates-cli --type json -p '[
  {"op": "add", "path": "/spec/workshops/-", "value": {
    "name": "new-workshop",
    "expires": "60m",
    "orphaned": "5m",
    "overdue": "5m"
  }}
]'
```
