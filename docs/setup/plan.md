# Setup Plan

## Overview
This document defines the high‑level plan for building the Fedora Minimal virtual machine that will serve as the Podman‑based devcontainer host for the *glowing‑tribble* project.  
The primary objective is to install Fedora Minimal with the SSH server enabled, minimize time spent in the Hyper‑V console, and transition to Windows Terminal + SSH as early as possible.

This plan guides the detailed setup documents that follow.

---

## Primary Objective
Install **Fedora Minimal** with **SSH server enabled**, obtain the VM’s IP address, and switch to **SSH‑only interaction** from Windows Terminal.  
The Hyper‑V console should be used only for:

- Initial boot  
- Installer interaction  
- First login to retrieve the IP address  

All further configuration happens over SSH.

---

## High‑Level Sequence

### 1. Prepare the Windows Host
- Enable Hyper‑V and required virtualization features  
- Confirm hardware resources  
- Download Fedora Minimal ISO  
- Generate or locate an SSH key pair  
- Install VS Code with Remote‑SSH and Dev Containers extensions  

---

### 2. Create the Hyper‑V Virtual Machine
- Create a Generation 2 VM  
- Attach Fedora Minimal ISO  
- Configure an External Virtual Switch  
- Disable Secure Boot if required  
- Allocate fixed RAM (see memory matrix for AI workloads)  
- Create a clean VHDX disk  

---

### 3. Install Fedora Minimal
- Boot from ISO  
- Select **Minimal Install**  
- Ensure networking is enabled  
- Ensure SSH server is installed  
- Create an administrative user  
- Use automatic partitioning for reproducibility  

---

### 4. First Boot and Network Verification
- Log in once via Hyper‑V console  
- Run `ip a` to retrieve the VM’s IP address  
- Confirm SSH service is active  

---

### 5. Connect via SSH from Windows
From Windows Terminal:

```
ssh <username>@<vm-ip>
```

Once SSH access is confirmed, the Hyper‑V console is no longer needed.

---

### 6. Post‑Install Hardening (Optional)
- Add SSH public key to `authorized_keys`  
- Disable password authentication  
- Apply system updates  
- Confirm firewall rules allow SSH  

---

### 7. Prepare for Podman and Devcontainers
- Update system packages  
- Confirm cgroups v2 and systemd behavior  
- Install Podman  
- Validate rootless container support  
- Prepare for VS Code Remote‑SSH devcontainer workflows  

---

## Memory Requirements for AI Workloads

### Memory Sizing Matrix

| Model Size | Minimum RAM | Recommended RAM | Notes |
|------------|-------------|------------------|-------|
| No AI models | 4–8 GB | 8–12 GB | Standard devcontainers |
| 3B–4B | 8 GB | 12–16 GB | Light inference |
| 7B | 12 GB | 16–24 GB | Common local models |
| 13B | 24 GB | 32–48 GB | Heavy CPU load |
| 30B | 48 GB | 64–96 GB | Slow without GPU |
| 70B | 96 GB | 128–192 GB | Not recommended CPU‑only |

**Note:** Hyper‑V dynamic memory is not recommended for AI workloads.

---

## GPU Considerations for AI Workloads

### Supported Approaches
- **GPU‑P (GPU Partitioning)** — supported on many NVIDIA consumer GPUs  
- **DDA (Discrete Device Assignment)** — supported on select enterprise GPUs  
- **CPU‑only fallback** — works everywhere but slower for >7B models  

### GPU‑P Notes
- Requires Windows 11 + modern WDDM drivers  
- Allows sharing GPU between host and VM  
- Requires PowerShell configuration  
- Requires installing CUDA/ROCm inside Fedora  

### CPU‑Only Notes
- No GPU configuration required  
- Use quantized models for best performance  
- Increase RAM to compensate  

---

## Outcome
Following this plan results in:

- A clean Fedora Minimal VM  
- SSH‑accessible immediately after installation  
- A predictable, isolated environment  
- A foundation ready for Podman and devcontainer development  
- Minimal reliance on the Hyper‑V console  
- A reproducible baseline for future rebuilds  

This plan document serves as the roadmap for the detailed setup instructions that follow.

