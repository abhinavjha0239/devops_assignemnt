# Lecture 3 — Shell Scripting

## 1. Shebang
`#!/bin/bash`
Tells system to execute script using bash.

Other options:
- /bin/sh
- /usr/bin/env bash
- /bin/zsh

---

## 2. Basic Scripts

### Print Date
```bash
echo $(date)
```

### Disk Usage
```bash
df -h
```

### List Files
```bash
ls -l
```

---

## 3. Variables & Expansion

Access variable:
```bash
${var}
```

Case conversions:
- `${var^^}` → uppercase
- `${var,,}` → lowercase

Substring:
```bash
${str:pos:len}
```

---

## 4. Conditions
```bash
if [[ condition ]]; then
  command
fi
```

Check file exists:
```bash
[ -f file ]
```

---

## 5. /bin/sh vs /bin/bash

### sh
- POSIX compliant
- Portable
- Fewer features

### bash
- Arrays
- String operations
- Advanced conditionals

Use bash for complex scripts.