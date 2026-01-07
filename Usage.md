# Usage Guide

This guide explains how to use all features of Z-Image WebUI.

> 🇰🇷 [한국어 버전 보기](Usage-ko)

---

## Table of Contents

1. [Loading the Model](#loading-the-model)
2. [Generating Images](#generating-images)
3. [Prompt Tools](#prompt-tools)
4. [Gallery Tab](#gallery-tab)
5. [History Tab](#history-tab)
6. [Favorites Tab](#favorites-tab)
7. [Settings Tab](#settings-tab)

---

## Loading the Model

Before generating images, you must load the model first.

![Main Interface](https://raw.githubusercontent.com/PriuS2/Z-Image_WebUI/main/Assets/01_webui.png)

### Model Control Bar

Located at the top of the screen:

| Element | Description |
|---------|-------------|
| **Model Status** | 🔴 Red = Not loaded, 🟢 Green = Loaded |
| **Quantization** | Select BF16 (default), Q8, Q6, Q4, etc. |
| **CPU Offloading** | Check if VRAM is insufficient (uses RAM) |
| **Load Button** | Load the model into memory |
| **Unload Button** | Unload the model from memory |

### Loading Steps

1. Select **Quantization Option** (based on your VRAM)
2. (Optional) Enable **CPU Offloading** if VRAM is low
3. Click **Load** button
4. Wait for the model to load (first run downloads the model)

---

## Generating Images

### Prompt Input

#### Korean Input Area
- Enter your desired image description in Korean
- Click **Translate** to automatically convert to English

#### English Prompt Area
- The actual prompt used for image generation
- Translation results appear here
- You can write or edit directly in English

### Generation Settings

| Setting | Description | Default | Recommended |
|---------|-------------|---------|-------------|
| **Resolution** | Image size | 512×512 | Based on use case |
| **Seed** | Random seed value | -1 (random) | Fixed value for reproduction |
| **Steps** | Generation steps | 8 | 4~12 |
| **Count** | Images to generate at once | 1 | 1~4 |

#### Resolution Options

| Option | Size | Use Case |
|--------|------|----------|
| 512×512 | Square | Default, fast generation |
| 768×768 | Square | Medium quality |
| 1024×1024 | Square | High quality, uses more VRAM |
| 512×768 | Portrait | People, vertical composition |
| 768×512 | Landscape | Scenery, horizontal composition |
| Custom | User-defined | Special aspect ratios |

#### Understanding Seeds

- **-1**: Generate different random images each time
- **Fixed value (e.g., 12345)**: Reproduce the same image with the same prompt

> 💡 **Tip**: Note down the seed value when you get an image you like!

### Generation Buttons

| Button | Function |
|--------|----------|
| **Preview** 👁️ | Quick test at 256×256 low resolution |
| **Generate** 🎨 | Full generation at set resolution |

#### Recommended Workflow

1. Use **Preview** to test prompts quickly
2. Check results and modify prompts
3. When satisfied, use **Generate** for high-resolution output

---

## Prompt Tools

| Button | Icon | Function |
|--------|------|----------|
| **Template** | 📋 | Select pre-defined prompt templates |
| **Translate** | 🌐 | Auto-translate Korean → English |
| **AI Enhance** | ✨ | Expand simple prompts into detailed descriptions |

### Using Templates

1. Click 📋 Template button
2. Select a category (Portrait, Landscape, Anime, etc.)
3. Click the desired template
4. Prompt is automatically filled in

### Using Translation

1. Write your description in the Korean input area
   - Example: "마법의 숲에서 요정이 날아다니는 장면"
2. Click 🌐 Translate button
3. English prompt is automatically generated

### Using AI Enhancement

1. Enter a simple prompt
   - Example: "cat"
2. Click ✨ AI Enhance button
3. Expanded into a detailed prompt
   - Example: "A fluffy orange cat with bright green eyes, sitting elegantly on a velvet cushion, soft natural lighting, detailed fur texture, photorealistic style"

> ⚠️ Translation/AI Enhancement requires LLM API setup in the **Settings** tab.

---

## Gallery Tab

View and manage all generated images.

![Gallery](https://raw.githubusercontent.com/PriuS2/Z-Image_WebUI/main/Assets/02_갤러리.png)

### Features

| Feature | Description |
|---------|-------------|
| **Image Grid** | Thumbnail view of generated images |
| **Refresh** | Reload gallery list |
| **Click Image** | View image in large size |

### Image Details

Clicking an image opens a modal with:
- **Full-size** image view
- **Metadata** information
  - Prompt used
  - Seed value
  - Resolution
  - Generation date/time
  - Model/quantization used

### Image Storage Location

Generated images are automatically saved to the `outputs/` folder.

---

## History Tab

Manage your prompt usage history.

![History](https://raw.githubusercontent.com/PriuS2/Z-Image_WebUI/main/Assets/03_history.png)

### History Item Information

Each history item displays:

| Display | Description |
|---------|-------------|
| **Date/Time** | When the prompt was used |
| **KR** | Korean prompt (if available) |
| **US** | English prompt |
| **Conversation N messages** | Number of images generated in that session |

### Button Functions

| Button | Function |
|--------|----------|
| **Restore Conversation** | Start new conversation with that prompt + show previous images |
| **Use** | Copy prompt to input area only |
| **Delete** 🗑️ | Delete entire history (caution!) |

---

## Favorites Tab

Save and manage frequently used prompts.

![Favorites](https://raw.githubusercontent.com/PriuS2/Z-Image_WebUI/main/Assets/04_favorite.png)

### Adding to Favorites

1. Enter a prompt in the Conversation tab
2. Click the ⭐ button next to the input area
3. Enter a name for the favorite
4. Click **Save**

### Using Favorites

| Button | Function |
|--------|----------|
| **Use** | Copy prompt to input area |
| **Delete** | Remove from favorites |

---

## Settings Tab

Manage all application settings.

![Settings](https://raw.githubusercontent.com/PriuS2/Z-Image_WebUI/main/Assets/05_Settings.png)

### Model Settings

| Setting | Description |
|---------|-------------|
| **Quantization** | Select model compression level |
| **CPU Offloading** | Use RAM when VRAM is insufficient |

### Auto-Unload Settings

Automatically unload the model when inactive to save VRAM.

| Setting | Description | Default |
|---------|-------------|---------|
| **Enable Auto-Unload** | Turn feature on/off | On |
| **Auto-Unload Time** | Wait time before unloading | 10 minutes |

### LLM API Settings

Configure LLM for translation and prompt enhancement.

| Provider | Description | API Key Required |
|----------|-------------|------------------|
| **OpenAI** | GPT-4o, GPT-4o-mini, etc. | ✅ Required |
| **Groq** | Llama, Mixtral (fast!) | ✅ Required |
| **Together AI** | Various open-source models | ✅ Required |
| **OpenRouter** | Multiple model integration | ✅ Required |
| **Ollama** | Local LLM | ❌ Not required |
| **LM Studio** | Local LLM | ❌ Not required |

#### Setup Steps

1. Select **LLM Provider**
2. Enter **API Key** (obtain from the service)
3. Select **Model** (or enter manually)
4. Click **Save LLM Settings**

> 💡 **Tip**: Groq is recommended for beginners. It's free and very fast!

### System Prompt Settings

Customize the instructions sent to the LLM for translation and enhancement.

### Output Settings

Customize generated image filename patterns:

| Pattern | Example |
|---------|---------|
| Date_Time_Seed | `20241211_143052_123456.png` |
| Prompt_Seed | `beautiful_landscape_123456.png` |
| image_Counter_Seed | `image_001_123456.png` |

---

## Pro Tips

### Writing Good Prompts

1. **Be specific**: "cat" → "a fluffy orange cat with bright green eyes"
2. **Specify style**: "oil painting style", "anime style", "photorealistic"
3. **Add quality tags**: "high quality", "detailed", "8K", "masterpiece"
4. **Describe lighting**: "soft natural lighting", "dramatic shadows", "golden hour"
5. **Describe composition**: "close-up portrait", "wide angle shot", "bird's eye view"

### Efficient Workflow

1. Use Preview for quick testing
2. Note down good seed values
3. Modify prompt → test again
4. Generate high-resolution when finalized
5. Save good prompts to Favorites

### VRAM Saving Tips

1. Enable auto-unload feature
2. Load model only when needed
3. Use quantized models (Q4_K_M, etc.)
4. Enable CPU offloading

---

## Next Steps

- [FAQ](FAQ) - Frequently asked questions and troubleshooting
- [Home](Home) - Back to main page

