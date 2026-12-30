# AI video on a 6GB or 8GB graphics card

Last updated: 2026-12-30

Yes, a 6GB or 8GB card can make AI video. Pick a model sized for it, work at 480p, and expect two to seven minutes for a five-second clip.

## Models that fit

| Model | VRAM | RAM | Sound | Clip length | Download | License |
| --- | --- | --- | --- | --- | --- | --- |
| Wan 2.2 5B | 8GB | 16GB | No | 3–5s | 17GB | Apache 2.0 |
| LTX-2.3 (experimental) | 6GB | 32GB | Yes | 2–10s | 39GB | Free under $10M annual revenue |
| Wan 2.1 1.3B | 6GB | 16GB | No | 2–5s | 9.2GB | Apache 2.0 |
| MiniMax H3 | 6GB | 32GB | Yes, with dialogue | 5–15s | 39GB | Permit needed in the US, UK, EU and Korea |

## How long it takes

- **RTX 5060 8GB:** 1 min 54 s for LTX-2.3 and 3 min 30 s for Wan 2.2 5B.
- **RTX 4060 Laptop 8GB:** 6 min 42 s for the light version of LTX-2.3.
- **RTX 2060 6GB:** 6 min 6 s for the light version of LTX-2.3.

All of these are five-second clips at about 480p. More cards are in the [speed table](speed-by-graphics-card.md).

## Where to start

1. Check your VRAM. On Windows, open Task Manager with Ctrl + Shift + Esc, then Performance → GPU, and read "Dedicated GPU memory".
2. Update the NVIDIA driver to 580 or newer.
3. Install [Gearwa Local AI](https://ai.gearwa.com/en/). It marks the models your card can run.
4. With 8GB and 16GB of RAM, choose Wan 2.2 5B. With 32GB of RAM, try LTX-2.3 for sound.
5. Make a short 480p clip first. Upscale only the takes you want to keep.

## Questions

### Can 4GB work?

For images, yes. A GTX 1650 4GB made a 1344×768 image with Z-Image-Turbo in just under two minutes. We don't recommend 4GB for video. See [AI images on a 4GB card](images-on-a-4gb-card.md).

### Will running out of VRAM damage the card?

No. The job stops or slows down. Lower the resolution or shorten the clip and try again.

### Can I use FramePack or FreeVideo on an RTX 2060?

Their README files ask for an RTX 30 card or newer; FramePack says the GTX 10 and RTX 20 series are not tested. Our RTX 2060 times above come from Gearwa Local AI.

### Do AMD cards work?

Yes, Radeon RX 5000 series and newer, and Intel Arc. NVIDIA cards are faster and support more models.
