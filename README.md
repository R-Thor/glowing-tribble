# glowing-tribble  
A reproducible, container‑driven development environment built on Fedora, Hyper‑V, Podman, and VS Code Remote‑SSH.

## 📍 Project URL  
https://github.com/R-Thor/glowing-tribble

---

## 🧭 Overview  
**glowing‑tribble** is a documentation‑driven project that captures the full process of building a clean, isolated, reproducible development environment using:

- **Windows 11** as the UI layer  
- **Hyper‑V** as the virtualization layer  
- **Fedora Minimal** as the host OS  
- **Podman** as the container runtime  
- **VS Code Remote‑SSH** as the development interface  
- **Devcontainers** as the extension‑carrying execution environment  

The goal is to keep Windows clean while pushing all tooling, extensions, and runtime dependencies into containers.

---

## 🧱 Project Purpose
The purpose of this project is to create a Fedora Server environment with Podman installed and configured as a clean, isolated host for sandboxing AI workloads and other specialized development environments using devcontainers. The goal is to provide a reproducible, container‑native platform where each domain — including AI experimentation — runs inside its own isolated devcontainer without polluting the host system.

This repository serves as:
- A **step‑by‑step installation guide**  
- A **live troubleshooting log**  
- A **reference architecture** for container‑native development  
- A **record of prompts and AI responses** used to build the environment  
- A **reproducible blueprint** for future rebuilds or onboarding  

The project is intentionally iterative and conversational — built through multiple sessions with several AI chat models over the course of two months.  
Every prompt and response is preserved to document the reasoning behind each decision.

---

## 📚 Contents  
- `docs/` — The full installation guide, including prompts, responses, diagrams, and troubleshooting  
- `README.md` — This cover document  
- Future directories will include:
  - VM configuration exports  
  - Devcontainer templates  
  - Podman configuration examples  

---

## 🧩 High‑Level Architecture

```mermaid
flowchart LR
    W11[Windows 11 Host] --> HV[Hyper-V Manager]
    HV --> VM[Fedora Minimal VM]
    VM --> Podman[Podman Containers]
    VSCode[VS Code on Windows] --> SSH[Remote-SSH] --> VM
    Podman --> DevContainers[Devcontainer Environments]
```