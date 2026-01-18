# Rationale for the glowing‑tribble Architecture

## Overview
This document explains the reasoning behind the architectural choices in the *glowing‑tribble* project.  
The goal is to create a development environment that is:

- Reproducible  
- Isolated  
- Predictable  
- Easy to rebuild  
- Easy to onboard into  
- Free from Windows host pollution  

The architecture reflects lessons learned from working with WSL, Debian‑based Hyper‑V VMs, and container tooling across multiple environments.

---

## Core Philosophy

### 1. Windows is the UI layer — nothing more
The host OS should not carry:

- Toolchains  
- Runtimes  
- Compilers  
- Container engines  
- Language servers  
- VS Code extensions  

Windows remains clean, stable, and unmodified.  
All development activity happens *elsewhere*.

This eliminates drift, avoids DLL hell, and ensures the environment is always rebuildable.

---

### 2. Hyper‑V provides clean, deterministic isolation
Hyper‑V is chosen because it:

- Offers stable virtual hardware  
- Avoids WSL’s networking and systemd inconsistencies  
- Keeps Linux fully separated from Windows  
- Supports snapshots and checkpoints  
- Provides predictable CPU, memory, and disk behavior  

Hyper‑V becomes the boundary between UI and compute.

---

### 3. Fedora Minimal is the ideal Podman host
Fedora is selected because:

- Podman is native to the Red Hat ecosystem  
- Rootless containers work out‑of‑the‑box  
- Systemd + cgroups v2 behave predictably  
- Devcontainer helpers expect Fedora‑style behavior  
- Package versions are modern and well‑maintained  

Fedora Minimal adds:

- No unnecessary packages  
- Faster provisioning  
- A clean, reproducible baseline  

This dramatically reduces friction compared to Debian or Ubuntu.

---

### 4. Podman is the container runtime of choice
Podman aligns with the project’s goals:

- Rootless by default  
- No daemon  
- No privileged background service  
- Better security posture  
- Compatible with Docker CLI and devcontainers  
- Works cleanly over SSH  

Podman keeps the environment lightweight and avoids Docker Desktop’s Windows integration issues.

---

### 5. Devcontainers carry all tooling and extensions
Devcontainers ensure:

- Every project has its own isolated toolchain  
- VS Code extensions install into the container, not the host  
- No global state  
- No cross‑project contamination  
- Reproducible builds across machines  

This matches your preference for domain isolation and clean boundaries.

---

### 6. Remote‑SSH is the cleanest interface
VS Code Remote‑SSH provides:

- A stable UI on Windows  
- A clean separation between editor and compute  
- Zero Windows dependencies  
- A consistent workflow across machines  
- Automatic detection of Podman for devcontainers  

Remote‑SSH keeps the host OS untouched while giving full access to the VM.

---

## Putting It All Together

The architecture forms a clean, layered stack:

```
Windows 11 (UI only)
        ↓
Hyper‑V VM (isolation boundary)
        ↓
Fedora Minimal (Podman-native OS)
        ↓
Podman Rootless (container runtime)
        ↓
Devcontainers (tooling + extensions)
        ↓
VS Code Remote‑SSH (editor interface)
```

Each layer has a single responsibility:

- **Windows** → UI  
- **Hyper‑V** → isolation  
- **Fedora** → container host  
- **Podman** → runtime  
- **Devcontainers** → development environment  
- **VS Code** → editing surface  

This separation ensures the system is:

- Easy to rebuild  
- Easy to reason about  
- Easy to troubleshoot  
- Resistant to drift  
- Clean and future‑proof  

---

## Why This Architecture Works for You

Based on your experience:

- WSL introduced too many hidden variables  
- Debian required too much manual Podman configuration  
- Docker Desktop polluted Windows  
- Devcontainers behaved inconsistently outside Fedora  
- You value reproducibility and explicit boundaries  

This architecture is the natural result of those lessons.

It is the cleanest, most deterministic, most maintainable environment for container‑native development on Windows.

---

## Conclusion
The glowing‑tribble architecture is not accidental — it is the product of deliberate choices shaped by real‑world experience.  
Each layer reinforces the project’s core values: clarity, reproducibility, isolation, and long‑term maintainability.

This rationale document preserves the “why” behind the system so future readers (and future you) can understand the intent behind every decision.
