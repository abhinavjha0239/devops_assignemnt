# Lecture 10 — Kubernetes Introduction

## What is Kubernetes?
Container orchestration platform.

Handles:
- Deployment
- Scaling
- Self-healing
- Networking
- Storage

---

## Architecture

### Control Plane
Brain of cluster.

Components:
- API Server
- etcd
- Scheduler
- Controller Manager

---

### Worker Nodes
Run containers.

Components:
- kubelet
- kube-proxy
- Container runtime

---

## Plugins

### CNI
Pod networking.

### CSI
Storage management.

---

## Deployment Flow
kubectl → API Server → etcd → Scheduler → kubelet → Pods running