# Installing Educates 3.7.1 on Azure Kubernetes Service (AKS)

A clean, end-to-end guide for installing Educates Training Platform on an existing AKS cluster using the Educates CLI.

## Environment

| Component | Details |
|---|---|
| Educates version | 3.7.1 |
| Kubernetes version | 1.33.11 |
| Cloud provider | Azure (AKS) |
| Ingress controller | nginx (Azure App Routing add-on) |
| DNS | Azure DNS zone |
| TLS | HTTP only (cert-manager not required) |

## Prerequisites

- AKS cluster running and accessible via `kubectl`
- Azure DNS zone configured
- `az` CLI authenticated and pointing to the correct subscription
- `curl` available on your local machine

---

## Step 1 — Install the Educates CLI

Use the GitHub API to get the exact download URL, then verify the binary before installing:

```bash
# Get the correct download URL
curl -s https://api.github.com/repos/educates/educates-training-platform/releases/latest \
  | grep "browser_download_url" \
  | grep -i linux
```

Then download using the URL returned (the version tag does **not** use a `v` prefix):

```bash
curl -Lo educates \
  "https://github.com/educates/educates-training-platform/releases/download/3.7.1/educates-linux-amd64"

# Verify it is a valid binary — must return "ELF 64-bit"
file educates

chmod +x educates
sudo mv educates /usr/local/bin/
educates version
```

> **Tip:** If using Azure Cloud Shell, move the binary to `~/bin/` instead of `/usr/local/bin/` so it persists across sessions:
> ```bash
> mkdir -p ~/bin
> mv educates ~/bin/
> echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc
> source ~/.bashrc
> ```

---

## Step 2 — Connect to your AKS cluster

```bash
az aks get-credentials --resource-group <your-resource-group> --name <your-cluster-name>

# Verify connectivity
kubectl get nodes
```

---

## Step 3 — Identify the ingress controller

Check the ingress class name and the external IP of the load balancer:

```bash
kubectl get ingressclass
kubectl get svc -A | grep LoadBalancer
```

For AKS with the App Routing add-on, the ingress class is `webapprouting.kubernetes.azure.com`. Note the external IP — you will need it for the DNS step.

---

## Step 4 — Configure wildcard DNS

Add a wildcard A record in your Azure DNS zone pointing to the nginx ingress load balancer IP:

```bash
az network dns record-set a add-record \
  --resource-group <your-resource-group> \
  --zone-name <your-dns-zone> \
  --record-set-name "*.educates" \
  --ipv4-address <nginx-loadbalancer-ip>
```

Verify the record was created:

```bash
az network dns record-set a list \
  --resource-group <your-resource-group> \
  --zone-name <your-dns-zone> \
  -o table
```

This makes `*.educates.<your-dns-zone>` resolve to your ingress controller.

---

## Step 5 — Create the configuration file

Create `config.yaml` with the following content. The two critical settings for AKS are:

- `provider: generic` — AKS is not a built-in Educates provider
- `class:` — must exactly match the AKS ingress class name so Educates uses the correct ingress controller and domain (omitting this causes Educates to fall back to `sslip.io`)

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

> `contour` is disabled because AKS already provides an ingress controller via the App Routing add-on. Installing Contour alongside it would create a conflict.

---

## Step 6 — Deploy Educates

```bash
educates deploy-platform --config config.yaml --verbose
```

The installer resolves and deploys all component images. When complete you will see:

```
Educates has been installed successfully
```

Verify the expected namespaces are present:

```bash
kubectl get ns | grep educates
```

Expected output:

```
educates           Active
educates-secrets   Active
```

Verify all pods are running:

```bash
kubectl get pods -n educates
kubectl get pods -n kyverno
```

All pods should show `Running` status.

---

## Step 7 — Deploy a test workshop

```bash
educates deploy-workshop -f https://github.com/educates/lab-k8s-fundamentals/releases/latest/download/workshop.yaml
educates browse-workshops
```

The training portal will open at:

```
http://educates-cli-ui.educates.<your-dns-zone>/workshops/access/?password=...
```

---

## Next Steps

- **HTTPS:** Install cert-manager and configure a Let's Encrypt `ClusterIssuer` using the Azure DNS-01 challenge, then reference the resulting secret in `clusterIngress.tlsCertificateRef`
- **Custom workshops:** Use `educates deploy-workshop -f <your-workshop.yaml>` to deploy your own workshop content
- **Cleanup:** To remove a training portal: `kubectl delete trainingportal <name> -n educates`
