# Istio AI Shopping Demo

This repository demonstrates an AI-assisted shopping experience running on Azure
Local AKS. Istio Gateway API terminates HTTP routing, a small Python application
implements the storefront APIs, and Ollama runs the TinyLlama model on CPU.

> Demo only: payments are simulated, no real card data or charges are used.

## Repository contents

| File | Purpose |
|---|---|
| [`istio-ai-shopping/shopping-deployment.yaml`](istio-ai-shopping/shopping-deployment.yaml) | Creates the namespace, application and Ollama workloads, Kubernetes Services, Istio Gateway, and HTTP routes. |
| [`istio-ai-shopping/shopping-frontend-upgrade.yaml`](istio-ai-shopping/shopping-frontend-upgrade.yaml) | Updates the storefront ConfigMap with a richer browser UI and requires restarting the application deployments. |
| [`docs/architecture.md`](docs/architecture.md) | Detailed architecture, request flows, resource model, and operational considerations. |

## Architecture

```mermaid
flowchart LR
    U[Browser] -->|HTTP| GW[Istio Gateway]
    GW -->|/| FE[frontend Service]
    GW -->|/api/products| BR[browse Service]
    GW -->|/api/recommend| RE[recommend Service]
    GW -->|/api/pay| PA[payment Service]

    FE --> APP[Python HTTP server]
    BR --> APP
    RE --> APP
    PA --> APP

    RE -->|Ollama generate API| OL[ollama Service]
    OL --> T[TinyLlama model]

    subgraph K[shopping-demo namespace]
        GW
        FE
        BR
        RE
        PA
        APP
        OL
        T
    end
```

The browser-facing UI and API routes share a namespace and a mounted
`shopping-app-code` ConfigMap. Kubernetes Services isolate each application role,
but all application deployments run the same Python server code and only the
route to Ollama makes a downstream service call. See
[Architecture and data flow](docs/architecture.md) for details.

## Prerequisites

- An Azure Local AKS cluster with `kubectl` access
- Istio installed with the minimal profile
- Gateway API CRDs
- Cluster access to pull public container images
- Internet access during initial Ollama model installation, unless the model is
  already available by another mechanism

Install or verify Gateway API and Istio support in the cluster before deploying
this demo.

## Deploy

```bash
kubectl apply -f istio-ai-shopping/shopping-deployment.yaml
kubectl -n shopping-demo get gateway,httproute,deployments,services,pods
```

The Ollama pod starts a model-pull init container. Wait for its startup probe and
model download to finish before testing recommendations:

```bash
kubectl -n shopping-demo rollout status deployment/ollama --timeout=10m
kubectl -n shopping-demo rollout status deployment/frontend
kubectl -n shopping-demo rollout status deployment/browse
kubectl -n shopping-demo rollout status deployment/recommend
kubectl -n shopping-demo rollout status deployment/payment
```

## Access the demo

Find the Istio Gateway address:

```bash
kubectl -n shopping-demo get gateway shopping-gateway \
  -o jsonpath='{.status.addresses[0].value}'
```

Open `http://<gateway-address>/` in a browser. If the cluster returns no address,
use the Gateway service or load-balancer address documented by the platform:

```bash
kubectl -n shopping-demo get services
```

## Upgrade the frontend

The upgrade manifest replaces the `shopping-app-code` ConfigMap with the richer
single-page browser UI:

```bash
kubectl apply -f istio-ai-shopping/shopping-frontend-upgrade.yaml

kubectl -n shopping-demo rollout restart deployment/frontend
kubectl -n shopping-demo rollout restart deployment/browse
kubectl -n shopping-demo rollout restart deployment/recommend
kubectl -n shopping-demo rollout restart deployment/payment

kubectl -n shopping-demo rollout status deployment/frontend
```

The application deployments mount the ConfigMap directly under `/app`, so they
must be restarted after the ConfigMap changes.

## API endpoints

All routes are exposed by the Istio Gateway:

| External route | Backend | Behavior |
|---|---|---|
| `GET /` | `frontend` | Storefront HTML |
| `GET /healthz` | Application pod | JSON readiness response |
| `GET /api/products` | `browse` | Five-product catalog |
| `GET /api/recommend?query=<text>` | `recommend` | TinyLlama recommendation based on the catalog |
| `POST /api/pay` | `payment` | Simulated payment result |

The API rewrites remove the `/api` prefix before forwarding. For example,
`/api/products` is forwarded to the browse service as `/products`.

Example requests:

```bash
GATEWAY_IP=$(kubectl -n shopping-demo get gateway shopping-gateway \
  -o jsonpath='{.status.addresses[0].value}')

curl "http://${GATEWAY_IP}/api/products"
curl "http://${GATEWAY_IP}/api/recommend?query=I%20travel%20and%20work"
curl -X POST "http://${GATEWAY_IP}/api/pay" \
  -H 'Content-Type: application/json' \
  -d '{"product_id":1}'
```

## Cleanup

```bash
kubectl delete -f istio-ai-shopping/shopping-deployment.yaml
```
