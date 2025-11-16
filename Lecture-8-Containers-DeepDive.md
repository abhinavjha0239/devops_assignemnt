# Lecture 7 — Containers Deep Dive

## 1. Container = Process
Not a VM.
Just a Linux process with isolation.

Uses:
- Namespaces
- Cgroups

---

## 2. Ephemeral Nature
Containers have:
- Read-only image
- Temporary writable layer

Writable layer deleted when container stops.

Persist data using volumes.

---

## 3. Why Fast?
- No OS boot
- No hypervisor
- Just process startup

---

## 4. PID 1 Rule
Container lifecycle tied to main process.
If it exits → container stops.