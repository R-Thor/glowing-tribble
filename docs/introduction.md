# Introduction

## Purpose of This Project
The purpose of the *glowing‑tribble* project is to create a Fedora Server environment with Podman installed and configured as a clean, isolated host for sandboxing AI workloads and other specialized development environments using devcontainers. The goal is to provide a reproducible, container‑native platform where each domain — including AI experimentation — runs inside its own isolated devcontainer without polluting the host system.

This project is designed for engineers who value:
- Reproducibility  
- Isolation  
- Clean boundaries between host and tooling  
- Zero Windows pollution  
- Transparent reasoning and documentation  

---

## What This Repository Provides
This repository serves as:

- A **step‑by‑step installation guide** for building the Fedora + Podman host  
- A **live troubleshooting log** capturing real issues and resolutions  
- A **reference architecture** for container‑native development  
- A **record of prompts and AI responses** used to build the environment  
- A **reproducible blueprint** for future rebuilds or onboarding  

The project is intentionally iterative and conversational — built through multiple sessions with several AI chat models over the course of two months. Every prompt and response is preserved to document the reasoning behind each decision.

---

## Why Fedora + Hyper‑V + Podman + Devcontainers
The architecture is built around clean separation of concerns:

```
Windows (UI only)
        ↓
Hyper‑V (isolation boundary)
        ↓
Fedora Minimal (Podman-native OS)
        ↓
Podman Rootless (container runtime)
        ↓
Devcontainers (tooling + extensions)
```

This stack was chosen because it provides:

- Predictable behavior  
- Strong isolation  
- First‑class Podman support  
- Clean integration with VS Code Remote‑SSH  
- A stable foundation for AI model experimentation  

---

## Who This Project Is For
This project is ideal for:

- Developers who want a **clean, reproducible dev environment**  
- Engineers experimenting with **local AI models**  
- Teams who want **onboarding‑ready documentation**  
- Anyone who wants to avoid Windows host pollution  
- People who prefer **container‑native workflows**  

---

## How to Use This Documentation
The documentation is structured into clear domains:

- **setup/** — installation steps  
- **architecture/** — design decisions and rationale  
- **troubleshooting/** — real issues and fixes  
- **conversations/** — preserved prompts and AI responses  
- **appendix/** — commands, glossary, references  

Each document is self‑contained and includes its file path at the top for easy navigation.

---

## Next Steps
If you're starting fresh, begin with:

1. `docs/setup/prerequisites.md`  
2. `docs/setup/plan.md`  
3. `docs/setup/hyperv-creation.md`  
4. `docs/setup/fedora-install.md`  

From there, you’ll have a fully functional Fedora Minimal VM ready for Podman and devcontainer development.

