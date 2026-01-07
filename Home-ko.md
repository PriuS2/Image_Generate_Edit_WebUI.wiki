# Z-Image WebUI

Z-Image WebUI Wiki에 오신 것을 환영합니다!

Z-Image WebUI는 [Z-Image-Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) 모델을 기반으로 한 FastAPI 웹 애플리케이션입니다.

> 🇺🇸 [View in English](Home)

---

## 왜 Z-Image WebUI인가?

- ⚡ **빠른 생성**: Turbo 모델로 4~12 스텝만에 고품질 이미지 생성
- 🇰🇷 **한국어 지원**: 한국어 프롬프트 자동 번역 및 AI 향상
- 💾 **VRAM 절약**: GGUF 양자화로 3.8GB~7.2GB VRAM만으로 실행 가능
- 🤖 **AI 프롬프트 향상**: LLM을 활용한 프롬프트 자동 개선

---

## 스크린샷

### 메인 인터페이스 - 이미지 생성
![메인 인터페이스](https://raw.githubusercontent.com/PriuS2/Z-Image_WebUI/main/Assets/01_webui.png)

### 갤러리
![갤러리](https://raw.githubusercontent.com/PriuS2/Z-Image_WebUI/main/Assets/02_갤러리.png)

### 설정
![설정](https://raw.githubusercontent.com/PriuS2/Z-Image_WebUI/main/Assets/05_Settings.png)

---

## 주요 기능

### 🎨 이미지 생성
- 512x512부터 1024x1024까지 다양한 해상도
- 재현 가능한 결과를 위한 시드 컨트롤
- 배치 생성 (한 번에 1~10장)
- 256x256 빠른 미리보기 모드

### 🌐 프롬프트 도구
- **자동 번역**: 한국어 → 영어 실시간 번역
- **AI 향상**: 간단한 프롬프트를 상세하게 확장
- **템플릿**: 인물, 풍경, 애니메이션 등 미리 정의된 템플릿

### 💾 모델 관리
- BF16 기본 모델 - 최고 품질 (~12GB VRAM)
- GGUF 양자화 옵션 (Q3~Q8)
- VRAM 부족 시 CPU 오프로딩
- 비활성 시 자동 언로드로 VRAM 절약

### 🔧 LLM Provider 지원
- OpenAI, Groq, Together AI, Ollama, LM Studio, OpenRouter, 커스텀

---

## 빠른 링크

- [설치 가이드](Installation-ko) - 설치 및 설정 방법
- [사용 가이드](Usage-ko) - 모든 기능 사용법
- [FAQ](FAQ-ko) - 자주 묻는 질문 및 문제 해결

---

## 크레딧

- [Tongyi-MAI/Z-Image-Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) - 이미지 생성 모델
- [jayn7/Z-Image-Turbo-GGUF](https://huggingface.co/jayn7/Z-Image-Turbo-GGUF) - GGUF 양자화 모델
- [Hugging Face Diffusers](https://github.com/huggingface/diffusers) - 파이프라인 프레임워크

---

## 라이선스

이 프로젝트는 MIT 라이선스로 배포됩니다. 자세한 내용은 [LICENSE](https://github.com/PriuS2/Z-Image_WebUI/blob/main/LICENSE) 파일을 참조하세요.

