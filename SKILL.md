---
name: Video Generator Pipeline
description: 구글 스프레드시트 데이터를 바탕으로 Kling AI Avatar v2 Pro 및 Gemini Omni Flash 모델을 사용해 한국어 구어체 보도문으로 자연스럽게 말하는 립싱크 아바타 숏폼 비디오를 빌드하고 YouTube에 자동 업로드합니다. 비디오 제작, 숏폼 빌드, 립싱크 아바타, 쇼츠 자동화, 영상 업로드 관련 지시가 있을 때 반드시 이 스킬을 가동하여 video_pipeline.py를 실행하십시오.
triggers:
  - /generate-video
  - "비디오 빌드해줘"
  - "영상 자동화 돌려줘"
  - "립싱크 아바타 영상 생성"
  - "쇼츠 제작해줘"
  - "아바타 비디오 다시 만들어줘"
  - "캐릭터 표정 선택 비디오 생성"
---

# 🎬 Video Generator Pipeline (/generate-video)

이 스킬은 구글 스프레드시트의 주간 교육 뉴스 트렌드 데이터를 읽어와서, 고해상도 아바타 캐릭터 립싱크 뉴스 쇼츠(Shorts) 영상을 생성하고 YouTube 채널에 자동 업로드하는 원스톱 파이프라인 제어 스킬입니다.

## 👥 캐릭터 정의 (상황/표정 동적 매핑 기린 아바타)
* **기동 캐릭터 (기린 25 크롭 시트)**: `C:\Users\sound\Downloads\giraffe_cropped_images_25_clean` 디렉토리 내에 25개의 감정별 기린 캐릭터 표정 이미지가 존재합니다. 
* **감정 어조 매핑**: 파이프라인이 기동되면 각 뉴스 클립의 대사(`narrationText`)를 실시간 분석하여 **[기쁨, 슬픔, 놀람, 진지함, 신남, 차분함, 화남, 당황, 사랑]** 중 가장 알맞은 표정의 기린 이미지를 동적으로 픽업해 립싱크 비디오에 얹어줍니다. (이를 통해 캐릭터의 상황별 표정 변화가 자연스럽게 비디오에 적용됩니다.)
* **폴백**: 캐릭터 디렉토리나 매핑 정보가 존재하지 않을 경우, 기본 고정 아바타([base_avatar.png](file:///C:/Users/sound/edu-news-gk/base_avatar.png))로 즉시 안전하게 Fallback 작동합니다.

## ⚙️ 주요 핵심 기능 시스템

### 1. ✍️ LLM 뉴스 스크립트 실시간 윤문 필터
* 스프레드시트의 거칠고 딱딱한 텍스트("첫째, 학습 동기가 저하되고 낙제율이 심각합니다")를 읽어온 즉시, **Gemini 1.5 Flash** 모델을 통해 한국어 AI 앵커 아바타가 말하기에 100% 자연스럽고 부드럽게 이어지는 **고품격 뉴스 보도체 구어체**로 실시간 교정(윤문)한 후 렌더링에 진입합니다.

### 2. 🗣️ Kling AI Avatar v2 Pro 네이티브 연동 (Base64)
* 로컬의 기린 아바타 이미지와 오디오를 내부에서 Base64로 네이티브 인코딩(접두사 제거)하여 API에 실어 보냅니다.
* 태스크 접수(`POST /v1/videos/avatar/image2video`) 후 15초 간격으로 비동기 렌더링 상태를 폴링(Polling) 추적하여 성공 시 동영상을 다운로드합니다.

### 3. 🛡️ 일시적 네트워크 / SSL 완충 예외 처리
* 폴링 루프 내부에 개별 `try-except` 완충 장치가 장착되어 있어, 폴링 중 임시 네트워크 리셋이나 SSL Handshake 알럿(`TLSV1_ALERT_INTERNAL_ERROR`)이 발생하더라도 프로세스를 포기하지 않고 다음 주기(15초 후)에 재시도하여 **모든 클립이 립싱크 누락 없이 끝까지 완성**되도록 보장합니다.

### 4. 🔀 4단 기어 연쇄 폴백(Fallback) 체인
* **[Tier 1]** Kling AI 아바타 립싱크 (KLING_API_KEY 가 .env에 있으면 최우선 작동)
* **[Tier 2]** Gemini Omni Flash 비디오 생성 (OAuth User Credentials + API Key 주입 우회)
* **[Tier 3]** SadTalker 립싱크 (Replicate API Token 연동)
* **[Tier 4]** 정적 Fallback (MoviePy를 이용한 정적 아바타 + TTS 오디오 합성)

### 🤖 5. Antigravity 이미지 자동 복구 프로세스 (Auto-image Regeneration)
* 만약 특정 아바타 이미지의 픽셀 크기가 지나치게 적어 Kling AI 립싱크 API 가 `Image pixel is invalid` 오류를 뿜으며 실패할 경우, Antigravity AI 코딩 어시스턴트는 즉시 내장된 이미지 제너레이터 툴(`generate_image`)을 가동하여 해당 뉴스 클립의 감정에 완벽히 부합하는 고해상도(768x768 이상) 캐릭터 이미지를 **자동 재생성**하여 `temp/image_{idx}.jpg` 자리에 주입하고 파이프라인을 재기동합니다.
* **생성용 추천 프롬프트 예시**: `A beautiful cute giraffe facing front, expressing [EMOTION] emotion, close-up news anchor style, clean white background, 3D sculpted clay diorama style, high resolution`

---

## 🛠️ 실행 가이드

1. **환경 변수 구성 (.env)**:
   * 프로젝트 폴더 내 **[.env](file:///C:/Users/sound/edu-news-gk/.env)** 파일에 자격증명을 기재해 두면 파이썬이 자동으로 로드합니다.
   * `REPLICATE_API_TOKEN` 및 `KLING_API_KEY` 가 올바르게 기입되어 있는지 확인해 주세요.

2. **실행 명령**:
   * 아래 명령어를 PowerShell 터미널에서 구동하여 전체 파이프라인을 작동시킵니다.
   ```powershell
   # 1. 파이프라인 프로젝트 디렉토리 이동
   cd C:\Users\sound\edu-news-gk
   
   # 2. 가상환경 활성화
   .\venv\Scripts\activate
   
   # 3. 비디오 렌더링 및 업로드 실행
   python video_pipeline.py
   ```

3. **결과 검수**:
   * 생성된 최종 숏폼 비디오는 [final_output.mp4](file:///C:/Users/sound/edu-news-gk/final_output.mp4)에 물리적으로 저장됩니다.
   * YouTube 채널의 **[콘텐츠]** 페이지에 '비공개(Private)' 상태로 업로드된 비디오 ID와 공식 링크를 검수할 수 있습니다.

---

## 💡 로컬 영상 웹 임베딩(Embedding) 플레이어 가이드

Kling AI의 API 충전 잔액 부족 등으로 인해 폴백(Tier 4) 비디오가 생성되었거나, 최종 완성본 비디오를 웹 사이트에 삽입하고 싶을 때 아래의 HTML5 플레이어 코드를 복사하여 웹 페이지의 원하는 영역에 임베딩하면 로컬 동영상이 브라우저 상에서 즉시 로드됩니다.

```html
<!-- 기린 아바타 뉴스 숏폼 로컬 임베딩 태그 -->
<video width="360" height="640" controls style="border-radius: 12px; box-shadow: 0 8px 24px rgba(0,0,0,0.15); border: 2px solid #eaeaea; display: block; margin: 10px auto;">
  <source src="file:///C:/Users/sound/edu-news-gk/final_output.mp4" type="video/mp4">
  브라우저가 HTML5 비디오 태그를 지원하지 않습니다.
</video>
```
*(파이프라인 실행 시마다 터미널 콘솔창에 실제 절대 경로가 주입된 완성형 임베딩 HTML 스니펫 코드가 자동으로 함께 인쇄됩니다.)*
