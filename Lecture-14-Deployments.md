# Deployments — Core Notes

## What is a Deployment?
A Deployment manages ReplicaSets and provides:
- Rolling updates
- Rollbacks
- Declarative updates
- Self-healing

---

## Workflow
1. Deployment stored in etcd
2. Deployment controller creates RS
3. RS creates Pods
4. Scheduler assigns nodes
5. Kubelet runs containers

---

## Rollout Strategies
### RollingUpdate (default)
Gradual replacement.

### Recreate
Deletes old Pods first.

---

## Useful Commands
```bash
kubectl rollout status deployment <name>
kubectl rollout undo deployment <name>
kubectl scale deployment <name> --replicas=5
```