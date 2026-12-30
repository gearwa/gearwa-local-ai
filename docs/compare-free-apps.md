# Free AI video generators that run on your own PC (2026)

Last updated: 2026-12-30

If you have an NVIDIA card with 6GB of VRAM or more, you can make AI video at home for free. The model runs on your graphics card, so there is no monthly plan and no limit on retries. You pay in download size, waiting time and electricity.

We make the first app in the table, Gearwa Local AI, so weigh our view of it accordingly.

## Which app fits your PC

| App | Good fit | Graphics card on Windows | Mac | Price |
| --- | --- | --- | --- | --- |
| [Gearwa Local AI](https://ai.gearwa.com/en/) | Cards from 6GB to 32GB, one installer, video, image and music models in one app, use from Claude Code or Codex | NVIDIA 6GB+; AMD RX 5000+ and Intel Arc also work | Apple silicon, 16GB+ | Free, closed source |
| [FreeVideo](https://github.com/FlashML-org/FreeVideo) | MiniMax H3 video with sound and a canvas editor, signed Windows installer | NVIDIA RTX 30 or newer, 8GB+ | Apple silicon | Free, open source |
| [FramePack](https://github.com/lllyasviel/FramePack) | Long clips from one photo | NVIDIA RTX 30 or newer, 6GB+ | No | Free, open source |
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | Full control through node graphs, newest models first | NVIDIA, AMD, Intel Arc; VRAM depends on the model | Apple silicon | Free, open source |
| [LTX Desktop](https://github.com/Lightricks/LTX-Desktop) | A timeline editor built around LTX models | NVIDIA 24GB+ recommended | 32GB minimum, 48GB+ for every job, macOS 26 | Free, open source |
| [Wan2GP](https://github.com/deepbeepmeep/Wan2GP) | People comfortable with Python tools, low-VRAM tuning | Depends on the model | See its README | Free, open source |
| [Open Higgsfield](https://github.com/synvia-corp/Open-Higgsfield) | Mixing paid API models with a few local ones | Depends on the model | Apple silicon | Free app, API models billed separately |

Requirements for the other apps come from their own README files, read on December 30, 2026.

## Check the model license for your country

FreeVideo makes video with MiniMax H3, which needs a permit in the US, UK, EU and South Korea. FramePack uses a model built on HunyuanVideo, whose license does not cover the UK, EU or South Korea. Gearwa Local AI and ComfyUI also offer Wan 2.2 and Wan 2.1, which have no country limit. See [AI video model licenses by country](video-model-licenses-by-country.md).

## What to pick

- **RTX 2060 or another 6GB or 8GB card:** start with Gearwa Local AI. It lists the models your card can run and shows an estimated time before you start. See [AI video on 6GB and 8GB cards](6gb-and-8gb-cards.md).
- **MiniMax H3 in a country its license covers, RTX 30 or newer:** FreeVideo is built around that model.
- **One photo into a clip of up to a minute, outside the UK, EU and South Korea:** FramePack.
- **RTX 3090, 4090 or 5090:** LTX-2.5 makes 720p video with sound, and all three of Gearwa Local AI, LTX Desktop and ComfyUI run it. A five-second clip took 37 s on our RTX 5090. See [LTX-2.5 on your own PC](ltx-2-5-local.md).
- **24GB card and you want to edit on a timeline:** LTX Desktop.
- **You want to build your own pipeline:** ComfyUI.
- **No graphics card:** a paid online service will serve you better for video. Gearwa Local AI can still make images and music on the processor.

## What Gearwa Local AI does

Gearwa Local AI is a free desktop app for Windows and Mac. You type a prompt or add a photo, choose a model and press Generate. It covers video, images, music, voice, subtitles and upscaling. Your prompts, files and results stay on your PC when you use a model on it.

Video models include LTX-2.5, LTX-2.3, Wan 2.2, Wan 2.1 and MiniMax H3. Image models include Z-Image-Turbo, FLUX.2 klein and Qwen-Image.

## Questions

### Is it really free?

Yes. The app costs nothing and has no subscription. Models you run on your own card have no per-video charge.

### Can I sell what I make?

That depends on the model's license. Wan 2.2, Wan 2.1, Z-Image-Turbo, FLUX.2 klein 4B and Qwen-Image use Apache 2.0, which allows commercial use. LTX-2.5 and LTX-2.3 are free for commercial use below $10 million in annual revenue. MiniMax H3 needs a permit from MiniMax in the US, UK, EU and Korea.

### How long does a five-second clip take?

With Wan 2.2 5B at 832×480, we measured 38 seconds on an RTX 5090, 68 seconds on an RTX 3090 and 3.5 minutes on an RTX 5060. The full table is in [AI video speed by graphics card](speed-by-graphics-card.md).

### Does it need an internet connection?

You need one to install the app and download models. After that, generation on your PC runs locally.
