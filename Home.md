# Z-Image WebUI

Welcome to the Z-Image WebUI Wiki!

Z-Image WebUI is a FastAPI-based web application for AI image generation using the [Z-Image-Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) model.

> 🇰🇷 [한국어 버전 보기](Home-ko)

---

## Why Z-Image WebUI?

- **Fast Generation**: Generate high-quality images in just 4-12 steps with the Turbo model
- **Korean Support**: Automatic Korean to English prompt translation with AI enhancement
- **VRAM Efficient**: Run with only 3.8GB~7.2GB VRAM using GGUF quantization
- **AI Prompt Enhancement**: Automatically improve prompts using LLM

---

## Screenshots

### Main Interface - Image Generation
![Main Interface](https://raw.githubusercontent.com/PriuS2/Z-Image_WebUI/main/Assets/01_webui.png)

### Gallery
![Gallery](https://raw.githubusercontent.com/PriuS2/Z-Image_WebUI/main/Assets/02_갤러리.png)

### Settings
![Settings](https://raw.githubusercontent.com/PriuS2/Z-Image_WebUI/main/Assets/05_Settings.png)

---

## Key Features

### Image Generation
- Multiple resolutions from 512x512 to 1024x1024
- Seed control for reproducible results
- Batch generation (1-10 images at once)
- Quick preview mode (256x256)

### Prompt Tools
- **Auto Translation**: Korean → English real-time translation
- **AI Enhancement**: Expand simple prompts into detailed descriptions
- **Templates**: Pre-defined templates for portraits, landscapes, anime, etc.

### Model Management
- BF16 base model for highest quality (~12GB VRAM)
- GGUF quantization options (Q3~Q8)
- CPU offloading for low VRAM situations
- Auto-unload for VRAM savings

### LLM Provider Support
- OpenAI, Groq, Together AI, Ollama, LM Studio, OpenRouter, Custom

---

## Quick Links

- [Installation Guide](Installation) - How to install and set up
- [Usage Guide](Usage) - How to use all features
- [FAQ](FAQ) - Frequently asked questions and troubleshooting

---

## Credits

- [Tongyi-MAI/Z-Image-Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) - Image generation model
- [jayn7/Z-Image-Turbo-GGUF](https://huggingface.co/jayn7/Z-Image-Turbo-GGUF) - GGUF quantized models
- [Hugging Face Diffusers](https://github.com/huggingface/diffusers) - Pipeline framework

---

## License

This project is distributed under the MIT License. See the [LICENSE](https://github.com/PriuS2/Z-Image_WebUI/blob/main/LICENSE) file for details.

