# Kubernetes Services — Notes

## Why Services?
Pods are ephemeral and IPs change.
Services provide:
- Stable IP (ClusterIP)
- DNS name
- Load balancing

---

## Types of Services
### ClusterIP
Internal communication.

### NodePort
Exposes service on node IP.

### LoadBalancer
Cloud provider load balancer.

---

## DNS Format
`service.namespace.svc.cluster.local`

---

## Headless Services
`clusterIP: None`
Used for StatefulSets & DBs.