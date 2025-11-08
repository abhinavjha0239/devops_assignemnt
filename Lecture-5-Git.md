# Lecture 4 — Git & GitHub

## 1. What is Git?
A distributed version control system.
Tracks every change in code.

Benefits:
- Collaboration
- History tracking
- Backup & recovery

---

## 2. SCM Types
- Local SCM
- Centralized SCM (SVN)
- Distributed SCM (Git)

Git stores full history locally.

---

## 3. Git Areas

1. Working Directory
2. Staging Area
3. Local Repository
4. Remote Repository

Workflow:
Working → Staging → Commit → Push

---

## 4. Basic Commands

Initialize repo:
```bash
git init
```

Stage files:
```bash
git add .
```

Commit:
```bash
git commit -m "message"
```

Push:
```bash
git push origin main
```

Pull:
```bash
git pull
```

---

## 5. SSH Setup
Generate key:
```bash
ssh-keygen
```

Add public key to GitHub.
Enables secure push/pull.