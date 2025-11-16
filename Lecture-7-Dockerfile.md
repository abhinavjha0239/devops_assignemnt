# Lecture 6 — Dockerfile Deep Dive

## Common Instructions

### FROM
Base image.
Example:
```dockerfile
FROM python:3.12-slim
```

---

### RUN
Executes commands during build.
Creates new layer.

Best practice:
Combine commands & clean cache.

---

### COPY vs ADD
COPY → simple copy (preferred)
ADD → supports URLs & auto-extract

---

### CMD
Default command when container runs.
Use exec form.

---

### ENTRYPOINT
Main command.
CMD acts as arguments.

---

## Best Practices
- Use slim images
- Minimize layers
- Pin versions
- Multi-stage builds