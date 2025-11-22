# Lecture 9 — Docker Networking

## Basics
- IP Address
- NIC
- Switch
- ARP
- Gateway
- NAT

---

## Docker Networking Concepts

### Network Namespace
Each container has own network stack.

### veth Pair
Virtual cable connecting container to bridge.

### docker0 Bridge
Default virtual switch.

---

## Network Types
- bridge
- host
- none
- overlay
- macvlan

---

## Port Mapping
```bash
docker run -p 8080:80 nginx
```
Maps host → container port.