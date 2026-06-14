# Deployment Guide — Educates 3.7.1 on AKS

Step-by-step guide to deploy Educates from scratch on an Azure Kubernetes Service cluster.

## Prerequisites

| Requirement | Details |
|---|---|
| AKS cluster | Running, accessible via `kubectl` |
| Azure DNS zone | Configured for your domain |
| `az` CLI | Authenticated, correct subscription selected |
| `kubectl` | Connected to the AKS cluster |
| `helm` | For installing cert-manager (HTTPS only) |

## Step 1 — Install the Educates CLI

```bash
curl -Lo educates \
  "https://github.com/educates/educates-training-platform/releases/download/3.7.1/educates-linux-amd64"

# Verify it's a valid binary
file educates    # must return "ELF 64-bit"

chmod +x educates
sudo mv educates /usr/local/bin/
educates version  # should print: 3.7.1
```

> **Azure Cloud Shell:** Use `~/bin/` instead of `/usr/local/bin/`:
> ```bash
> mkdir -p ~/bin && mv educates ~/bin/
> echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc && source ~/.bashrc
> ```

## Step 2 — Connect to the AKS cluster

```bash
az account set --subscription <subscription-id>
az aks get-credentials --resource-group <resource-group> --name <cluster-name>
kubectl get nodes   # verify connectivity
```

## Step 3 — Identify the ingress controller

```bash
kubectl get ingressclass
kubectl get svc -A | grep LoadBalancer
```

Note the **ingress class name** and the **external IP**. For AKS with App Routing:
- Ingress class: `webapprouting.kubernetes.azure.com`
- External IP: shown in the LoadBalancer service output

## Step 4 — Configure wildcard DNS

Every workshop session gets a unique subdomain, so wildcard DNS is required.

```bash
az network dns record-set a add-record \
  --resource-group <resource-group> \
  --zone-name <dns-zone> \
  --record-set-name "*.educates" \
  --ipv4-address <ingress-external-ip>
```

Verify:

```bash
az network dns record-set a list \
  --resource-group <resource-group> \
  --zone-name <dns-zone> -o table
```

Test resolution:

```bash
nslookup test.educates.<dns-zone>
# Should resolve to the ingress external IP
```

## Step 5 — Create the platform configuration

### Option A: HTTP only (simplest, good for dev/testing)

Use `configs/educates-config-http.yaml`:

```yaml
clusterInfrastructure:
  provider: generic

clusterIngress:
  domain: educates.<your-dns-zone>
  class: webapprouting.kubernetes.azure.com

clusterPackages:
  contour:
    enabled: false
  kyverno:
    enabled: true
```

### Option B: HTTPS with Let's Encrypt (production)

Follow [Enabling HTTPS](03-enabling-https.md) first, then use `configs/educates-config-https.yaml`:

```yaml
clusterInfrastructure:
  provider: generic

clusterIngress:
  domain: educates.<your-dns-zone>
  class: webapprouting.kubernetes.azure.com
  protocol: https
  tlsCertificateRef:
    name: educates-wildcard-tls
    namespace: educates-secrets

clusterPackages:
  contour:
    enabled: false
  kyverno:
    enabled: true
```

### Configuration notes

- `provider: generic` — AKS is not a built-in Educates provider (built-in providers are EKS, GKE, Kind, vCluster)
- `contour: enabled: false` — AKS already provides an ingress controller via App Routing; installing Contour would conflict
- `kyverno: enabled: true` — required for workshop security policies (namespace isolation, ingress validation)
- `class:` must exactly match the AKS ingress class name; omitting it causes Educates to fall back to `sslip.io` domains

## Step 6 — Deploy the platform

```bash
educates deploy-platform --config configs/educates-config-http.yaml --verbose
```

Wait for the output:

```
Educates has been installed successfully
```

Verify:

```bash
# Namespaces created
kubectl get ns | grep educates
# Expected: educates, educates-secrets

# All pods running
kubectl get pods -n educates
# Expected: session-manager, secrets-manager, image-puller (DaemonSet)

# Kyverno running
kubectl get pods -n kyverno
```

## Step 7 — Deploy a test workshop

```bash
educates deploy-workshop \
  -f https://github.com/educates/lab-k8s-fundamentals/releases/latest/download/workshop.yaml
```

This creates both the Workshop resource and a TrainingPortal. Verify:

```bash
kubectl get trainingportal
kubectl get workshops
kubectl get workshopenvironment -A
kubectl get pods -n educates-cli-ui
```

## Step 8 — Access the portal

Get the URL and password:

```bash
kubectl get trainingportal educates-cli
```

Open the URL in your browser, enter the portal password, and click **Start workshop**.

## Teardown

### Remove a training portal (keeps the platform):

```bash
kubectl delete trainingportal educates-cli
```

### Remove a workshop:

```bash
educates delete-workshop --name <workshop-name>
```

### Remove the entire platform:

```bash
educates admin platform delete
```

This removes all educates components, namespaces, CRDs, and Kyverno. The `educates-secrets` namespace is preserved if it contains cert-manager certificates.

## Upgrading

```bash
# Download the new CLI version
curl -Lo educates "https://github.com/educates/educates-training-platform/releases/download/<new-version>/educates-linux-amd64"
chmod +x educates && sudo mv educates /usr/local/bin/

# Re-deploy with the same config
educates deploy-platform --config configs/educates-config-https.yaml --verbose
```

The operator handles rolling updates of its own components.
