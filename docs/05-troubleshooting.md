# Troubleshooting Guide

Every issue encountered during Educates deployment on AKS, how the root cause was found, and the fix applied.

## Diagnostic Commands Quick Reference

| What to check | Command |
|---|---|
| Portal status | `kubectl get trainingportal` |
| Workshop environments | `kubectl get workshopenvironment -A` |
| Active sessions | `kubectl get workshopsessions -A` |
| Portal pod logs | `kubectl logs -n <portal-ns> deployment/training-portal --tail=50` |
| Session manager logs | `kubectl logs -n educates deployment/session-manager --tail=50` |
| Session pod logs | `kubectl logs -n <w01-ns> <pod-name> -c workshop --tail=30` |
| Ingress config | `kubectl get ingress -A -o wide` |
| Check TLS cert | `kubectl get secret <name> -n <ns> -o jsonpath='{.data.tls\.crt}' \| base64 -d \| openssl x509 -noout -subject -issuer -dates` |
| Operator config | `kubectl get secret educates-config-ver-2 -n educates -o jsonpath='{.data.educates-operator-config\.yaml}' \| base64 -d` |
| Cluster events | `kubectl get events -A --field-selector type=Warning --sort-by='.lastTimestamp' \| tail -20` |

---

## Issue 1: CSRF 403 Forbidden on Portal Login

### Symptoms

Entering the portal password and clicking Submit returns a **403 Forbidden** page.

### Diagnosis

Check portal logs:

```bash
kubectl logs -n educates-cli-ui deployment/training-portal --tail=30
```

Look for:

```
WARNING:django.security.csrf - Forbidden (Origin checking failed -
https://... does not match any trusted origins.): /workshops/access/
```

Then check the protocol setting:

```bash
kubectl get deployment training-portal -n educates-cli-ui -o yaml | grep -A2 INGRESS_PROTOCOL
```

### Root cause

The portal was configured with `INGRESS_PROTOCOL=http` but accessed via HTTPS. Django's CSRF protection rejects POST requests when the origin protocol doesn't match.

This happens when:
- The ingress has TLS configured but `clusterIngress.protocol` is empty or `http`
- Someone manually added a TLS secret to the ingress without updating the operator config

### Fix

Set `clusterIngress.protocol: https` in the config and redeploy:

```yaml
clusterIngress:
  protocol: https
  tlsCertificateRef:
    name: educates-wildcard-tls
    namespace: educates-secrets
```

```bash
educates deploy-platform --config configs/educates-config-https.yaml --verbose
```

### Prevention

Always match `clusterIngress.protocol` with how users access the portal. If TLS terminates at the ingress, set `protocol: https`.

---

## Issue 2: Workshop Startup Timeout

### Symptoms

After clicking "Start workshop", a loading spinner appears for 2-5 minutes, then the portal shows: **"Startup timeout. Select a different workshop or try again."**

### Diagnosis

**Step 1 — Check if the session pod is running:**

```bash
kubectl get pods -n educates-cli-w01
kubectl get workshopsessions -A
```

If the pod is Running and the session shows Allocated, the problem is in the OAuth handshake, not pod startup.

**Step 2 — Check the session pod logs for the OAuth redirect:**

```bash
kubectl logs <session-pod> -n educates-cli-w01 -c workshop --tail=20
```

Look for the `authorization_uri` line showing the OAuth redirect URL.

**Step 3 — Check the portal logs for the timeout trigger:**

```bash
kubectl logs -n educates-cli-ui deployment/training-portal --tail=20
```

Look for:

```
GET /workshops/session/<name>/delete/?notification=startup-timeout
```

This confirms the browser-side polling timed out.

### Root cause

The startup timeout is tracked **client-side in JavaScript**. The browser polls the session URL. The OAuth handshake requires the browser to follow redirects between the portal and session domains:

```
Browser → https://portal/oauth2/authorize/
       → https://session/oauth_callback?code=XXX
       → https://session/ (workshop loads)
```

If the browser doesn't trust the TLS certificate for **any** domain in this chain, it silently blocks the redirect. The polling never completes, and the timeout fires.

**Self-signed certificates cause this** because:
- Each session gets a unique subdomain
- The browser needs to trust all subdomains during the redirect chain
- Self-signed certs (including Azure Key Vault "Self" issuer certs) are not trusted by browsers
- Accepting a cert warning for one domain doesn't help because the redirect to a different subdomain triggers a new warning that can't be displayed during a redirect

### Fix

Use a **publicly trusted wildcard certificate** from Let's Encrypt. See [Enabling HTTPS](03-enabling-https.md).

### What doesn't work

| Approach | Why it fails |
|---|---|
| Self-signed cert (openssl) | Browser blocks redirect chain silently |
| Azure Key Vault "Self" issuer | Same — still self-signed |
| Manually accepting cert warnings | Redirect happens too fast; different subdomain per session |
| Single-domain cert (e.g., `CN=smart-nextgen.com`) | Doesn't cover `*.educates.smart-nextgen.com` |
| Injecting CA cert into session pods | The bottleneck is the browser, not the pods |

---

## Issue 3: WorkshopEnvironment Stuck "Not Yet Ready"

### Symptoms

The portal shows a workshop in the catalog, but its status indicator is yellow/orange. Portal logs show:

```
INFO:educates:Workshop environment educates-cli-w02 not yet ready to be used.
```

This message repeats every minute indefinitely.

### Diagnosis

Check the session manager logs for errors:

```bash
kubectl logs -n educates deployment/session-manager --tail=50 | grep -i "error\|w02"
```

Look for Python tracebacks. In our case:

```
ERROR:kopf.objects:Handler 'workshop_environment_create' failed with an exception.
    applications = Applications(workshop_spec["session"].get("applications", {}))
KeyError: 'session'
```

Compare the workshop definition with a working one:

```bash
kubectl get workshop <broken-workshop> -o yaml
kubectl get workshop <working-workshop> -o yaml
```

### Root cause

The workshop definition used the old eduk8s v1 format (`spec.content.image`) which doesn't have a `spec.session` section. Educates 3.x requires `spec.session` and throws a `KeyError` when it's missing.

### Fix

Rewrite the workshop in v3.x format. The key addition is `spec.session`:

```yaml
spec:
  session:
    applications:
      terminal:
        enabled: true
      editor:
        enabled: true
  workshop:
    image: ghcr.io/your-org/your-workshop:latest    # not spec.content.image
```

Or remove the incompatible workshop from the TrainingPortal if you don't need it.

---

## Issue 4: Pod Stuck in ContainerCreating (Secret Not Found)

### Symptoms

The training portal pod is stuck in `ContainerCreating`:

```bash
kubectl get pods -n educates-cli-ui
# STATUS: ContainerCreating for several minutes
```

### Diagnosis

Describe the pod:

```bash
kubectl describe pod <pod-name> -n educates-cli-ui | tail -10
```

Look for:

```
Warning  FailedMount  MountVolume.SetUp failed for volume "ingress-ca" :
  secret "educates.smart-nextgen.com-ca" not found
```

### Root cause

When `clusterIngress.caCertificate` is configured in the operator, pod specs include a volume mount for a CA secret named `{domain}-ca`. This secret must exist in every namespace where pods run.

Educates **dynamically creates and destroys namespaces** (`*-ui`, `*-w01`) on every TrainingPortal lifecycle event. Secrets manually created in these namespaces are wiped.

### Fix

For self-signed certs: manually create the CA secret in the namespace, then delete the stuck pod:

```bash
kubectl create secret generic "educates.smart-nextgen.com-ca" \
  -n educates-cli-ui --from-file=ca.crt=ca.pem

kubectl delete pod <stuck-pod> -n educates-cli-ui
```

**Better fix:** Use a publicly trusted cert (Let's Encrypt) so no CA injection is needed. Remove the `caCertificate` section from the config entirely.

### Prevention

Never manually create secrets in educates-managed namespaces. Use `educates-secrets` for persistent storage, and configure the operator to handle distribution via `tlsCertificateRef`.

---

## Issue 5: Portal URL / Hostname Mismatch

### Symptoms

The portal is accessible at one URL but redirects or OAuth callbacks point to a different hostname, causing errors.

### Diagnosis

Compare the ingress host with the deployment config:

```bash
kubectl get ingress -n educates-cli-ui
kubectl get deployment training-portal -n educates-cli-ui -o yaml | grep PORTAL_HOSTNAME
```

### Root cause

The ingress hostname was manually set to `educates-cli-ui.smart-nextgen.com` but the operator config had `domain: educates.smart-nextgen.com`, making the expected hostname `educates-cli-ui.educates.smart-nextgen.com`.

### Fix

Always use the URL from `kubectl get trainingportal`. Don't manually create or modify ingresses managed by educates.

### Prevention

The operator generates hostnames as `{resource-name}.{clusterIngress.domain}`. Set the domain correctly in the config and let the operator manage ingresses.

---

## Issue 6: Stale PersistentVolumes After Repeated Recreations

### Symptoms

Warning events in the cluster about volumes that can't be deleted:

```
Warning  VolumeFailedDelete  persistentvolume/pvc-xxx is still attached to node aks-xxx
```

### Diagnosis

```bash
kubectl get events -A --field-selector type=Warning | grep Volume
kubectl get pv | grep educates
```

### Root cause

Each TrainingPortal creates a PVC for the portal's SQLite database. Rapid delete/recreate cycles leave orphaned PVs still attached to nodes. The Azure disk detach operation races with new PVC creation.

### Fix

```bash
# Delete orphaned PVs
kubectl get pv | grep -i educates | awk '{print $1}' | xargs -r kubectl delete pv
```

### Prevention

Wait for namespace deletion to fully complete (check with `kubectl get ns | grep educates`) before recreating a TrainingPortal. Avoid rapid delete/recreate cycles.

---

## General Tips

1. **Start with HTTP** — verify workshops work before adding HTTPS. Many HTTPS issues are hard to diagnose when the basic flow hasn't been validated.

2. **Never modify operator resources directly** — don't edit the `educates-config-ver-2` secret, deployment env vars, or ingresses manually. Always use `educates deploy-platform --config` to make changes.

3. **Check logs in this order:**
   - Portal logs (`deployment/training-portal` in `*-ui` namespace) — login issues, session allocation
   - Session manager logs (`deployment/session-manager` in `educates` namespace) — workshop environment creation, operator errors
   - Session pod logs (`-c workshop` in `*-w01` namespace) — OAuth flow, runtime errors

4. **The `educates-secrets` namespace persists** — put shared secrets (TLS certs) there. Dynamic namespaces (`*-ui`, `*-w01`) get destroyed on portal deletion.

5. **Wildcard DNS is mandatory** — every session gets a unique subdomain. Without wildcard DNS, sessions are unreachable.
