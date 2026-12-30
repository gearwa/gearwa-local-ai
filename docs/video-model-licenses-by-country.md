# Which open AI video models can you use in the US, UK, EU and South Korea?

Last updated: 2026-12-30

Free to download does not always mean licensed where you live. HunyuanVideo's license leaves out the EU, the UK and South Korea. MiniMax H3 leaves out those three and the United States. Wan 2.2 and Wan 2.1 use Apache 2.0, which has no country limit.

## Models and countries

| Model | License | US | UK, EU, South Korea | Commercial use |
| --- | --- | --- | --- | --- |
| Wan 2.2, Wan 2.1 | [Apache 2.0](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B) | Yes | Yes | Yes |
| LTX-2.3 | [LTX-2 Community](https://github.com/Lightricks/LTX-2/blob/main/LICENSE-2) | Yes | Yes | Free under $10 million annual revenue |
| LTX-2.5 | [LTX-2.x Community](https://github.com/Lightricks/LTX-2/blob/main/LICENSE-2_x) | Yes | Yes | Free under $10 million annual revenue |
| HunyuanVideo, HunyuanVideo-1.5 | [Tencent Hunyuan Community](https://huggingface.co/tencent/HunyuanVideo/blob/main/LICENSE) | Yes | Not covered | In covered countries, with conditions |
| MiniMax H3 | [MiniMax H3 Community](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) | Permit needed | Permit needed | In covered countries, free up to $20 million annual revenue |

We read the licenses on December 30, 2026. This page summarizes them; the license text decides.

## What the licenses say

- **HunyuanVideo:** "This license agreement does not apply in the European Union, United Kingdom and South Korea." It also says outputs must not be used outside the covered territory.
- **MiniMax H3:** "Excluded Territories" are the European Union, the United Kingdom, the Republic of Korea and the United States. MiniMax offers [an application form](https://platform.minimax.io/h3-license) for a permit, and its paid API is available everywhere.
- **LTX-2.3 and LTX-2.5:** worldwide licenses. Companies with $10 million or more in annual revenue need a paid one. The LTX-2.5 license also asks for a separate agreement when the model is used in a product that directly competes with Lightricks.

These limits cover personal use too, because they apply to the license as a whole.

## Which free apps run which models

| App | Video models |
| --- | --- |
| [Gearwa Local AI](https://ai.gearwa.com/en/) | Wan 2.2, Wan 2.1, LTX-2.5, LTX-2.3, MiniMax H3 and others. You choose |
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | Nearly all of them. You choose |
| [FreeVideo](https://github.com/FlashML-org/FreeVideo) | MiniMax H3 |
| [FramePack](https://github.com/lllyasviel/FramePack) | A model built on HunyuanVideo |

We make Gearwa Local AI, a free app for Windows and Mac. It asks for the MiniMax permit before H3 starts in a country that needs one.

## What to choose

- **US, UK, EU or South Korea, 8GB card:** Wan 2.2 5B. A five-second 480p clip took 3 min 30 s on an RTX 5060.
- **6GB card:** Wan 2.1 1.3B, or LTX-2.3 if you have 32GB of RAM and want sound.
- **12GB card or more:** Wan 2.2 14B.
- **24GB card or more:** [LTX-2.5](ltx-2-5-local.md), for 720p with sound.

Times for more cards are in the [speed table](speed-by-graphics-card.md).

## Questions

### Does an app's open-source license cover the model?

No. The code and the model weights have separate licenses. FreeVideo's code is Apache 2.0, while the MiniMax H3 weights it downloads follow the MiniMax license.

### Can I use the MiniMax H3 API in Korea or the US?

Yes. MiniMax says the hosted API is available globally. The territory limit is on the downloadable weights.
