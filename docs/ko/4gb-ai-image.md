# 그래픽 메모리 4GB로 무료 AI 그림 만들기: GTX 1650 실측

마지막 고침: 2026-12-30

그래픽 메모리 4GB로도 요즘 AI 그림 모델을 돌릴 수 있습니다. GTX 1650 4GB, 메모리 16GB PC에서 Z-Image-Turbo로 1344×768 그림을 만들었더니 첫 장은 1분 51초, 다음 장은 1분 40초 걸렸습니다. 그래픽 메모리는 가장 많을 때 3.4GB를 썼습니다.

저희가 만든 무료 앱 Gearwa Local AI(기어와 로컬 AI)로 저희 PC에서 잰 값입니다.

## 그래픽카드별 Z-Image-Turbo 시간

| 모델 | 그래픽카드 | 크기 | 걸린 시간 | 잰 횟수 |
| --- | --- | --- | --- | --- |
| Z-Image-Turbo | RTX 3090 (24GB) | 1344×768 | 8초 | 3 |
| Z-Image-Turbo | RTX 5060 (8GB) | 1344×768 | 9초 | 2 |
| Z-Image-Turbo | RTX 3060 (12GB) | 1344×768 | 12초 | 2 |
| Z-Image-Turbo | RTX 4060 노트북 (8GB) | 1344×768 | 16초 | 2 |
| Z-Image-Turbo | RTX 2060 (6GB) | 1344×768 | 27초 | 1 |
| Z-Image-Turbo | GTX 1650 (4GB) | 1344×768 | 1분 46초 | 2 |

첫 장은 모델을 불러오느라 더 걸립니다.

## 그래픽카드가 없는 PC

FLUX.2 klein 4B는 처리기(CPU)로 돌리는 판이 있습니다. 코어 i5-13500 PC에서 768×768 그림 한 장이 6분 36초 걸렸습니다. 메모리 8GB부터 쓸 수 있고 5GB를 내려받습니다.

## 4GB에서 쓸 수 있는 무료 프로그램

| 프로그램 | 필요한 사양 | 가격 |
| --- | --- | --- |
| [Gearwa Local AI](https://ai.gearwa.com/) | Z-Image-Turbo·FLUX.2 klein 4B는 NVIDIA 4GB, 메모리 16GB. 그래픽카드가 없으면 처리기로 | 무료, 소스 비공개 |
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | 공식 안내 기준 그래픽 메모리 4GB, 메모리 8GB부터. 노드를 이어서 씀 | 무료, 오픈소스 |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) | SD 1.5는 4GB, Z-Image와 SDXL은 8GB | 무료, 오픈소스 |
| [Fooocus](https://github.com/lllyasviel/Fooocus) | RTX 20·30·40은 4GB, GTX 10 시리즈는 8GB. SDXL만 되고 지금은 오류 수정만 함 | 무료, 오픈소스 |

다른 프로그램의 사양은 2026년 12월 30일에 각 공식 안내에서 읽었습니다.

## 작은 카드에 맞는 그림 모델

| 모델 | 잘하는 일 | 그래픽 메모리 | 받는 양 | 라이선스 |
| --- | --- | --- | --- | --- |
| Z-Image-Turbo | 사진 같은 그림을 빠르게 | 4GB, 권장 6GB | 14GB | Apache 2.0 |
| Z-Image-Turbo 가벼운 판 | 같은 모델을 적게 받아서 | 4GB, 권장 6GB | 10GB | Apache 2.0 |
| FLUX.2 klein 4B | 새 그림, 넣은 사진을 글로 고치기 | 4GB | 16GB | Apache 2.0 |

Apache 2.0 모델로 만든 그림은 상업용으로 써도 됩니다.

## 첫 그림 만들기

1. [Gearwa Local AI](https://ai.gearwa.com/)를 설치합니다.
2. 그림을 고르고 Z-Image-Turbo를 선택합니다.
3. 만들 그림을 한국어로 적고 만들기를 누릅니다. 걸릴 시간이 먼저 나옵니다.

시작하기 전에 게임과 브라우저를 닫아 두세요. GTX 1650으로 만드는 동안 16GB PC의 남은 메모리가 2GB까지 내려갔습니다.

## 자주 묻는 질문

### 하루에 몇 장까지 만들 수 있나요?

제한이 없습니다. 내 PC에 받은 모델로 만들면 몇 장이든 무료입니다.

### GTX 1650으로 영상도 되나요?

쓰기 어렵습니다. 3초 영상이 90분 안에 끝나지 않았습니다. 영상은 6GB 카드부터 시작하세요. [RTX 2060 6GB로 만든 기록](rtx-2060-ai-video.md)이 있습니다.

### AMD나 인텔 그래픽카드도 되나요?

라데온 RX 5000 시리즈 이후와 인텔 Arc를 지원합니다. 이 글의 시간은 NVIDIA 카드와 처리기 한 종류에서 쟀습니다.

### 맥에서도 되나요?

애플 칩에 메모리가 16GB 이상이면 됩니다.
