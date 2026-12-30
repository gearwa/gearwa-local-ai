# Gearwa Local AI

A free desktop app for Windows and Mac that makes AI video, images, music and voice on your own graphics card. No subscription and no charge per video. It also works from Claude Code, Codex and other MCP clients.

**[Download for Windows or Mac](https://ai.gearwa.com/en/)** · [한국어](README.ko.md)

![A red panda eating an apple, a frame from a video made with Gearwa Local AI](docs/red-panda-apple.jpg)

This repository holds the setup guides and measurements. The app itself is free and closed source.

## Will it run on my PC?

| | Needs |
| --- | --- |
| Windows | NVIDIA with driver 580+ (6GB+ VRAM for video, 4GB for images and music), AMD RX 5000 series or newer, or Intel Arc |
| Mac | Apple silicon, 16GB+ memory, macOS 14+ |
| RAM | 16GB; 32GB for LTX-2.5, LTX-2.3, Wan 14B and MiniMax H3 |
| Disk | About 25GB for a first video model on Windows |

Without a graphics card you can still make images and music, but not video.

## How long does a video take?

Five-second clips, measured on our own PCs:

| Model | Graphics card | Size | Time |
| --- | --- | --- | --- |
| LTX-2.5, with sound | RTX 5090 | 1280×704 | 37 s |
| LTX-2.5, with sound | RTX 3090 | 1280×704 | 45 s |
| Wan 2.2 5B | RTX 5090 | 832×480 | 38 s |
| Wan 2.2 5B | RTX 3090 | 832×480 | 68 s |
| Wan 2.2 5B | RTX 5060 8GB | 832×480 | 3 min 30 s |
| LTX-2.3, with sound | RTX 5060 8GB | 832×448 | 1 min 54 s |

[All cards and models](docs/speed-by-graphics-card.md)

## Images and music on older PCs

| What | PC | Time |
| --- | --- | --- |
| 1344×768 image, Z-Image-Turbo | GTX 1650 4GB | 1 min 40 s |
| 768×768 image, FLUX.2 klein 4B | No graphics card, Core i5-13500 | 6 min 36 s |
| 30-second track, ACE-Step 1.5 Turbo (fast) | GTX 1650 4GB | 21 s |
| 30-second track, ACE-Step 1.5 Turbo (fast) | Built-in Intel UHD 630 | 2 min 11 s |

More in [images on a 4GB card](docs/images-on-a-4gb-card.md) and [local AI songs](docs/local-ai-songs.md).

## Use it from an AI agent

The app includes an MCP server named `gearwa-localai`.

1. Install the app and open it once.
2. Go to **Settings → Connect an AI agent** and press **Connect** next to your agent.
3. Restart the agent and ask: "Make a five-second video of a red panda eating an apple."

It sets up Claude Code, the Claude desktop app, Codex, VS Code (Copilot), Cline, Zed, Goose, LM Studio and others. [Full list and tools](docs/connect-an-ai-agent.md)

## Guides

- [Install with an AI agent](docs/install-with-an-ai-agent.md): steps an assistant can follow with the user's approval
- [Connect Claude Code, Codex and other agents](docs/connect-an-ai-agent.md)
- [Speed by graphics card](docs/speed-by-graphics-card.md)
- [LTX-2.5 on a 24GB or 32GB card](docs/ltx-2-5-local.md): times, requirements and license
- [AI video on 6GB and 8GB cards](docs/6gb-and-8gb-cards.md)
- [Free local AI video apps compared](docs/compare-free-apps.md)
- [AI video model licenses by country](docs/video-model-licenses-by-country.md): US, UK, EU and South Korea
- [AI images on a 4GB card or no card](docs/images-on-a-4gb-card.md)
- [Local AI song generator](docs/local-ai-songs.md)
- [Installer, file check and privacy](docs/installer-and-privacy.md)

## Models and licenses

| Model | Makes | License | Commercial use |
| --- | --- | --- | --- |
| Wan 2.2, Wan 2.1 | Video | Apache 2.0 | Yes |
| LTX-2.5 | Video with sound | LTX-2.x Community | Free under $10 million annual revenue |
| LTX-2.3 | Video with sound | LTX-2 Community | Free under $10 million annual revenue |
| MiniMax H3 | Video with sound and dialogue | MiniMax H3 Community | See the note below |
| Z-Image-Turbo, FLUX.2 klein 4B, Qwen-Image | Images | Apache 2.0 | Yes |
| ACE-Step 1.5 | Songs and music | MIT | Yes |

The MiniMax H3 license does not cover the US, UK, EU or Korea. Anyone there needs permission from MiniMax before using it, for personal or commercial work.

## Good to know

- The Mac app is notarized by Apple. The Windows installer is not code-signed yet, so Windows may show a SmartScreen window. [How to check the file](docs/install-with-an-ai-agent.md#3-install)
- This is a different product from [LocalAI](https://localai.io), the open-source API server.
- Closed models such as Veo and Kling do not run locally.

Questions: support@gearwa.com · [Terms](https://ai.gearwa.com/legal/en/local-terms.html) · [Privacy](https://ai.gearwa.com/legal/en/local-privacy.html)
