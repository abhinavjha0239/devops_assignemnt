# Kubernetes Pods — Deep Dive Notes

## What is a Pod?
A Pod is the smallest deployable unit in Kubernetes. It can run one or more containers that:
- Share the same network namespace (same IP & localhost)
- Share volumes
- Are always scheduled together on the same node

Pods are **ephemeral**. If a Pod dies, it is not automatically recreated unless managed by a controller.

---

## Pod Object Structure
Stored in etcd under:
`/registry/pods/<namespace>/<podname>`

Important fields:
- metadata (uid, timestamps)
- spec (containers, volumes, affinity, tolerations)
- status (phase, conditions, containerStatuses)

resourceVersion ensures optimistic concurrency.

---

## Pod Creation Flow
1. `kubectl apply` sends YAML to API server
2. API server authenticates & authorizes
3. Admission controllers mutate/validate
4. Pod stored in etcd
5. Scheduler assigns node
6. Kubelet on node:
   - Calls CNI for networking
   - Pulls images
   - Starts containers via CRI
7. Status updated to API server

---

## Probes
### Readiness Probe
Determines if Pod can receive traffic.

### Liveness Probe
Restarts unhealthy containers.

---

## Lifecycle
- Init containers run first
- Main containers run next
- PreStop hooks on termination
- Graceful shutdown via SIGTERM

---

## Debugging Commands
```bash
kubectl describe pod <pod>
kubectl logs <pod>
kubectl get events
kubectl get pods -o wide
```