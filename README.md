# Online Boutique Kubernetes Lab

Custom Helm chart and deployment notes for Online Boutique. Lab 00A uses kind locally before reusing the chart on AKS in Lab 06.

## Repository layout

```text
charts/online-boutique/
├── Chart.yaml          # Chart metadata and application version
├── values.yaml         # Default workload configuration
├── values-kind.yaml    # Local overrides (currently empty)
├── values-aks.yaml     # Reserved for the AKS lab (currently empty)
└── templates/          # One Deployment or Service per template
gitops/                 # Reserved for the later Argo CD lab
```

The chart currently renders all 11 Deployments and 11 ClusterIP Services together. Application images use `v0.10.7`; Redis currently uses the mutable `redis:alpine` tag. Pin Redis to a specific version or digest before recording a reproducible release.

## Dependencies and ports

```mermaid
flowchart LR
    Browser -->|port-forward| frontend
    frontend --> productcatalogservice
    frontend --> currencyservice
    frontend --> cartservice
    frontend --> recommendationservice
    frontend --> shippingservice
    frontend --> checkoutservice
    frontend --> adservice
    recommendationservice --> productcatalogservice
    cartservice --> rediscart
    checkoutservice --> productcatalogservice
    checkoutservice --> currencyservice
    checkoutservice --> cartservice
    checkoutservice --> shippingservice
    checkoutservice --> paymentservice
    checkoutservice --> emailservice
```

| Service DNS name | Service port | Container / target port |
| --- | ---: | ---: |
| frontend | 80 | 8080 |
| productcatalogservice | 3550 | 3550 |
| currencyservice | 7000 | 7000 |
| cartservice | 7070 | 7070 |
| recommendationservice | 8080 | 8080 |
| shippingservice | 50051 | 50051 |
| checkoutservice | 5050 | 5050 |
| adservice | 9555 | 9555 |
| paymentservice | 50051 | 50051 |
| emailservice | 5000 | 8080 |
| rediscart | 6379 | 6379 |

`rediscart` is the custom DNS name used consistently by the Redis Service and `cartservice.env.REDIS_ADDR`; upstream uses `redis-cart`. Redis uses `emptyDir`: data survives a container restart within the same Pod but is lost when that Pod is replaced or deleted. The frontend retains `SHOPPING_ASSISTANT_SERVICE_ADDR` for application startup; the assistant workload is not deployed.

## Render and deploy

Run these commands from the root of this `k8s` repository. Docker, kind, kubectl, Helm, and the lab cluster must already be available.

```bash
kubectl config current-context
kubectl --context kind-boutique-demo get nodes

helm lint charts/online-boutique
helm template boutique charts/online-boutique \
  --namespace online-boutique \
  -f charts/online-boutique/values-kind.yaml \
  > /tmp/online-boutique-rendered.yaml
```

Inspect the rendered YAML for selectors, labels, ports, images, environment variables, resources, and probes. Empty fields may indicate a wrong values path even when rendering succeeds. The empty kind overlay currently inherits all defaults.

```bash
helm upgrade --install boutique charts/online-boutique \
  --kube-context kind-boutique-demo \
  --namespace online-boutique --create-namespace \
  -f charts/online-boutique/values-kind.yaml

kubectl --context kind-boutique-demo wait --for=condition=Available \
  deployment --all -n online-boutique --timeout=180s
kubectl --context kind-boutique-demo get deployments,pods,services,endpointslices \
  -n online-boutique
```

Expect 11 Ready Deployments, their Pods, and ready endpoints with the ports in the table. EndpointSlice addresses alone do not establish readiness; inspect `endpoints[].conditions.ready` when diagnosing a failure.

## Manual shopping check

Keep this command running in a separate terminal:

```bash
kubectl --context kind-boutique-demo port-forward \
  -n online-boutique svc/frontend 8080:80
```

Open `http://localhost:8080`. Using the same browser session, browse a product, add it to the cart, verify the product and quantity, then check out using synthetic information. Success means an order confirmation and order ID, rather than only a working home page. Repeat after each recovery below.

## Failure and recovery runbook

Use only the local lab cluster. Introduce one failure at a time and rerun the Helm upgrade command after each template or values change. Restore the working configuration before proceeding to the next exercise.

### 1. Frontend Service selector mismatch

- Change only `spec.selector.app` in `templates/frontend-service.yaml` to `frontend-broken`; leave Pod labels unchanged.
- Expected symptom: the frontend Pod can remain Ready while its Service has no backend.
- Evidence to capture:

```bash
kubectl --context kind-boutique-demo get pods -n online-boutique -l app=frontend
kubectl --context kind-boutique-demo get svc frontend -n online-boutique -o yaml
kubectl --context kind-boutique-demo get endpointslices -n online-boutique \
  -l kubernetes.io/service-name=frontend -o yaml
```

The EndpointSlice output shared during the exercise contained `endpoints: null` and `ports: null`. The Service selector did not match the Pod labels, so no backend was selected. A previously opened port-forward can remain attached to a Pod; stop and reopen it when testing the broken Service.

Restore `spec.selector.app` to `{{ .Values.frontend.name }}`, upgrade, and confirm the EndpointSlice contains a Ready Pod on port 8080. Reopen port-forward and repeat checkout.

### 2. Incorrect payment targetPort

- Change only `targetPort` in `templates/paymentservice-service.yaml` to `50052`; keep Service port, application port, and probes at `50051`.
- The current template derives `targetPort` from `paymentservice.containerPort`. Override the Service template line for this exercise; changing that shared value would also alter the probe and would test a different failure.
- Expected symptom: payment remains Ready and has an endpoint, but checkout fails because the Service forwards to a port where the application is not listening.
- Evidence to capture:

```bash
kubectl --context kind-boutique-demo get pods -n online-boutique -l app=paymentservice
kubectl --context kind-boutique-demo get endpointslices -n online-boutique \
  -l kubernetes.io/service-name=paymentservice -o yaml
kubectl --context kind-boutique-demo logs -n online-boutique \
  deployment/checkoutservice --tail=80
```

Restore `targetPort: {{ .Values.paymentservice.containerPort }}`, upgrade, confirm the endpoint port is 50051, and repeat checkout.

### 3. Nonexistent frontend image tag

- Set `frontend.image.tag` in `values.yaml` to `lab-does-not-exist` and upgrade.
- Expected symptom: a new frontend Pod enters `ErrImagePull` or `ImagePullBackOff`, and rollout cannot complete. The old Pod may continue serving requests during the rolling update.
- Evidence to capture:

```bash
kubectl --context kind-boutique-demo get pods -n online-boutique -l app=frontend
kubectl --context kind-boutique-demo describe pods -n online-boutique -l app=frontend
kubectl --context kind-boutique-demo rollout status deployment/frontend \
  -n online-boutique --timeout=30s
```

Restore `frontend.image.tag` to `v0.10.7`, upgrade, wait for rollout to complete, and repeat checkout. A working old Pod does not prove that the new image was deployed successfully.

## Lab 00A progress record

| Item | Recorded result | Evidence and limitations |
| --- | --- | --- |
| Lint and render | Passed earlier in this session | Helm lint returned zero failures; the empty currency targetPort was corrected and the chart rendered again. |
| Initial deployment | Output supplied | 11 Deployments and Services were listed. Ten Deployments were Ready; cart was still starting at 21 seconds. All Services were ClusterIP. |
| Shopping flow | Learner reported completion | Order ID and HTTP status were not captured in this document. |
| Selector failure | Empty EndpointSlice confirmed | Shared YAML showed `endpoints: null` and `ports: null`; simultaneous Pod readiness output was not supplied. |
| Selector recovery | Learner reported completion | Final Ready endpoint and checkout output were not supplied. |
| Incorrect targetPort and recovery | Learner reported completion | Runtime outputs for the failure and recovery were not supplied. |
| Invalid image tag and recovery | Learner reported completion | Runtime events, final rollout, and checkout outputs were not supplied. |

This records the learner's progress and the evidence actually shared. Remaining evidence can be added after another rehearsal; expected symptoms above are instructions, not fabricated runtime results. Workloads were deployed together during this session rather than incrementally one service at a time.

Before handing this chart to Lab 06, commit the chart and this README, then record the immutable commit or tag in the lab notes:

```bash
git status --short
git diff --check
git diff
# Review and commit the intended files, then record:
git rev-parse HEAD
```

No commit or tag is recorded here yet. Lab 06 should use the reviewed revision rather than an unspecified working tree.

## What the exercises demonstrate

A Deployment maintains Pods; it does not create a Service. A Service independently selects Pods by labels and exposes a stable address. Readiness probes check the configured Pod endpoint; they do not validate the Service selector, Service targetPort, or a complete checkout across dependencies.

Deployments, ClusterIP Services, labels, probes, and resource requests are portable Kubernetes settings. Image registries, cloud identity, ingress/load balancers, storage classes, and network configuration may need separate AKS/EKS values or platform setup. AKS and GitOps configuration will be added in their respective labs.

## Cleanup

Confirm the lab context and inspect resources before uninstalling:

```bash
helm list --kube-context kind-boutique-demo -n online-boutique
helm uninstall boutique --kube-context kind-boutique-demo -n online-boutique
kubectl --context kind-boutique-demo get all -n online-boutique
```

Uninstalling does not delete the namespace. Removing the Redis Pod also removes its temporary cart data. Delete the namespace separately only after inspecting any remaining resources.
