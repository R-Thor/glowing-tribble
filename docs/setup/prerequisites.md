# Prerequisites

## Overview
This document lists the required components, settings, and resources needed before creating the Fedora Minimal virtual machine that will serve as the Podman‑based devcontainer host for the *glowing‑tribble* project.

The goal is to ensure a clean, reproducible starting point with no ambiguity and no hidden dependencies.

---

## 1. Windows 11 Requirements

### Supported Edition
- Windows 11 Pro, Enterprise, or Education  
  (Hyper‑V is not available on Windows 11 Home without workarounds, which this project intentionally avoids.)

### Required Windows Features
Enable the following built‑in features:

- **Hyper‑V**
  - Hyper‑V Management Tools  
  - Hyper‑V Platform  
- **Virtual Machine Platform**
- **Windows Subsystem for Linux** (optional, not used in this project but often already enabled)

These features must be enabled through:
- *Control Panel → Turn Windows features on or off*, or  
- PowerShell (documented later in the setup guide)

---

## 2. Hardware Requirements

### Minimum
- **8 GB RAM**  
- **2 CPU cores**  
- **20 GB free disk space**

### Recommended (for smooth devcontainer builds)
- **16 GB RAM**  
- **4+ CPU cores**  
- **40–60 GB free disk space**  
- SSD storage

Hyper‑V benefits significantly from fast storage and adequate RAM.

## 2.1 Memory Requirements for AI Workloads

The baseline memory requirements listed earlier (8–16 GB) are sufficient for general development and devcontainer workflows.  
However, **AI model execution requires significantly more RAM**, especially when running models locally inside Podman containers.

Use the following matrix to determine how much memory to allocate to the Hyper‑V VM:

### Memory Sizing Matrix for Local AI Models

| Model Size | Typical Use Case | Minimum RAM | Recommended RAM | Notes |
|------------|------------------|-------------|------------------|-------|
| **No AI models** | Standard devcontainers, web dev, backend dev | 4–8 GB | 8–12 GB | Baseline glowing‑tribble workflow |
| **3B–4B models** | Small LLMs, embeddings, lightweight inference | 8 GB | 12–16 GB | CPU‑only inference is slow but workable |
| **7B models** | General‑purpose LLMs (Llama‑2/3 7B, Mistral 7B) | 12 GB | 16–24 GB | Most common local model size |
| **13B models** | More capable LLMs, coding assistants | 24 GB | 32–48 GB | CPU‑only inference becomes slow |
| **30B models** | Advanced reasoning, high‑quality output | 48 GB | 64–96 GB | Requires swap tuning; slow on CPU |
| **70B models** | Large‑scale experimentation | 96 GB | 128–192 GB | Not recommended without GPU acceleration |

### Key Notes

- These numbers assume **CPU‑only inference** inside the VM.  
- If you plan to run multiple models or serve them concurrently, increase RAM accordingly.  
- Hyper‑V dynamic memory is **not recommended** for AI workloads — allocate fixed RAM.  
- If you plan to use GPU passthrough (see next section), RAM requirements may decrease slightly.

---

## 2.2 GPU Considerations for AI Model Execution

Running AI models efficiently typically requires GPU acceleration.  
Hyper‑V does not support full PCIe passthrough, but it *does* support GPU‑assisted workloads through:

### 1. **Discrete Device Assignment (DDA)**  
- Allows passing a physical GPU directly to a VM  
- Only supported on specific GPUs (mostly enterprise NVIDIA cards)  
- Requires the host to relinquish the GPU entirely  
- Not supported on most consumer GPUs

### 2. **GPU‑P (GPU Partitioning)**  
- Supported on many NVIDIA consumer GPUs  
- Allows sharing the GPU between Windows and the VM  
- Requires Windows 11 + WDDM 2.5+ drivers  
- Requires PowerShell configuration  
- Works well for inference workloads  
- Not officially supported by Fedora, but works with correct drivers

### 3. **CPU‑only fallback**  
- Works everywhere  
- Slow for models above 7B  
- Useful for development, not production inference

---

## GPU Setup Notes for Fedora on Hyper‑V

### If using GPU‑P (recommended where available):

- Ensure your GPU supports GPU partitioning  
- Install the latest NVIDIA drivers on Windows  
- Enable GPU‑P via PowerShell  
- Assign a GPU partition to the VM  
- Install CUDA or ROCm *inside the VM* depending on GPU type  
- Configure Podman containers to access GPU devices

### If using CPU‑only:

- No GPU configuration required  
- Expect slower inference  
- Use quantized models (Q4_K_M, Q5_K_M, Q8_0) for best performance  
- Increase RAM to compensate

---

## Summary of AI‑Related Hardware Requirements

- **RAM is the primary bottleneck** for local AI models  
- **GPU acceleration is optional but highly beneficial**  
- **Hyper‑V supports GPU‑P**, which is the most practical option for consumer hardware  
- **CPU‑only inference is viable** for 3B–7B models with enough RAM  
- **Fixed memory allocation** is strongly recommended for AI workloads


---

## 3. Fedora Minimal ISO

Download the latest Fedora Server or Fedora Cloud Base Minimal ISO from:

- https://getfedora.org

You will use this ISO to install Fedora inside Hyper‑V.

---

## 4. SSH Key Pair

You will need an SSH key pair for VS Code Remote‑SSH access.

If you do not already have one, generate it on Windows:

```
ssh-keygen -t ed25519
```

This produces:
- A private key (kept on Windows)
- A public key (added to the Fedora VM)

SSH keys ensure secure, passwordless access to the VM.

---

## 5. VS Code Requirements

Install:

- **Visual Studio Code**
- **Remote‑SSH extension**
- **Dev Containers extension**

These allow Windows to act purely as the UI layer while all compute happens inside the Fedora VM.

---

## 6. Network Requirements

- The Hyper‑V VM must have access to the internet  
- A virtual switch must be available (External recommended)  
- SSH port (22) must be reachable from the Windows host  

Networking is configured during VM creation.

---

## 7. Optional but Recommended Tools

### Windows Terminal
A cleaner, more flexible terminal experience than PowerShell alone.

### Git for Windows
Useful for cloning repositories before connecting to the VM.

---

## Summary

Before proceeding, ensure you have:

- Windows 11 with Hyper‑V enabled  
- Adequate hardware resources  
- Fedora Minimal ISO downloaded  
- SSH key pair ready  
- VS Code with Remote‑SSH + Dev Containers extensions  
- A working external virtual switch in Hyper‑V  

With these prerequisites in place, you are ready to create the Fedora VM.
