# Architecture

## System overview

The demo uses a namespace-local, microservice-shaped deployment rather than
multiple source repositories or compiled application binaries. The
`shopping-app-code` ConfigMap is the application source, mounted into four
Python containers and a separate Ollama model server.

```mermaid
flowchart TB
    Client[Web browser]

    subgraph Cluster[Azure Local AKS]
        subgraph Istio["Istio Gateway API"]
            Gateway[Gateway: shopping-gateway<br/>HTTP :80]
            HomeRoute[HTTPRoute: home<br/>/]
            ProductRoute[HTTPRoute: products<br/>/api/products]
            RecommendRoute[HTTPRoute: recommend<br/>/api/recommend]
            PaymentRoute[HTTPRoute: payment<br/>/api/pay]
        end

        subgraph Demo["shopping-demo namespace"]
            Frontend[Deployment + Service: frontend]
            Browse[Deployment + Service: browse]
            Recommend[Deployment + Service: recommend]
            Payment[Deployment + Service: payment]
            Ollama[Deployment + Service: ollama]

            Config[(ConfigMap: shopping-app-code)]
            EmptyDir[(emptyDir: /root/.ollama)]

            Config --> Frontend
            Config --> Browse
            Config --> Recommend
            Config --> Payment
            EmptyDir --> Ollama
        end
    end

    Client --> Gateway
    Gateway --> HomeRoute --> Frontend
    Gateway --> ProductRoute -->|rewrite /api/products to /products| Browse
    Gateway --> RecommendRoute -->|rewrite /api/recommend to /recommend| Recommend
    Gateway --> PaymentRoute -->|rewrite /api/pay to /pay| Payment
    Recommend -->|HTTP POST /api/generate| Ollama
```

## Runtime components

### Istio Gateway and HTTPRoutes

The `shopping-gateway` resource selects the `istio` GatewayClass and listens on
HTTP port 80. It is the only external ingress component. Four HTTPRoute resources
direct traffic to backend Services:

- `/` routes to `frontend`
- `/api/products` routes to `browse`
- `/api/recommend` routes to `recommend`
- `/api/pay` routes to `payment`

The API routes use `URLRewrite.ReplacePrefixMatch` so application containers
receive their internal paths (`/products`, `/recommend`, and `/pay`) instead of
their public `/api/...` paths.

### Application containers

Four Kubernetes Deployments run the Python application:

| Component | Deployment | Service | Public responsibility |
|---|---|---|---|
| Frontend | `frontend` | `frontend:80` | Serves the storefront HTML |
| Browse | `browse` | `browse:80` | Serves the static catalog |
| Recommend | `recommend` | `recommend:80` | Calls Ollama for recommendations |
| Payment | `payment` | `payment:80` | Validates product IDs and simulates checkout |

Each Deployment uses one replica, mounts `shopping-app-code/app.py`, listens on
port 8080, and exposes `/healthz` through its HTTP server. Kubernetes Services
map port 80 to container port 8080.

The Pods also have the same readiness probe and conservative CPU and memory
limits. Sidecars are not enabled by namespace injection because
`istio-injection=disabled`; Istio Gateway routing, not application-side
service-mesh injection, provides the ingress path.

### Shared application code

The ConfigMap contains a standard-library Python HTTP server. It has no external
Python dependencies and serves JSON, HTML, health, recommendation, and
simulated payment responses.

The catalog is an in-memory Python list. There is no database or persistent
order state. Cart state in the upgrade UI is held in browser JavaScript. Checkout
does not create a Kubernetes or backend order record.

### Ollama

The Ollama Deployment runs `ollama/ollama:0.6.8` and exposes port 11434 through
the `ollama` Service. A model-pull init container starts Ollama temporarily,
downloads `tinyllama:v1`, and then stops it. The main container starts Ollama
again and keeps the model under `/root/.ollama`.

The model directory is mounted on a `sizeLimit: 3Gi` `emptyDir`, so the model is
local to the Pod and is lost when the Pod volume is recreated. The Deployment
uses `Recreate` strategy and limits Ollama to one parallel request.

## Request flows

### Browser and catalog

```mermaid
sequenceDiagram
    actor Browser
    participant Gateway as Istio Gateway
    participant Route as products HTTPRoute
    participant Browse as browse Service
    participant App as Python server

    Browser->>Gateway: GET /api/products
    Gateway->>Route: Match /api/products
    Route->>Browse: Rewrite to /products
    Browse->>App: GET /products
    App-->>Browse: JSON catalog
    Browse-->>Gateway: 200 JSON
    Gateway-->>Browser: 200 JSON
```

### AI recommendation

```mermaid
sequenceDiagram
    actor Browser
    participant Gateway as Istio Gateway
    participant Recommend as recommend Service
    participant App as Python server
    participant Ollama as ollama Service
    participant Model as TinyLlama

    Browser->>Gateway: GET /api/recommend?query=...
    Gateway->>Recommend: Rewrite to /recommend
    Recommend->>App: GET /recommend?query=...
    App->>Ollama: POST /api/generate
    Ollama->>Model: Generate from catalog prompt
    Model-->>Ollama: Generated text
    Ollama-->>App: Ollama response
    App-->>Recommend: JSON suggestion
    Recommend-->>Gateway: 200 JSON
    Gateway-->>Browser: 200 JSON
```

The recommendation endpoint limits the query to 250 characters, prompts the model
to select only from the fixed catalog, and returns HTTP 503 if Ollama is not ready
or the request times out. The 90-second upstream timeout allows CPU inference to
complete, but can cause slow or unavailable recommendations under load.

### Simulated payment

```mermaid
sequenceDiagram
    actor Browser
    participant Gateway as Istio Gateway
    participant Payment as payment Service
    participant App as Python server

    Browser->>Gateway: POST /api/pay
    Gateway->>Payment: Rewrite to /pay
    Payment->>App: POST /pay
    App->>App: Limit body to 4096 bytes
    App->>App: Validate product ID
    App-->>Payment: simulated_success, charged=false
    Payment-->>Gateway: 200 JSON
    Gateway-->>Browser: 200 JSON
```

Invalid JSON or invalid product IDs return 400. Oversized bodies return 413.

## Resource and resilience model

| Concern | Current behavior |
|---|---|
| Application replicas | 1 per Deployment |
| Ollama replicas | 1, `Recreate` strategy |
| Health | Readiness probe on application `/healthz` |
| Application persistence | None; catalog is in memory |
| Model persistence | `emptyDir`, recreated with the Pod |
| Shopping cart persistence | Browser memory in the upgraded UI |
| Payment persistence | None |
| Authentication | None |
| TLS | HTTP listener only |
| Network policies | None |
| Model concurrency | 1 Ollama parallel request |

This demo is suitable for local cluster demonstrations, not production use.
Production gaps include persistent state, authentication and authorization,
TLS, request rate limits, metrics and tracing, durable model storage, Pod
Disruption Budgets, autoscaling, and a real payment provider.

## Configuration boundaries

- Change the catalog or service behavior in the `app.py` field of
  `shopping-app-code`.
- Change routes or public paths in the HTTPRoute manifests.
- Change application resources, replicas, probes, or container settings in
  `shopping-deployment.yaml`.
- Change only the browser UI by applying
  `shopping-frontend-upgrade.yaml`, then restarting application Pods.
- Change model identity or CPU resources in the Ollama Deployment.

Because all application roles consume the same ConfigMap, a ConfigMap update
can affect frontend, browse, recommendation, and payment Pods until those Pods
are restarted.
