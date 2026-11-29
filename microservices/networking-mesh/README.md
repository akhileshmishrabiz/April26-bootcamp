# Kubernetes Networking & Service Mesh — Demo Lab

Ecommerce microservices on Kind with two networking labs:
- **Lab 1 — Network Policies**: L3/L4 default-deny firewall rules, enforced by Cilium + observed in Hubble
- **Lab 2 — Service Mesh**: Linkerd mTLS, live traffic graph, HTTP tap, canary deployments

---

## Prerequisites

| Tool | Install |
|------|---------|
| Docker | https://docs.docker.com/get-docker/ |
| Kind | `brew install kind` |
| kubectl | `brew install kubectl` |
| Helm | `brew install helm` |

`cilium` and `linkerd` CLIs are auto-installed by the scripts if missing.

---

## Deploy

```bash
chmod +x deploy-all.sh helm-cnpg-vault-deploy.sh networking/*.sh networking/linkerd/*.sh
```

| Goal | Command | Time |
|------|---------|------|
| Network Policy demo | `./deploy-all.sh --network-policies` | ~20 min |
| Service Mesh demo | `./deploy-all.sh --linkerd` | ~20 min |
| Both layers | `./deploy-all.sh --both` | ~25 min |
| App only (no policies/mesh) | `./helm-cnpg-vault-deploy.sh` | ~15 min |

---

## URLs

| Service | URL | Notes |
|---------|-----|-------|
| Frontend | http://localhost:4000 | Login: `demo@example.com` / `password123` |
| API Gateway | http://localhost:9080 | |
| Vault UI | http://localhost:8200 | Token: `root` |
| RabbitMQ UI | http://localhost:16672 | |
| Hubble UI | http://localhost:12000 | After `cilium hubble ui` |
| Linkerd Viz | http://127.0.0.1:50750 | After `linkerd viz dashboard` |

---

## Lab 1 — Network Policies

> **Concept:** NetworkPolicy = firewall rule for pods. Both egress (caller) **and** ingress (target) must allow a connection.

### Setup

```bash
./deploy-all.sh --network-policies
```

Already running? Apply policies only:
```bash
./networking/apply-network-policies.sh
```

**Reset to known-good state at any time:**
```bash
./networking/apply-network-policies.sh
```

---

### Step 1 — Baseline (everything works)

```bash
kubectl config use-context kind-ecommerce-networking
kubectl get networkpolicies -n ecommerce
curl -s http://localhost:9080/health
```

Open http://localhost:4000 → login → add a product to cart → checkout. All should work.

---

### Step 2 — Allowed vs blocked (by design)

```bash
# Should work
kubectl exec -n ecommerce deploy/cart-service -- nc -zv redis 6379
kubectl exec -n ecommerce deploy/cart-service -- wget -qO- --timeout=3 http://product-service:8001/health
kubectl exec -n ecommerce deploy/order-service -- nc -zv rabbitmq 5672

# Should fail (security rules working correctly)
kubectl exec -n ecommerce deploy/cart-service -- nc -zv payments-rw 5432 -w 2
kubectl exec -n ecommerce deploy/notification-service -- nc -zv users-rw 5432 -w 2
```

---

### Step 3 — Hubble (see allow/drop live)

```bash
cilium hubble ui   # → http://localhost:12000
```

Filter to namespace `ecommerce`. Run the commands from Step 2 in another terminal — green flows = allowed, red = dropped.

---

### Step 4 — Break & Fix scenarios

**Reset before each scenario:** `./networking/apply-network-policies.sh`

#### Scenario A — Add to cart fails (product-service ingress missing cart-service)

```bash
# Break: remove cart-service from product-service ingress
kubectl patch networkpolicy product-service-policy -n ecommerce --type=json \
  -p='[{"op":"replace","path":"/spec/ingress/0/from","value":[
    {"podSelector":{"matchLabels":{"app":"api-gateway"}}},
    {"podSelector":{"matchLabels":{"app":"order-service"}}}
  ]}]'

# See it fail in UI: add to cart → "Failed to add to cart"
# CLI confirm:
kubectl exec -n ecommerce deploy/cart-service -- wget -qO- --timeout=3 http://product-service:8001/health

# Diagnose: egress from cart looks fine — the missing piece is ingress on product
kubectl get networkpolicy product-service-policy -n ecommerce -o yaml | grep -A20 "ingress:"

# Fix:
kubectl apply -f networking/policies/02-services.yaml
```

**Lesson:** NetworkPolicy requires both egress on caller AND ingress on target.

---

#### Scenario B — Add to cart fails (Redis blocked)

```bash
# Break:
kubectl delete networkpolicy redis-policy -n ecommerce

# CLI confirm:
kubectl exec -n ecommerce deploy/cart-service -- nc -zv redis 6379 -w 2

# Fix:
kubectl apply -f networking/policies/03-infrastructure.yaml
```

---

#### Scenario C — Checkout fails (order cannot reach cart)

```bash
# Break: remove order-service from cart-service ingress
kubectl patch networkpolicy cart-service-policy -n ecommerce --type=json \
  -p='[{"op":"replace","path":"/spec/ingress/0/from","value":[
    {"podSelector":{"matchLabels":{"app":"api-gateway"}}}
  ]}]'

# UI: add to cart works, checkout fails
# Fix:
kubectl apply -f networking/policies/02-services.yaml
```

---

#### Scenario D — Products page empty (gateway loses egress)

```bash
# Break:
kubectl delete networkpolicy api-gateway-policy -n ecommerce

# UI: product list empty
# CLI:
curl -s --max-time 3 "http://localhost:9080/api/products?page=1&page_size=3"

# Fix:
kubectl apply -f networking/policies/01-api-gateway.yaml
```

---

### Policy files reference

| File | Protects |
|------|---------|
| `00-default-deny.yaml` | Deny all + allow DNS |
| `01-api-gateway.yaml` | Gateway → all services |
| `02-services.yaml` | Microservice rules (cart ↔ product, order ↔ cart, …) |
| `03-infrastructure.yaml` | Redis, RabbitMQ, Postgres |
| `04-cross-namespace.yaml` | Frontend, Vault, ESO |
| `06-linkerd-proxy.yaml` | Linkerd proxy + Viz scrape ports |

---

## Lab 2 — Service Mesh (Linkerd)

> **Concept:** Linkerd adds a sidecar proxy next to each container — automatic mTLS, HTTP observability, L7 identity rules. App code unchanged.

### Setup

```bash
./deploy-all.sh --linkerd
```

Already running? Add mesh only:
```bash
AUTO_MESH=1 ./networking/install-linkerd.sh
./networking/linkerd/apply-all.sh
```

---

### Step 1 — Confirm pods are meshed

```bash
kubectl get pods -n ecommerce
# HTTP services show 2/2; Redis/RabbitMQ/Postgres stay 1/1 (expected)

linkerd check --proxy -n ecommerce
```

Before mesh: `product-service 1/1`  
After mesh: `product-service 2/2` (app + linkerd-proxy sidecar)

---

### Step 2 — Confirm mTLS is on

```bash
linkerd check --proxy -n ecommerce
# All checks pass → every pod-to-pod connection is encrypted automatically
```

---

### Step 3 — See the service graph

Linkerd Viz needs in-cluster traffic (laptop curl bypasses the proxy):

```bash
./simulate-traffic-incluster.sh   # ~2 min of realistic traffic

linkerd viz edges deploy -n ecommerce -o wide
linkerd viz stat deploy -n ecommerce --time-window=5m
```

Open the dashboard:
```bash
linkerd viz dashboard   # http://127.0.0.1:50750
```

---

### Step 4 — Tap live HTTP

```bash
# Terminal 1 — start tap (must start BEFORE traffic)
linkerd viz tap deploy/order-service -n ecommerce -o wide

# Terminal 2 — generate traffic
kubectl exec -n ecommerce deploy/api-gateway -c nginx -- \
  wget -qO- http://order-service:8004/health
```

Terminal 1 prints live request lines (method, path, status, latency).

---

### Step 5 — Service identity (NetworkPolicy vs Linkerd)

```bash
linkerd viz edges deploy -n ecommerce -o wide
# CLIENT column shows SPIFFE identity, e.g.:
# api-gateway.ecommerce.serviceaccount.identity.linkerd.cluster.local
```

NetworkPolicy sees: pod labels + ports.  
Linkerd sees: cryptographic service identity.

---

### Step 6 — Canary deployment (order-service 90/10)

```bash
./networking/linkerd/canary/setup-canary.sh

# Generate traffic
kubectl exec -n ecommerce deploy/api-gateway -c nginx -- sh -c '
  for i in $(seq 1 100); do
    wget -qO- http://order-service:8004/health >/dev/null 2>&1 || true
    sleep 0.2
  done
'

# Watch the split
linkerd viz stat deploy/order-service-stable -n ecommerce --time-window=5m
linkerd viz stat deploy/order-service-canary -n ecommerce --time-window=5m

# Shift to 50/50
kubectl patch trafficsplit order-service-split -n ecommerce --type=json \
  -p='[{"op":"replace","path":"/spec/backends","value":[
    {"service":"order-service-stable","weight":"500m"},
    {"service":"order-service-canary","weight":"500m"}
  ]}]'

# Teardown
./networking/linkerd/canary/teardown-canary.sh
```

---

### Remove mesh (keep app running)

```bash
./networking/uninstall-linkerd.sh
# Pods return to 1/1
```

---

## Both layers together

```bash
./deploy-all.sh --both
```

If Viz shows no metrics after enabling NetworkPolicies:
```bash
INCLUDE_LINKERD_POLICIES=1 ./networking/apply-network-policies.sh
# applies 06-linkerd-proxy.yaml (Viz scrape + proxy ports)
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Policies apply but nothing blocked | Cluster uses kindnet not Cilium — redeploy with `./helm-cnpg-vault-deploy.sh` |
| Everything broken | `./networking/apply-network-policies.sh` |
| Hubble UI pending | `kubectl get pods -n kube-system -l k8s-app=hubble-ui` — wait 1-2 min |
| Pods stuck at `1/1` after mesh | `kubectl rollout restart deploy -n ecommerce` |
| `linkerd viz edges` empty | Use `./simulate-traffic-incluster.sh`, not curl from laptop |
| `linkerd viz stat` shows `-` | `--time-window=30m` or run more traffic |
| Tap shows nothing | Tap must start BEFORE traffic; use in-cluster wget |

---

## Cleanup

```bash
# Remove policies only
kubectl delete -f networking/policies/ --ignore-not-found

# Remove mesh only
./networking/uninstall-linkerd.sh

# Delete cluster entirely
kind delete cluster --name ecommerce-networking
```

---

## Repo structure

```
networking/
  policies/          # NetworkPolicy YAMLs (00-07)
  linkerd/           # ServiceProfiles, AuthorizationPolicies, canary
  install-linkerd.sh
  apply-network-policies.sh
helm-cnpg-vault/     # App Helm chart (Vault + CNPG + microservices)
apps/                # Service source code
seed-job/            # DB seed data
docs/                # Supplementary reference (Hubble gotchas, connectivity matrix)
```
