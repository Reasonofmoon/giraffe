# 🦒 Kling AI 기반 비디오 모핑 트랜지션 (Start/End Image) 기술 설계서
> **Kling AI Image-to-Video Interpolation Transition Blueprint**

이 문서는 개별 아바타 뉴스 클립들을 연결할 때, 앞 클립의 끝 이미지(End Image)와 뒤 클립의 시작 이미지(Start Image)를 Kling AI의 이미지-to-비디오(`image2video`) 보간 모델에 입력하여 **부드럽고 자연스럽게 표정이 변화하는 1초 전환 구간(Morphing Transition)**을 자동 생성하고 병합하기 위한 프로토타입 설계 및 기술 청사진입니다.

---

## 📌 1. 트랜지션 보간(Interpolation) 연출 매커니즘

전통적인 영상 컷 편집(단순 결합)은 앵커 기린의 표정이 바뀔 때 뚝 끊기는 느낌(Jump Cut)을 주어 이질감을 유발합니다. Kling AI의 `image_tail` 매개변수를 활용하면 두 표정 사이의 눈 모양, 입 모양, 귀의 각도가 3D 클레이 질감을 유지하며 부드럽게 모핑(Morphing)되는 영화적 효과를 얻을 수 있습니다.

```
[클립 1: 기쁨 표정 립싱크] (10초)
       ⬇️ (마지막 1프레임 이미지 추출: End Image)
[전환 영상: Kling AI image2video (Start Image -> End Image)] (1~2초 모핑 비디오)
       ⬆️ (다음 클립 기린 이미지: Start Image)
[클립 2: 놀람 표정 립싱크] (10초)
```

---

## 🛠️ 2. 기술 구현 아키텍처 및 파이프라인 (Pipeline)

### Step 1: 개별 립싱크 클립에서 프레임 이미지 추출
Python의 `moviepy` 라이브러리를 가동하여, 완성된 앞 클립 비디오의 마지막 순간의 프레임을 단일 JPEG 이미지로 정확하게 스냅샷 추출합니다.
```python
from moviepy import VideoFileClip

def extract_end_frame(video_path, output_image_path):
    """
    비디오 클립의 마지막 프레임을 이미지 파일로 추출하여 저장합니다.
    """
    clip = VideoFileClip(video_path)
    # 마지막 프레임 직전(0.05초 전)의 프레임을 추출
    clip.save_frame(output_image_path, t=clip.duration - 0.05)
    clip.close()
    print(f"📸 [프레임 추출 완료] 경로: {output_image_path}")
```

### Step 2: Kling AI `image2video` 모핑 태스크 요청
* **API 엔드포인트**: `POST https://api-singapore.klingai.com/v1/videos/image2video`
* **모델명**: `kling-v1-5` (또는 `kling-v2-1`)
* **핵심 입력 규격**:
  * `image`: 시작 프레임 이미지 (Base64 인코딩 스트링) - *다음 클립의 기린 표정 이미지*
  * `image_tail`: 끝 프레임 이미지 (Base64 인코딩 스트링) - *이전 클립에서 추출한 마지막 프레임 이미지*
  * `prompt`: 자연스러운 표정 트랜지션을 위한 유도 프롬프트

#### 📡 API Request JSON Payload 템플릿:
```json
{
  "model": "kling-v1-5",
  "image": "iVBORw0KGgoAAAANSUhEUgAA...",      // 다음 클립 시작 이미지 (Base64)
  "image_tail": "iVBORw0KGgoAAAANSUhEUgAA...", // 이전 클립 마지막 프레임 (Base64)
  "prompt": "A smooth morphing transition from expression A to expression B, close-up news anchor style, clean white background, maintaining character consistency, 3D clay miniature style",
  "duration": "5",
  "mode": "std"
}
```

### Step 3: 비동기 폴링 및 전환 비디오 다운로드
* `POST` 요청 성공 후 발급받은 `task_id`를 활용해 `/v1/videos/image2video/{task_id}` 경로의 상태를 15초 단위로 폴링합니다.
* 완성된 5초짜리 영상의 앞부분 약 1~2초 구간을 잘라내어 전환용 클립(`transition_{idx}.mp4`)으로 변환합니다.

### Step 4: 무손실 병합 체인 완성
최종 병합 시 리스트에 아래 순서로 동영상 클립을 교차 배열하여 `concatenate_videoclips` 로 렌더링합니다:
```python
final_clips = [
    clip_1,
    transition_1_2,
    clip_2,
    transition_2_3,
    clip_3
]
```

---

## 💡 3. 기대 효과 및 검증 (Expected Benefits)

1. **캐릭터 표정 교체의 심리스(Seamless)화**: 
   감정 상태에 맞춰 기린 얼굴이 변할 때, 눈을 깜빡이거나 미소 지으며 다음 감정으로 부드럽게 흘러가는 연출이 가능해져 아바타 뉴스의 퀄리티가 비약적으로 증가합니다.
2. **모션 일관성(Motion Consistency) 확보**:
   Kling AI의 키프레임 보간 능력 덕분에 프레임과 프레임 사이의 픽셀 번짐이나 캐릭터가 뭉개지는 현상이 사라지고 일관성 있는 3D 점토 인형의 느낌이 그대로 보존됩니다.
