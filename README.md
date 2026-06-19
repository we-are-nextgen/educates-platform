# Educates Training Platform on AKS

Production deployment of [Educates](https://docs.educates.dev) 3.7.1 on Azure Kubernetes Service for delivering interactive Kubernetes workshops.

## Repository Structure

```
.
├── README.md                          # This file
├── configs/
│   ├── educates-config-http.yaml      # Platform config (HTTP, no TLS)
│   ├── educates-config-https.yaml     # Platform config (HTTPS with Let's Encrypt)
│   ├── clusterissuer.yaml             # Let's Encrypt ClusterIssuer for cert-manager
│   └── wildcard-certificate.yaml      # Wildcard cert request for *.educates.<domain>
├── docs/
│   ├── 01-architecture.md             # How Educates works — components, resources, flows
│   ├── 02-deployment-guide.md         # Step-by-step deployment on AKS
│   ├── 03-enabling-https.md           # Adding TLS with cert-manager + Let's Encrypt
│   ├── 04-managing-workshops.md       # Deploying, updating, and removing workshops
│   └── 05-troubleshooting.md          # Common errors, root cause analysis, and fixes
└── educates-install.md                # Original install notes (legacy reference)
```

## Quick Start

```bash
# 1. Install the Educates CLI
curl -Lo educates "https://github.com/educates/educates-training-platform/releases/download/3.7.1/educates-linux-amd64"
chmod +x educates && sudo mv educates /usr/local/bin/

# 2. Deploy the platform (HTTP)
educates deploy-platform --config configs/educates-config-http.yaml --verbose

# 3. Deploy a workshop
educates deploy-workshop -f https://github.com/educates/lab-k8s-fundamentals/releases/latest/download/workshop.yaml

# 4. Get the portal URL and password
kubectl get trainingportal educates-cli
```

## Environment

| Component | Value |
|---|---|
| AKS Cluster | `nextgen-aks` |
| Resource Group | `nextgen-dev` |
| Ingress Class | `webapprouting.kubernetes.azure.com` |
| Domain | `educates.smart-nextgen.com` |
| DNS Zone | `smart-nextgen.com` (Azure DNS) |
| TLS | Let's Encrypt wildcard via cert-manager |

## Documentation

Start with [Architecture](docs/01-architecture.md) to understand how Educates works, then follow [Deployment Guide](docs/02-deployment-guide.md) for installation.
