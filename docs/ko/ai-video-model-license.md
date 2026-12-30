# 한국에서 써도 되는 무료 AI 영상 모델: 라이선스 비교

마지막 고침: 2026-12-30

공짜로 내려받을 수 있어도 한국에서는 쓸 수 없는 AI 영상 모델이 있습니다. HunyuanVideo는 라이선스에서 한국·영국·EU를 뺐고, MiniMax H3는 여기에 미국까지 뺐습니다. Wan 2.2와 Wan 2.1은 Apache 2.0이라 나라 제한이 없습니다.

## 모델별로 한국에서 쓸 수 있는지

| 모델 | 라이선스 | 한국에서 | 상업용 |
| --- | --- | --- | --- |
| Wan 2.2, Wan 2.1 | [Apache 2.0](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) | 됨 | 됨 |
| LTX-2.3 | [LTX-2 커뮤니티](https://github.com/Lightricks/LTX-2/blob/main/LICENSE-2) | 됨 | 연 매출 1,000만 달러 미만이면 무료 |
| LTX-2.5 | [LTX-2.x 커뮤니티](https://github.com/Lightricks/LTX-2/blob/main/LICENSE-2_x) | 됨 | 연 매출 1,000만 달러 미만이면 무료 |
| HunyuanVideo, HunyuanVideo-1.5 | [Tencent Hunyuan 커뮤니티](https://huggingface.co/tencent/HunyuanVideo/blob/main/LICENSE) | 적용 안 됨 | 한국은 해당 없음 |
| MiniMax H3 | [MiniMax H3 커뮤니티](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) | 허가 필요 | 허가 내용에 따름 |

2026년 12월 30일에 라이선스 원문을 읽고 정리했습니다. 실제 판단은 원문을 따릅니다.

## 원문에는 이렇게 적혀 있습니다

- **HunyuanVideo:** 유럽 연합, 영국, 대한민국에는 이 라이선스가 적용되지 않는다고 첫머리에 적혀 있습니다. 정해진 지역 밖에서는 결과물도 쓰지 못하게 합니다.
- **MiniMax H3:** 유럽 연합, 영국, 대한민국, 미국을 제외 지역으로 정했습니다. [신청서](https://platform.minimax.io/h3-license)를 내면 심사해 허가합니다. MiniMax가 운영하는 유료 API는 한국에서도 쓸 수 있습니다.
- **LTX-2.3, LTX-2.5:** 전 세계에서 쓸 수 있습니다. 연 매출이 1,000만 달러 이상인 회사는 유료 라이선스가 필요합니다. LTX-2.5는 Lightricks와 직접 경쟁하는 제품에 넣을 때도 별도 계약을 요구합니다.

라이선스 전체가 적용되지 않으므로 취미로 쓸 때도 마찬가지입니다.

## 무료 프로그램이 쓰는 모델

| 프로그램 | 영상 모델 |
| --- | --- |
| [Gearwa Local AI](https://ai.gearwa.com/) | Wan 2.2, Wan 2.1, LTX-2.5, LTX-2.3, MiniMax H3 등에서 고름 |
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | 거의 모든 모델에서 고름 |
| [FreeVideo](https://github.com/FlashML-org/FreeVideo) | MiniMax H3 |
| [FramePack](https://github.com/lllyasviel/FramePack) | HunyuanVideo를 바탕으로 한 모델 |

Gearwa Local AI(기어와 로컬 AI)는 저희가 만든 무료 앱입니다. 한국에서 MiniMax H3로 만들 때는 허가를 받았는지 먼저 묻습니다.

## 카드별로 고르면

- **8GB:** Wan 2.2 5B. RTX 5060에서 480p 5초 영상이 3분 30초 걸렸습니다.
- **6GB:** Wan 2.1 1.3B. 메모리가 32GB이고 소리가 필요하면 LTX-2.3도 됩니다.
- **12GB 이상:** Wan 2.2 14B
- **24GB 이상:** 소리가 있는 720p 영상은 [LTX-2.5](ltx-2-5-local.md)

다른 카드의 시간은 [속도표](ai-video-gpu-speed.md)에 있습니다.

## 자주 묻는 질문

### 프로그램이 오픈소스면 모델도 마음대로 써도 되나요?

프로그램 코드와 모델은 라이선스가 다릅니다. FreeVideo의 코드는 Apache 2.0이지만, 그 안에서 받는 MiniMax H3 모델은 MiniMax 라이선스를 따릅니다.

### Wan으로 만든 영상을 유튜브나 광고에 써도 되나요?

네. Wan 2.2와 Wan 2.1은 Apache 2.0이라 상업용으로 쓸 수 있습니다.
