# ReplicaSets — Student Notes

## What is a ReplicaSet?
A ReplicaSet ensures a fixed number of Pod replicas are running at all times.

It compares:
Desired replicas vs Current replicas

If mismatch:
- Creates new Pods
- Deletes extra Pods
- Replaces failed Pods

---

## How It Works
1. RS stored in etcd
2. RS controller watches API server
3. Creates Pods from template
4. Scheduler assigns nodes
5. Kubelet runs containers

Pods have ownerReferences pointing to RS.

---

## Failure Handling
- Pod crash → new Pod created
- Node failure → Pods recreated
- Manual deletion → replaced

---

## Important Insight
ReplicaSets **do not run Pods**.
They only maintain the count.

Deployments usually manage ReplicaSets.