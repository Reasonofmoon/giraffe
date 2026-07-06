# 🎬 주간 교육 뉴스 비디오 자동화 파이프라인 상세 기술 명세서
> **Edu-News Video Automation Pipeline Specification**

이 문서는 본 로컬 PC에 구축된 **주간 교육 뉴스 비디오 자동화 파이프라인**을 다른 Windows, macOS, 또는 Linux 환경으로 이식하여 100% 동일하게 작동시키기 위한 상세 설치 가이드라인 및 기술 명세서입니다.

---

## 📌 1. 시스템 구조 및 아키텍처 (Architecture)

본 파이프라인은 구글 스프레드시트의 분석 데이터 적재부터 동영상 최종 배포까지 4가지 레이어로 유기적으로 동작합니다.

```mermaid
graph TD
    A[Google Spreadsheet<br>Weekly_Video_Flow] -->|Apps Script| B(video_pipeline.py<br>로컬 파이썬 엔진)
    B -->|Gemini 1.5 Flash| C{대본 자연스러운 구어체 윤문}
    B -->|Gemini 2.5 Flash| D{기린 표정/상황 동적 매핑}
    C --> E[edge-tts 한국어 음성 생성]
    D --> F[Kling AI v2 Pro 아바타 립싱크]
    F -->|SSL 예외/크레딧 부족 시| G[4단 Fallback 체인]
    G --> H[MoviePy 무손실 클립 병합]
    H --> I[YouTube API 자동 업로드]
    H --> J[웹 임베딩 플레이어 코드 인쇄]
```

---

## 🛠️ 2. 환경 요구 사항 및 종속성 (Requirements)

다른 로컬 환경에서 파이프라인을 실행하기 전에 아래 종속 프로그램을 반드시 설치 및 설정해야 합니다.

### A. 시스템 수준 종속성
1. **Python 3.10 이상** (환경 변수 PATH 등록 필수)
2. **FFmpeg**: 동영상 병합 및 오디오 인코딩을 위해 필수적입니다.
   * **Windows**: [FFmpeg 홈페이지](https://ffmpeg.org/download.html)에서 다운로드하여 `C:\ffmpeg\bin` 등의 경로에 두고 시스템 환경 변수 `Path`에 등록합니다.
   * **macOS**: `brew install ffmpeg`
   * **Linux**: `sudo apt install ffmpeg`

### B. Python 패키지 라이브러리
가상환경(`venv`)을 생성한 후 `requirements.txt`에 명시된 종속 패키지를 설치합니다:
```powershell
pip install google-genai requests pillow edge-tts moviepy google-auth google-auth-oauthlib google-auth-httplib2 google-api-python-client
```

---

## 🔑 3. 자격 증명 및 환경 변수 설정 (.env)

이식할 환경의 프로젝트 루트 디렉토리에 **`.env`** 파일을 생성하여 아래 자격증명을 기재합니다. 파이프라인은 기동 시 이 값을 메모리에 자동 주입합니다.

```env
# Replicate API 토큰 (SadTalker 립싱크용)
REPLICATE_API_TOKEN=r8_1gsk91W3Ti...

# Kling AI API Key (글로벌 싱가포르 리전 계정 권장)
KLING_API_KEY=kling_api_key_here

# Gemini API Key
GEMINI_API_KEY=AQ.Ab8RN6L4ew...
```

### 구글 OAuth 2.0 클라이언트 자격증명
* 스프레드시트 읽기 및 YouTube API 업로드를 위해 구글 클라우드 콘솔에서 **Desktop Application** 유형의 OAuth 2.0 클라이언트 ID를 생성합니다.
* 다운로드한 JSON 파일명을 `client_secrets.json`으로 변경하여 프로젝트 루트에 저장합니다.
* 최초 실행 시 브라우저가 열리며 `token.json` 인증 파일이 생성됩니다.

---

## 🦒 4. 상황별 기린 캐릭터 표정 매핑 시스템 (Expression Mapping)

이 시스템은 고정 아바타 모델 대신 **감정 상태에 맞는 기린 이미지**를 동적으로 선택해 비디오에 감성적 역동성을 부여합니다.

### A. 디렉토리 구성
* **이미지 보관 경로**: `C:\Users\sound\Downloads\giraffe_cropped_images_25_clean` (경로 변경 시 `video_pipeline.py` 상수 수정 필요)
* **파일명 포맷**: `giraffe_01_r1c1.png` ~ `giraffe_25_r5c5.png` (5x5 시트 배치 기준)

### B. 매핑 데이터베이스 (`expression_mapping.json`)
비전 분석 툴(`analyze_giraffe_images.py`)을 통해 생성된 표정 사전의 예시 구조입니다:
```json
{
  "1": {
    "file": "giraffe_01_r1c1.png",
    "emotion": "기쁨",
    "keywords": ["웃는", "눈을감은"],
    "description": "해맑게 웃으며 눈을 감은 기린"
  },
  "12": {
    "file": "giraffe_12_r3c2.png",
    "emotion": "놀람",
    "keywords": ["동그란눈", "당황"],
    "description": "깜짝 놀라 눈을 동그랗게 뜬 기린"
  }
}
```

### C. 동적 이미지 선택 알고리즘
1. 뉴스 대본(`narrationText`)을 읽어와 대사의 핵심 어조(기쁨, 슬픔, 놀람, 진지함 등)를 분석합니다.
2. 분석된 감정에 가장 잘 호응하는 `expression_mapping.json` 상의 최적 기린 이미지 인덱스를 동적으로 선정합니다.
3. 해당 기린 이미지 파일을 `temp/image_{idx}.jpg`로 복사하여 립싱크 비디오 렌더링에 사용합니다.

---

## 🛡️ 5. 4단 기어 연쇄 폴백(Fallback) 메커니즘

비싼 유료 API 장애나 네트워크 일시 단절 시에도 파이프라인의 **최종 비디오 생성 완수율을 100%에 가깝게 보장**하는 하이브리드 엔진 아키텍처입니다.

| 우선순위 | 기술 명칭 | 특징 | 예외 대응 처리 |
| :--- | :--- | :--- | :--- |
| **Tier 1** | **Kling AI 아바타 립싱크** | 최고의 립싱크 퀄리티, Base64 통신 | SSL 핸드셰이크 예외 완충 장치(`try-except`) 장착 |
| **Tier 2** | **Gemini Omni Flash 비디오** | 자연스러운 애니메이션 효과 | OAuth Credentials 배타성 우회 적용 |
| **Tier 3** | **SadTalker (Replicate)** | 백업 립싱크 솔루션 | Replicate SDK 라이브러리 연동 |
| **Tier 4** | **정적 Fallback (이미지+TTS)** | 무조건 성공하는 로컬 합성 | 오디오 클립 길이에 맞춰 정적 이미지 병합 |

---

## 🚀 6. 이식 후 최초 실행 방법

새로운 로컬 환경 세팅 완료 후 실행 흐름:

```powershell
# 1. 프로젝트 폴더로 이동
cd C:\Users\sound\edu-news-gk

# 2. 파이썬 가상환경 생성 및 활성화
python -m venv venv
.\venv\Scripts\activate

# 3. 필수 패키지 설치
pip install -r requirements.txt

# 4. 기린 표정 분석 데이터베이스 1회성 생성
python analyze_giraffe_images.py

# 5. 비디오 제작 파이프라인 실행
python video_pipeline.py
```

비디오 빌드가 완료되면 터미널 창에 **자동으로 아래와 같은 HTML5 웹 임베딩 비디오 태그 스니펫이 주입되어 인쇄**되므로, 즉시 원하는 웹사이트나 블로그에 삽입하여 활용하실 수 있습니다.
