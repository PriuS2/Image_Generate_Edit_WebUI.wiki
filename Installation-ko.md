# 설치 가이드

Z-Image WebUI 설치 및 설정 방법을 안내합니다.

> 🇺🇸 [View in English](Installation)

---

## 시스템 요구 사항

| 구성 요소 | 최소 사양 | 권장 사양 |
|----------|----------|----------|
| Python | 3.8+ | 3.10+ |
| VRAM | 4GB (Q3 양자화) | 8GB+ (Q4~Q6) |
| RAM | 16GB | 32GB |
| 저장 공간 | 20GB | 50GB |

---

## 빠른 시작

### Windows 사용자

```batch
# 1. Setup.bat 실행 (가상환경 생성 + 패키지 설치)
Setup.bat

# 2. Run.bat 실행 (WebUI 시작)
Run.bat
```

### Linux/macOS 사용자

```bash
# 1. 가상환경 생성
python -m venv venv
source venv/bin/activate

# 2. 패키지 설치
pip install -r requirements.txt

# 3. 실행
python app.py
```

브라우저에서 **http://localhost:7860** 접속

---

## 상세 설치

### 1. 저장소 클론

```bash
git clone https://github.com/PriuS2/Z-Image_WebUI.git
cd Z-Image_WebUI
```

### 2. 가상환경 설정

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

### 3. 패키지 설치

```bash
pip install -r requirements.txt
```

> ⚠️ **중요**: GGUF 양자화 모델 지원을 위해 diffusers GitHub 버전이 필요합니다. requirements.txt에 이미 포함되어 있습니다.

### 4. 애플리케이션 실행

```bash
python app.py
```

브라우저가 자동으로 **http://localhost:7860**에서 열립니다.

---

## 첫 실행 설정

1. **설정** 탭으로 이동
2. VRAM에 맞는 **양자화 옵션** 선택
3. **모델 로드** 클릭 (첫 실행 시 모델 다운로드, 약 5~12GB)
4. (선택) 번역/향상 기능을 위한 LLM API 설정

---

## 양자화 옵션 가이드

사용 가능한 VRAM에 따라 선택하세요:

| 옵션 | VRAM 사용량 | 품질 | 추천 대상 |
|-----|------------|-----|----------|
| BF16 (기본) | ~12GB | ⭐⭐⭐⭐⭐ 최고 | 고성능 GPU (RTX 4080+) |
| Q8_0 | ~7.2GB | ⭐⭐⭐⭐ 고품질 | RTX 3070 이상 |
| Q6_K | ~6.1GB | ⭐⭐⭐⭐ 고품질 | RTX 3060 이상 |
| **Q4_K_M** | ~5GB | ⭐⭐⭐ 균형 | **일반 사용자 추천** |
| Q4_K_S | ~4.5GB | ⭐⭐⭐ 양호 | RTX 2060 이상 |
| Q3_K_M | ~4GB | ⭐⭐ 보통 | 저사양 GPU |
| Q3_K_S | ~3.8GB | ⭐⭐ 보통 | 최저 VRAM |

> 💡 **Tip**: 처음 사용 시 Q4_K_M을 추천합니다. 품질과 VRAM 사용량의 균형이 좋습니다.

---

## 설치 문제 해결

### 모델 로드 실패

```bash
# diffusers GitHub 버전 재설치
pip install --force-reinstall git+https://github.com/huggingface/diffusers
```

### CUDA를 찾을 수 없음

CUDA 버전에 맞는 PyTorch를 설치했는지 확인하세요:
```bash
# CUDA 버전 확인
nvcc --version

# 맞는 PyTorch 설치 (CUDA 12.1 예시)
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121
```

### 권한 오류 (Windows)

명령 프롬프트 또는 PowerShell을 관리자 권한으로 실행하거나, 설치 디렉터리에 쓰기 권한이 있는지 확인하세요.

---

## 다음 단계

- [사용 가이드](Usage-ko) - 모든 기능 사용법
- [FAQ](FAQ-ko) - 자주 묻는 질문 및 문제 해결

