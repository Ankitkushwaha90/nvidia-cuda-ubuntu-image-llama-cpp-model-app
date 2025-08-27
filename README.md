---
title: Cyber LLM - Dockerized Environment with CUDA + LLaMA + Flask/FastAPI
description: GPU-accelerated Docker environment for llama-cpp-python with CUDA, Flask, FastAPI, and cybersecurity tools.
---

# 🚀 Cyber LLM - Dockerized Environment with CUDA + LLaMA + Flask/FastAPI

This project provides a **GPU-accelerated Docker environment** for running `llama-cpp-python` with CUDA, along with useful tools for **AI + Cybersecurity research**.  
It uses **Miniconda** for environment management.

---

## 🔧 Features

- ✅ **CUDA 12.1 + Ubuntu 22.04** (NVIDIA Base Image)  
- ✅ **Miniconda environment** (`cyber_llm`) with Python 3.10  
- ✅ **Flask + FastAPI + Uvicorn + Streamlit + Gradio**  
- ✅ **Cybersecurity tools**: `python-nmap`, `python-whois`, `dnspython`  
- ✅ **GPU-accelerated** `llama-cpp-python` with cuBLAS  

---

## 📦 Build Docker Image

### Requirements

- NVIDIA GPU + Drivers installed  
- Docker + NVIDIA Container Toolkit (`nvidia-docker2`) installed  

### Steps

```bash
# Clone repo
git clone https://github.com/ankitkushwaha90/cyber-llm-docker.git
cd cyber-llm-docker
```

### ▶️ Run Container

To run with GPU support:
```ssh
docker run --gpus all -it --rm -p 8000:8000 cyber-llm
```
```ssh
📂 Project Structure
.
├── Dockerfile        # CUDA + Conda + llama-cpp setup
├── app.py            # Your LLM app (Flask/FastAPI/Streamlit)
└── README.md         # Project documentation
```
### ⚡ Example Usage

- Inside the container, your app will run at:

- FastAPI/Flask API → http://localhost:8000

- Streamlit/Gradio UI → http://localhost:8000

### 🔍 Troubleshooting

Ensure nvidia-smi works before running Docker

If CUDA is not detected, rebuild image with updated nvidia-container-toolkit

For CPU-only version, replace:
```dockerfile
RUN CMAKE_ARGS="-DLLAMA_CUBLAS=ON" pip install llama-cpp-python --prefer-binary
```

with:
```dockerfile
RUN pip install llama-cpp-python --prefer-binary
```

# Build image
```ssh
docker build -t cyber-llm .
```
