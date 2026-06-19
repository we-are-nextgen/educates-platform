# Enabling HTTPS with cert-manager and Let's Encrypt

How to add TLS to an Educates deployment using cert-manager with Let's Encrypt DNS-01 challenge via Azure DNS.

## Why HTTPS requires special handling

Educates creates a unique subdomain for every workshop session (e.g., `educates-cli-w01-s001.educates.smart-nextgen.com`). This means:

1. You need a **wildcard certificate** for `*.educates.<domain>`
2. The certificate must be **publicly trusted** — self-signed certs break the OAuth redirect chain (see [Troubleshooting](05-troubleshooting.md#issue-2-workshop-startup-timeout))
3. The cert must exist in `educates-secrets` namespace before deploying the platform

## Prerequisites

- Educates platform deployed and working on HTTP (verify workshops work first)
- Azure DNS zone accessible to the AKS cluster

## Step 1 — Install cert-manager

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update jetstack

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set crds.enabled=true \
  --set crds.keep=true \
  --wait
```

Verify:

```bash
kubectl get pods -n cert-manager
# All 3 pods should be Running: cert-manager, cainjector, webhook
```

## Step 2 — Grant AKS identity DNS access

cert-manager needs to create DNS TXT records for the ACME challenge. The AKS kubelet managed identity needs `DNS Zone Contributor` role.

```bash
# Get the kubelet identity client ID
KUBELET_CLIENT_ID=$(az aks show -g <resource-group> -n <cluster-name> \
  --query "identityProfile.kubeletidentity.clientId" -o tsv)

echo "Kubelet Client ID: $KUBELET_CLIENT_ID"

# Grant DNS Zone Contributor role
az role assignment create \
  --assignee "$KUBELET_CLIENT_ID" \
  --role "DNS Zone Contributor" \
  --scope "/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Network/dnszones/<dns-zone>"
```

## Step 3 — Create the ClusterIssuer

Apply `configs/clusterissuer.yaml`:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: your-email@example.com
    privateKeySecretRef:
      name: letsencrypt-prod-account-key
    solvers:
    - dns01:
        azureDNS:
          subscriptionID: <subscription-id>
          resourceGroupName: <resource-group>
          hostedZoneName: <dns-zone>
          environment: AzurePublicCloud
          managedIdentity:
            clientID: <kubelet-client-id>
```

```bash
kubectl apply -f configs/clusterissuer.yaml
```

Verify registration:

```bash
kubectl get clusterissuer letsencrypt-prod
# READY should be True
# STATUS should say "The ACME account was registered with the ACME server"
```

## Step 4 — Request the wildcard certificate

Apply `configs/wildcard-certificate.yaml`:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: educates-wildcard-tls
  namespace: educates-secrets
spec:
  secretName: educates-wildcard-tls
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
  - "*.educates.<your-dns-zone>"
  - "educates.<your-dns-zone>"
```

```bash
kubectl apply -f configs/wildcard-certificate.yaml
```

Watch the progress:

```bash
# Watch certificate status
kubectl get certificate -n educates-secrets -w

# Check challenge progress
kubectl get challenges -A

# Detailed status
kubectl describe certificate educates-wildcard-tls -n educates-secrets
```

The DNS-01 challenge typically completes in 2-5 minutes. When done:

```bash
kubectl get certificate -n educates-secrets
# READY should be True
```

Verify the cert is publicly trusted:

```bash
kubectl get secret educates-wildcard-tls -n educates-secrets \
  -o jsonpath='{.data.tls\.crt}' | base64 -d | \
  openssl x509 -noout -subject -issuer -dates
```

Expected:

```
subject=CN=*.educates.smart-nextgen.com
issuer=C=US, O=Let's Encrypt, CN=...
```

## Step 5 — Redeploy Educates with HTTPS

Delete the current HTTP deployment:

```bash
educates admin platform delete
```

Deploy with the HTTPS config:

```bash
educates deploy-platform --config configs/educates-config-https.yaml --verbose
```

Redeploy the workshop:

```bash
educates deploy-workshop \
  -f https://github.com/educates/lab-k8s-fundamentals/releases/latest/download/workshop.yaml
```

Verify HTTPS is active:

```bash
# Portal URL should start with https://
kubectl get trainingportal educates-cli

# Ingress should have TLS section
kubectl get ingress -n educates-cli-ui -o yaml | grep -A5 tls

# Deployment should show INGRESS_PROTOCOL=https
kubectl get deployment training-portal -n educates-cli-ui -o yaml | grep -A1 INGRESS_PROTOCOL
```

## Certificate Renewal

cert-manager automatically renews the certificate before it expires (default: 30 days before expiry). No manual action needed.

Check renewal status:

```bash
kubectl get certificate -n educates-secrets
# The AGE column shows when the cert was last issued
# READY=True means the cert is valid
```

## Troubleshooting cert-manager

### ClusterIssuer not Ready

```bash
kubectl describe clusterissuer letsencrypt-prod
```

Common causes:
- Wrong email address
- Network connectivity to Let's Encrypt ACME server

### Challenge stuck in pending

```bash
kubectl describe challenge -n educates-secrets <challenge-name>
```

Common causes:
- Kubelet identity doesn't have DNS Zone Contributor role
- Wrong subscription ID or resource group in ClusterIssuer
- DNS zone name mismatch

### Certificate not issued after 10 minutes

```bash
kubectl describe certificaterequest -n educates-secrets
kubectl logs -n cert-manager deployment/cert-manager --tail=50
```
