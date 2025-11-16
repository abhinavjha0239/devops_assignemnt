# Lecture 5 — Docker Basics

## 1. What is Docker?
Platform to build and run containers.

Container = app + dependencies packaged together.

Ensures:
- Consistency
- Portability
- Isolation

---

## 2. Key Concepts

### Image
Read-only template.

### Container
Running instance of image.

### Dockerfile
Recipe to build images.

### Docker Hub
Registry of images.

---

## 3. Docker Architecture
Client → Docker Daemon → Containers/Images

---

## 4. Basic Commands
```bash
docker run hello-world
docker ps
docker images
docker pull nginx
docker stop <id>
docker rm <id>
```