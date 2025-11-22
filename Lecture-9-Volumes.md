# Lecture 8 — Docker Volumes

## Why Volumes?
Containers are ephemeral.
Data in writable layer is lost.

Volumes persist data.

---

## Types

### Named Volume
Docker-managed.
Best for databases.

### Bind Mount
Maps host directory.
Good for development.

### Anonymous Volume
Auto-created temporary storage.

### tmpfs
RAM-only.
Fast but non-persistent.

---

## Storage Location
Default:
/var/lib/docker/volumes/

Bind mounts use host paths.