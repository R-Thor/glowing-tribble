# AI Digest

## Purpose
This document provides a compact, machine‑readable summary of the *glowing‑tribble* project.  
It is designed for both humans and AI systems to quickly understand the project’s intent, architecture, constraints, and documentation layout.

---

## Project Summary
*glowing‑tribble* is a reproducible, container‑native development environment built on:

- **Windows 11** as a clean UI layer  
- **Hyper‑V** for isolation  
- **Fedora Minimal** as the host OS  
- **Podman (rootless)** as the container runtime  
- **Devcontainers** for domain‑specific tooling  
- **VS Code Remote‑SSH** as the editing interface  

The system is designed to sandbox **AI workloads** and **specialized development environments** inside isolated devcontainers without polluting the host.

---

## Core Goals
- Provide a **clean, isolated Fedora Server** with Podman installed  
- Support **AI model experimentation** inside containers  
- Maintain strict **separation of concerns** between Windows, VM, containers, and tooling  
- Ensure **reproducibility** across rebuilds and onboarding  
- Preserve **prompts + AI responses** for traceability  
- Document every architectural decision and troubleshooting step  

---

## Architectural Layers

```
Windows 11 (UI only)
        ↓
Hyper‑V (isolation boundary)
        ↓
Fedora Minimal (Podman-native OS)
        ↓
Podman Rootless (container runtime)
        ↓
Devcontainers (tooling + extensions)
        ↓
VS Code Remote‑SSH (editor interface)
```

Each layer has a single responsibility and no cross‑contamination.

---

## AI Workload Considerations

### Memory Matrix

| Model Size | Minimum RAM | Recommended RAM | Notes |
|------------|-------------|------------------|-------|
| No AI models | 4–8 GB | 8–12 GB | Standard devcontainers |
| 3B–4B | 8 GB | 12–16 GB | Light inference |
| 7B | 12 GB | 16–24 GB | Common local models |
| 13B | 24 GB | 32–48 GB | Heavy CPU load |
| 30B | 48 GB | 64–96 GB | Slow without GPU |
| 70B | 96 GB | 128–192 GB | Not recommended CPU‑only |

### GPU Notes
- Hyper‑V supports **GPU‑P** (GPU partitioning) on many NVIDIA GPUs  
- **DDA** (Discrete Device Assignment) works only on select enterprise GPUs  
- CPU‑only inference is supported but slow for models >7B  
- Devcontainers can expose GPU devices when configured correctly  

---

## Documentation Structure

```
docs/
├── introduction.md
├── ai-digest.md
├── architecture/
│   ├── overview.md
│   ├── rationale.md
│   └── why-fedora-hyperv.md
├── setup/
│   ├── prerequisites.md
│   ├── plan.md
│   ├── hyperv-creation.md
│   ├── fedora-install.md
│   └── post-install-config.md
├── troubleshooting/
├── conversations/
└── appendix/
```

Each document includes a file‑path header for traceability.

---

## Key Principles for AI Agents
- Treat Windows as **UI only**  
- Treat Fedora as **the only execution environment**  
- Treat Podman as **the container runtime of record**  
- Treat devcontainers as **the only place tooling should live**  
- Never assume global state on Windows or Fedora  
- Prefer reproducible, declarative workflows  
- Use the documentation tree as the source of truth  

---

## Intended Consumers
- Human developers  
- AI assistants  
- RAG pipelines  
- Documentation bots  
- Automated onboarding systems  
- Future maintainers  

---

## Status
The project is **actively evolving**.  
All decisions, prompts, and AI responses are preserved for transparency and reproducibility.

