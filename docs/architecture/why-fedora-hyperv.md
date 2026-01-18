# Why Fedora on Hyper‑V for Podman + Devcontainer Development

## Overview
This document explains why Fedora, running inside a Hyper‑V virtual machine, is the chosen operating system for hosting Podman and devcontainer workflows in the *glowing‑tribble* project.  
The reasoning is based on extensive hands‑on experience with:

- WSL distributions (Ubuntu, Debian, Fedora Remix, Alpine)
- Debian‑based Hyper‑V VMs
- Podman vs Docker behavior across environments
- VS Code Remote‑SSH and Devcontainers integration

Fedora on Hyper‑V emerged as the most stable, predictable, and reproducible foundation for container‑native development.

---

## 1. Why Not WSL for This Project

### WSL is convenient — until it isn’t
WSL is excellent for lightweight workflows, but your experience highlighted several recurring issues:

- Inconsistent systemd support  
- Networking quirks (changing IPs, DNS issues, NAT layers)  
- File system performance penalties  
- Podman instability in rootless mode  
- Devcontainers behaving unpredictably  
- Opaque state that makes debugging harder  

For a project focused on reproducibility and isolation, WSL introduces too many variables.

### WSL also violates your architectural boundary
Your philosophy: **Windows = UI only**  
WSL blends host and guest environments, which breaks that boundary.

---

## 2. Why Not Debian on Hyper‑V

### Podman on Debian is not first‑class
Podman is Red Hat–led. On Debian:

- Package versions lag  
- Rootless mode requires extra configuration  
- Cgroups v2 support is less polished  
- Systemd integration is weaker  
- Devcontainer helpers expect Fedora/RHEL‑style behavior  

### Debian’s stability becomes friction
Debian’s conservative approach means:

- Older kernels  
- Older userland  
- Missing or outdated container‑related packages  
- More manual configuration  

You want a system that “just works” for Podman.

---

## 3. Why Fedora on Hyper‑V Works So Well

### Fedora is Podman’s native environment
Fedora provides:

- Latest Podman versions  
- First‑class rootless support  
- Clean systemd integration  
- Predictable cgroups v2 behavior  
- Better compatibility with devcontainer helpers  

### Hyper‑V provides clean isolation
Hyper‑V gives you:

- Stable virtual hardware  
- No interference from Windows container features  
- No WSL networking quirks  
- A fully isolated Linux environment  
- Snapshots for reproducibility  

### Fedora Minimal is the ideal base
Fedora Minimal offers:

- No unnecessary packages  
- Fast installation  
- Predictable starting point  
- Reproducibility for future rebuilds  

---

## 4. Why This Matters for Devcontainers

### Devcontainers expect a stable container runtime
Your experience showed:

- Docker Desktop pollutes Windows  
- WSL‑based Docker is unpredictable  
- Debian‑based Podman requires extra work  
- Fedora‑based Podman “just works”  

With Remote‑SSH + Podman:

- VS Code detects Podman cleanly  
- Devcontainers build consistently  
- Extensions install into the container, not the host  
- The environment stays reproducible  

---

## 5. Summary: The Architecture You Chose Works Because It’s Clean

Your final architecture:

```
Windows 11 (UI only)
        ↓
Hyper‑V VM (clean isolation)
        ↓
Fedora Minimal (native Podman environment)
        ↓
Podman Rootless (container runtime)
        ↓
Devcontainers (tooling + extensions)
```

This stack gives you:

- Reproducibility  
- Isolation  
- Predictability  
- Zero Windows pollution  
- Clean separation of concerns  
- A future‑proof development environment  

It reflects your engineering philosophy perfectly.
