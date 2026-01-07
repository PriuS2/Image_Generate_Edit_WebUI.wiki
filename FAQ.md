# FAQ - Frequently Asked Questions

Common questions and troubleshooting guide for Z-Image WebUI.

> 🇰🇷 [한국어 버전 보기](FAQ-ko)

---

## Table of Contents

1. [General Questions](#general-questions)
2. [Model & VRAM Issues](#model--vram-issues)
3. [Translation & Enhancement Issues](#translation--enhancement-issues)
4. [Image Generation Issues](#image-generation-issues)
5. [Installation Issues](#installation-issues)

---

## General Questions

### What is Z-Image WebUI?

Z-Image WebUI is a FastAPI-based web application for AI image generation using the Z-Image-Turbo model. It features Korean language support, GGUF quantization for VRAM efficiency, and AI-powered prompt enhancement.

### What are the system requirements?

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| Python | 3.8+ | 3.10+ |
| VRAM | 4GB (Q3) | 8GB+ (Q4~Q6) |
| RAM | 16GB | 32GB |
| Storage | 20GB | 50GB |

### Is it free to use?

Yes, the application itself is free and open source under the MIT License. However, if you use cloud LLM providers (OpenAI, Groq, etc.) for translation/enhancement, their respective API costs apply.

### Which LLM provider should I use?

For beginners, we recommend **Groq**:
- Free tier available
- Very fast response times
- Good quality translations

For local/offline use, try **Ollama** or **LM Studio** (no API key required).

---

## Model & VRAM Issues

### Which quantization should I choose?

Choose based on your available VRAM:

| VRAM | Recommended Quantization |
|------|-------------------------|
| 12GB+ | BF16 (best quality) |
| 8GB | Q8_0 or Q6_K |
| 6GB | Q4_K_M (recommended for most) |
| 4-5GB | Q4_K_S or Q3_K_M |
| <4GB | Q3_K_S + CPU Offloading |

### Model fails to load

**Solution 1**: Reinstall diffusers from GitHub
```bash
pip install --force-reinstall git+https://github.com/huggingface/diffusers
```

**Solution 2**: Check VRAM availability
- Close other GPU-intensive applications
- Select a lower quantization option
- Enable CPU offloading

**Solution 3**: Check internet connection
- First run requires model download (~5-12GB)
- Ensure stable internet connection

### "CUDA out of memory" error

1. **Select lower quantization** (Q4_K_S, Q3_K_M, etc.)
2. **Enable CPU Offloading** in model settings
3. **Lower resolution** (use 512×512 instead of 1024×1024)
4. **Close other applications** using GPU
5. **Reduce batch size** to 1

### Model keeps unloading automatically

This is the **Auto-Unload** feature. To adjust:

1. Go to **Settings** tab
2. Find **Auto-Unload Settings**
3. Either:
   - Increase the timeout (e.g., 30 minutes)
   - Disable auto-unload entirely

### How do I free up VRAM?

1. Click **Unload** button in the model control bar
2. Or wait for auto-unload (if enabled)
3. Close the browser tab if not using

---

## Translation & Enhancement Issues

### Translation/Enhancement buttons don't work

**Check 1**: LLM API is configured
1. Go to **Settings** tab
2. Verify **LLM Provider** is selected
3. Verify **API Key** is entered (if required)
4. Click **Save LLM Settings**

**Check 2**: API key is valid
- Verify the key is correct and not expired
- Check if you have API credits remaining

**Check 3**: Internet connection
- Translation/Enhancement requires internet (except for Ollama/LM Studio)

### Translation quality is poor

1. **Try a different model**: GPT-4o-mini or Llama-3.1 models work well
2. **Customize system prompt** in Settings for better results
3. **Be more specific** in your Korean input

### Enhancement makes prompts too long

1. Go to **Settings** tab
2. Modify the **Enhancement System Prompt**
3. Add instructions like "Keep the enhanced prompt concise" or "Limit to 100 words"

---

## Image Generation Issues

### Images look different from my prompt

1. **Use more specific descriptions**
   - Bad: "cat"
   - Good: "fluffy orange tabby cat sitting on a red cushion"

2. **Add style keywords**
   - "photorealistic", "anime style", "oil painting"

3. **Add quality keywords**
   - "high quality", "detailed", "8K", "masterpiece"

4. **Try different seeds**
   - Set seed to -1 for random variations

### Generation is slow

1. **Reduce steps**: 4-8 is usually sufficient for Turbo models
2. **Lower resolution**: Use 512×512 for testing
3. **Use Preview mode**: Quick 256×256 previews
4. **Use quantized models**: Q4_K_M is faster than BF16

### I want to reproduce an image

1. **Note the seed value** from the original generation
2. Enter the **exact same prompt**
3. Set the **same resolution**
4. Set the **same step count**
5. Set the **saved seed value**

The image should be identical.

### Generated images have artifacts

1. **Increase steps** slightly (try 8-12)
2. **Try different quantization** (higher = better quality)
3. **Adjust your prompt** to be more specific
4. **Try different seeds**

---

## Installation Issues

### "Module not found" errors

```bash
# Ensure virtual environment is activated
# Windows
venv\Scripts\activate

# Linux/macOS
source venv/bin/activate

# Reinstall requirements
pip install -r requirements.txt
```

### CUDA/GPU not detected

1. **Check NVIDIA drivers** are installed
2. **Verify CUDA version**:
   ```bash
   nvcc --version
   ```
3. **Install matching PyTorch**:
   ```bash
   # Example for CUDA 12.1
   pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121
   ```

### Port 7860 already in use

1. **Find and kill the process**:
   ```bash
   # Windows
   netstat -ano | findstr :7860
   taskkill /PID <PID> /F
   
   # Linux/macOS
   lsof -i :7860
   kill -9 <PID>
   ```

2. **Or use a different port** by modifying `app.py`

### Permission denied errors (Windows)

1. Run Command Prompt/PowerShell **as Administrator**
2. Or install to a directory with write permissions (e.g., Documents folder)

---

## Still Need Help?

- **GitHub Issues**: [Report bugs or request features](https://github.com/PriuS2/Z-Image_WebUI/issues)
- **README**: [Basic documentation](https://github.com/PriuS2/Z-Image_WebUI/blob/main/README.md)

---

## Quick Links

- [Home](Home) - Main page
- [Installation](Installation) - Installation guide
- [Usage](Usage) - Usage guide

