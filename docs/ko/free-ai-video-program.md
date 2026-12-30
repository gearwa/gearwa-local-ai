# 내 컴퓨터에서 무료로 쓰는 AI 영상 프로그램 비교 (2026)

마지막 고침: 2026-12-30

그래픽 메모리가 6GB 이상인 NVIDIA 그래픽카드가 있으면 집에서 AI 영상을 무료로 만들 수 있습니다. 모델이 내 그래픽카드에서 돌아가므로 구독료가 없고, 몇 번을 다시 뽑아도 돈이 들지 않습니다. 대신 모델을 내려받을 공간과 만드는 시간이 필요합니다.

아래 여섯 가지 가운데 Gearwa Local AI(기어와 로컬 AI)는 저희가 만든 앱입니다.

## 프로그램 비교

| 프로그램 | 맞는 사람 | Windows 그래픽카드 | 맥 | 한국어 |
| --- | --- | --- | --- | --- |
| [Gearwa Local AI](https://ai.gearwa.com/) | 6GB부터 32GB 카드까지, 영상·그림·음악을 한 앱에서 만들 사람, 클로드 코드로 만들 사람 | NVIDIA 6GB 이상, AMD RX 5000 이후, 인텔 Arc | 애플 칩, 메모리 16GB 이상 | 화면·프롬프트 모두 |
| [FreeVideo](https://github.com/FlashML-org/FreeVideo) | MiniMax H3로 소리 있는 영상을 만들고 편집할 사람 | NVIDIA RTX 30 이후, 8GB 이상 | 애플 칩 | 확인 못 함 |
| [FramePack](https://github.com/lllyasviel/FramePack) | 사진 한 장으로 긴 영상을 만들 사람 | NVIDIA RTX 30 이후, 6GB 이상 | 안 됨 | 없음 |
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | 노드를 이어 작업 과정을 직접 짤 사람 | NVIDIA, AMD, 인텔 Arc. 메모리는 모델마다 다름 | 애플 칩 | 화면 |
| [LTX Desktop](https://github.com/Lightricks/LTX-Desktop) | 24GB 카드로 만들고 타임라인에서 편집할 사람 | NVIDIA 24GB 이상 권장 | 메모리 최소 32GB, macOS 26 | 확인 못 함 |
| [Wan2GP](https://github.com/deepbeepmeep/Wan2GP) | 파이썬 도구에 익숙한 사람 | 모델마다 다름 | 공식 안내 참고 | 확인 못 함 |

다른 프로그램의 사양은 2026년 12월 30일에 각 공식 안내에서 읽었습니다.

## 한국에서 쓸 수 있는 모델인지 확인하세요

FreeVideo가 쓰는 MiniMax H3는 한국에서 쓰려면 MiniMax의 허가가 필요합니다. FramePack은 HunyuanVideo를 바탕으로 한 모델을 쓰는데, 그 라이선스는 한국에 적용되지 않습니다. Gearwa Local AI와 ComfyUI에서는 나라 제한이 없는 Wan 2.2와 Wan 2.1을 고를 수 있습니다. 근거는 [모델별 라이선스 비교](ai-video-model-license.md)에 있습니다.

## 고르는 법

- **RTX 2060을 비롯한 6GB·8GB 카드:** Gearwa Local AI로 시작하세요. 내 PC에서 되는 모델과 예상 시간을 만들기 전에 보여 줍니다.
- **MiniMax의 허가를 받았고 RTX 30 이후 카드:** H3에 맞춰 만든 FreeVideo도 좋습니다.
- **RTX 3090·4090·5090:** 소리가 있는 720p 영상을 만드는 LTX-2.5가 잘 맞습니다. Gearwa Local AI, LTX Desktop, ComfyUI에서 모두 쓸 수 있고, 저희 RTX 5090에서는 5초 영상이 37초 걸렸습니다. [LTX-2.5 안내](ltx-2-5-local.md)를 보세요.
- **24GB 카드로 편집까지:** LTX Desktop이 맞습니다.
- **작업 과정을 직접 설계:** ComfyUI가 가장 자유롭습니다.
- **그래픽카드가 없음:** 영상은 유료 온라인 서비스가 낫습니다. 그림과 음악은 Gearwa Local AI로도 만들 수 있습니다.

## 자주 묻는 질문

### 정말 무료인가요?

앱은 무료이고 구독도 없습니다. 내 PC에 받은 모델로 만들면 편당 비용이 없습니다.

### 만든 영상을 상업적으로 써도 되나요?

모델마다 다릅니다. Wan 2.2와 Wan 2.1은 Apache 2.0이라 상업적으로 쓸 수 있습니다. LTX-2.5와 LTX-2.3은 연 매출 1,000만 달러 미만이면 무료입니다. MiniMax H3를 한국에서 쓰려면 MiniMax의 허가를 받아야 합니다.

### 5초 영상에 얼마나 걸리나요?

Wan 2.2 5B로 832×480 영상을 만들 때 RTX 5090은 38초, RTX 3090은 68초, RTX 5060은 3분 30초가 걸렸습니다. [그래픽카드별 속도표](ai-video-gpu-speed.md)에 다른 카드도 있습니다.
