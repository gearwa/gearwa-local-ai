# Free AI image generator for a 4GB graphics card: GTX 1650 test

Last updated: 2026-12-30

Yes, a 4GB card can make current-generation AI images. On a GTX 1650 4GB with 16GB of RAM, Z-Image-Turbo made a 1344×768 image in 1 min 51 s the first time and 1 min 40 s after that. It used 3.4GB of VRAM at its peak.

We ran it on our own PC with Gearwa Local AI, a free app we make for Windows and Mac.

## Z-Image-Turbo by graphics card

| Model | Graphics card | Size | Time | Runs |
| --- | --- | --- | --- | --- |
| Z-Image-Turbo | RTX 3090 (24GB) | 1344×768 | 8 s | 3 |
| Z-Image-Turbo | RTX 5060 (8GB) | 1344×768 | 9 s | 2 |
| Z-Image-Turbo | RTX 3060 (12GB) | 1344×768 | 12 s | 2 |
| Z-Image-Turbo | RTX 4060 Laptop (8GB) | 1344×768 | 16 s | 2 |
| Z-Image-Turbo | RTX 2060 (6GB) | 1344×768 | 27 s | 1 |
| Z-Image-Turbo | GTX 1650 (4GB) | 1344×768 | 1 min 46 s | 2 |

The first image takes longer because the model has to load.

## With no graphics card

FLUX.2 klein 4B has a version that runs on the processor. A 768×768 image took 6 min 36 s on a Core i5-13500 PC. It needs 8GB of RAM and a 5GB download.

## Which free app accepts 4GB

| App | What it asks for | Price |
| --- | --- | --- |
| [Gearwa Local AI](https://ai.gearwa.com/en/) | NVIDIA 4GB for Z-Image-Turbo and FLUX.2 klein 4B, 16GB RAM. Images also run on a processor | Free, closed source |
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | From 4GB of VRAM and 8GB of RAM, according to its README. You work with node graphs | Free, open source |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) | 4GB for SD 1.5, 8GB for Z-Image and SDXL | Free, open source |
| [Fooocus](https://github.com/lllyasviel/Fooocus) | 4GB on RTX 20, 30 and 40 cards, 8GB on GTX 10 cards. Bug fixes only, SDXL models only | Free, open source |

Requirements for the other apps come from their README files, read on December 30, 2026.

## Models worth trying on a small card

| Model | Good at | VRAM | Download | License |
| --- | --- | --- | --- | --- |
| Z-Image-Turbo | Photo-like pictures, fast | 4GB, 6GB recommended | 14GB | Apache 2.0 |
| Z-Image-Turbo lite | The same model with less to download | 4GB, 6GB recommended | 10GB | Apache 2.0 |
| FLUX.2 klein 4B | New images, and changing a photo with a sentence | 4GB | 16GB | Apache 2.0 |

Apache 2.0 allows commercial use.

## Make the first image

1. Install [Gearwa Local AI](https://ai.gearwa.com/en/).
2. Choose Image, then Z-Image-Turbo.
3. Describe the picture and press Generate. The app shows an estimated time first.

Close games and browsers before you start. On our 16GB PC, free memory fell to 2GB while the GTX 1650 was working.

## Questions

### Is there a daily limit?

No. Images made with a model on your own PC are free, and nothing is counted.

### Can a GTX 1650 make AI video?

It is not practical. A three-second test clip did not finish in 90 minutes. For video, start with a 6GB card. See [AI video on 6GB and 8GB cards](6gb-and-8gb-cards.md).

### Does it work on AMD or Intel graphics?

The app supports Radeon RX 5000 series and newer, and Intel Arc. The times on this page are from NVIDIA cards and one processor.

### Does it work on a Mac?

Yes, on Apple silicon with 16GB of memory or more.
