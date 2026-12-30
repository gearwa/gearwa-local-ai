# Run LTX-2.5 on your own PC: VRAM, download size, license and measured times

Last updated: 2026-12-30

An RTX 5090 makes a five-second 720p clip with sound in 37 s using LTX-2.5. An RTX 3090 takes 45 s. If you have a 24GB or 32GB card, this is the fastest model with sound we have measured at 720p.

## Measured times

| Clip | RTX 3090 (24GB) | RTX 5090 (32GB) |
| --- | --- | --- |
| 832×448, 5 seconds | 25 s | 28 s |
| 832×448, 10 seconds | 44 s | 35 s |
| 1280×704, 5 seconds | 45 s | 37 s |
| 1280×704, 10 seconds | 1 min 31 s | 59 s |

These are median times from 69 runs with Gearwa Local AI between December 14 and 24, 2026: 27 on an RTX 3090 and 42 on an RTX 5090. All 69 finished. The model download is not included.

## What your PC needs

| Item | LTX-2.5 |
| --- | --- |
| Graphics card | NVIDIA, 24GB of VRAM recommended. The app allows 16GB, which we have not timed |
| RAM | 32GB minimum, 64GB recommended |
| Download | About 40GB |
| Clip length | 2 to 10 seconds |
| Input | Text, or a photo as the first frame |
| Sound | Yes, made together with the video |

With less memory, see [AI video on 6GB and 8GB cards](6gb-and-8gb-cards.md).

## License

LTX-2.5 uses the [LTX-2.x Community License](https://github.com/Lightricks/LTX-2/blob/main/LICENSE-2_x). It is worldwide, apart from sanctioned countries, and free for commercial use below $10 million in annual revenue. Using the model inside a product that directly competes with Lightricks needs a separate license. For work with no such terms, Wan 2.2 is Apache 2.0.

## Three ways to run it

- **[Gearwa Local AI](https://ai.gearwa.com/en/)**, which we make: a free app for Windows and Mac. Choose LTX-2.5, type a prompt and press Generate. The app downloads the model and shows an estimated time for your PC. Claude Code and Codex can run it too. The app is closed source.
- **[LTX Desktop](https://github.com/Lightricks/LTX-Desktop)**, from the makers of the model: open source, with a timeline editor. It asks you to sign in to Hugging Face for the model files.
- **[ComfyUI](https://github.com/comfyanonymous/ComfyUI)**: open source node graphs, with LTX-2.5 templates since version 0.32.0.

Pick LTX Desktop to edit on a timeline, and ComfyUI to change the pipeline itself. Gearwa Local AI suits you if you want to switch between LTX-2.5, Wan 2.2, image and music models in one app.

## Questions

### Is LTX-2.5 faster than Wan 2.2?

Yes, on our cards. At 480p on an RTX 5090, a five-second clip took 28 s with LTX-2.5 and 38 s with Wan 2.2 5B, which has no sound. Wan 2.2 14B took 4 min 18 s.

### Can a 16GB card run LTX-2.5?

The app lets you try it on 16GB with 32GB of RAM, but we have no measured time to give you. Part of the model has to move to system memory, so expect it to be slower than the 24GB figures.

### How do I start?

Install [Gearwa Local AI](https://ai.gearwa.com/en/), choose LTX-2.5 and make one 480p clip first. Times for other models are in the [speed table](speed-by-graphics-card.md).
