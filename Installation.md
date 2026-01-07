# Installation Guide

This guide explains how to install and set up Z-Image WebUI.

> 🇰🇷 [한국어 버전 보기](Installation-ko)

---

## System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| Python | 3.8+ | 3.10+ |
| VRAM | 4GB (Q3 quantization) | 8GB+ (Q4~Q6) |
| RAM | 16GB | 32GB |
| Storage | 20GB | 50GB |

---

## Quick Start

### Windows Users

```batch
# 1. Run Setup.bat (creates virtual environment + installs packages)
Setup.bat

# 2. Run Run.bat (starts WebUI)
Run.bat
```

### Linux/macOS Users

```bash
# 1. Create virtual environment
python -m venv venv
source venv/bin/activate

# 2. Install packages
pip install -r requirements.txt

# 3. Run
python app.py
```

Open your browser and go to **http://localhost:7860**

---

## Detailed Installation

### 1. Clone Repository

```bash
git clone https://github.com/PriuS2/Z-Image_WebUI.git
cd Z-Image_WebUI
```

### 2. Set Up Virtual Environment

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/macOS:**
```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install Packages

```bash
pip install -r requirements.txt
```

> ⚠️ **Important**: GGUF quantized model support requires the GitHub version of diffusers. This is already included in requirements.txt.

### 4. Run the Application

```bash
python app.py
```

The browser will open automatically at **http://localhost:7860**

---

## First Run Setup

1. Go to the **Settings** tab
2. Select **Quantization Option** based on your VRAM
3. Click **Load Model** (first run will download the model, ~5-12GB)
4. (Optional) Set up LLM API for translation/enhancement features

---

## Quantization Options Guide

Choose based on your available VRAM:

| Option | VRAM Usage | Quality | Recommended For |
|--------|------------|---------|-----------------|
| BF16 (Default) | ~12GB | ⭐⭐⭐⭐⭐ Best | High-end GPU (RTX 4080+) |
| Q8_0 | ~7.2GB | ⭐⭐⭐⭐ High | RTX 3070 or better |
| Q6_K | ~6.1GB | ⭐⭐⭐⭐ High | RTX 3060 or better |
| **Q4_K_M** | ~5GB | ⭐⭐⭐ Balanced | **Recommended for most users** |
| Q4_K_S | ~4.5GB | ⭐⭐⭐ Good | RTX 2060 or better |
| Q3_K_M | ~4GB | ⭐⭐ Fair | Low VRAM GPU |
| Q3_K_S | ~3.8GB | ⭐⭐ Fair | Minimum VRAM |

> 💡 **Tip**: Start with Q4_K_M if you're unsure. It offers a good balance between quality and VRAM usage.

---

## Troubleshooting Installation

### Model Load Failure

```bash
# Reinstall diffusers from GitHub
pip install --force-reinstall git+https://github.com/huggingface/diffusers
```

### CUDA Not Found

Make sure you have the correct PyTorch version for your CUDA:
```bash
# Check your CUDA version
nvcc --version

# Install matching PyTorch (example for CUDA 12.1)
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121
```

### Permission Errors (Windows)

Run Command Prompt or PowerShell as Administrator, or ensure the installation directory has write permissions.

---

## Next Steps

- [Usage Guide](Usage) - Learn how to use all features
- [FAQ](FAQ) - Common questions and troubleshooting

