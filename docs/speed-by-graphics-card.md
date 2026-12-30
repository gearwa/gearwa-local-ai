# AI video speed by graphics card, measured on real PCs

Last updated: 2026-12-30

An RTX 5060 with 8GB makes a five-second 480p clip in 3.5 minutes with Wan 2.2 5B, and in just under two minutes with LTX-2.3. An RTX 5090 needs 38 seconds for the same Wan clip, and 37 s for a 720p clip with sound using LTX-2.5.

We timed these on our own test PCs with Gearwa Local AI. Each figure is the median of the runs we made, and the last column says how many. Most rows are one to five runs, so treat them as a guide to what to expect.

## Five-second video

| Model | Graphics card | Size | Sound | Time | Runs |
| --- | --- | --- | --- | --- | --- |
| Wan 2.2 5B | RTX 5090 (32GB) | 832×480 | No | 38 s | 1 |
| Wan 2.2 5B | RTX 3090 (24GB) | 832×480 | No | 68 s | 1 |
| Wan 2.2 5B | RTX 5060 (8GB) | 832×480 | No | 3 min 30 s | 5 |
| LTX-2.3 | RTX 3090 (24GB) | 832×448 | Yes | 46 s | 2 |
| LTX-2.3 | RTX 5060 (8GB) | 832×448 | Yes | 1 min 54 s | 1 |
| LTX-2.3 light version | RTX 4060 Laptop (8GB) | 832×480 | Yes | 6 min 42 s | 2 |
| LTX-2.3 light version | RTX 2060 (6GB) | 832×480 | Yes | 6 min 6 s | 2 |
| Wan 2.2 14B, fast mode | RTX 3060 (12GB) | 832×480 | No | 3 min 18 s | 4 |
| Wan 2.2 14B | RTX 5090 (32GB) | 832×480 | No | 4 min 18 s | 1 |
| Wan 2.2 14B | RTX 3090 (24GB) | 832×480 | No | 9 min 33 s | 1 |
| Wan 2.1 1.3B | RTX 5090 (32GB) | 832×480 | No | 86 s | 1 |
| Wan 2.1 1.3B | RTX 3090 (24GB) | 832×480 | No | 2 min 36 s | 1 |
| Wan 2.1 1.3B | RTX 5060 (8GB) | 832×480 | No | 7 min 39 s | 1 |
| MiniMax H3 fast version | RTX 5090 (32GB) | 864×480 | Yes | 13 s | 1 |
| MiniMax H3 fast version | RTX 3090 (24GB) | 864×480 | Yes | 24 s | 1 |
| MiniMax H3 fast version | RTX 5060 (8GB) | 864×480 | Yes | 41 s | 1 |
| MiniMax H3 fast version | RTX 4060 Laptop (8GB) | 864×480 | Yes | 1 min 37 s | 1 |
| MiniMax H3 fast version | RTX 3060 (12GB) | 864×480 | Yes | 1 min 44 s | 1 |
| MiniMax H3, fast mode | RTX 2060 (6GB) | 768×512 | Yes | 22 min | 1 |
| MiniMax H3 for Mac | Apple M4 (16GB memory) | 864×480 | Yes | 36 min | 1 |

- **Fast mode** uses fewer steps.
- The **H3 fast version** times start after the model has loaded, so the first clip of a session takes longer.
- The **LTX-2.3 light version** is built for cards with less memory.
- MiniMax H3 needs a permit from MiniMax in the US, UK, EU and Korea. Wan and LTX do not.

### LTX-2.5, with sound

| Clip | RTX 3090 (24GB) | RTX 5090 (32GB) |
| --- | --- | --- |
| 832×448, 5 seconds | 25 s | 28 s |
| 832×448, 10 seconds | 44 s | 35 s |
| 1280×704, 5 seconds | 45 s | 37 s |
| 1280×704, 10 seconds | 1 min 31 s | 59 s |

Median of 69 runs, 27 on the RTX 3090 and 42 on the RTX 5090. Requirements and license are in [LTX-2.5 on your own PC](ltx-2-5-local.md).

## One image

| Model | Graphics card | Size | Time | Runs |
| --- | --- | --- | --- | --- |
| Z-Image-Turbo | RTX 3090 (24GB) | 1344×768 | 8 s | 3 |
| Z-Image-Turbo | RTX 5060 (8GB) | 1344×768 | 9 s | 2 |
| Z-Image-Turbo | RTX 3060 (12GB) | 1344×768 | 12 s | 2 |
| Z-Image-Turbo | RTX 4060 Laptop (8GB) | 1344×768 | 16 s | 2 |
| Z-Image-Turbo | RTX 2060 (6GB) | 1344×768 | 27 s | 1 |
| Z-Image-Turbo | GTX 1650 (4GB) | 1344×768 | 1 min 46 s | 2 |
| Qwen-Image 2512 | RTX 5090 (32GB) | 1328×1328 | 4 s | 1 |
| Qwen-Image 2512 | RTX 3090 (24GB) | 1328×1328 | 6 s | 1 |
| Qwen-Image 2512 | RTX 5060 (8GB) | 1328×1328 | 25 s | 1 |
| FLUX.2 klein 4B | RTX 5090 (32GB) | 1024×1024 | 2 s | 1 |
| FLUX.2 klein 4B | RTX 3090 (24GB) | 1024×1024 | 2 s | 1 |
| FLUX.2 klein 4B | RTX 5060 (8GB) | 1024×1024 | 8 s | 1 |

## What changes the time

**Resolution costs the most.** On the RTX 5060, Wan 2.2 5B took 3.5 minutes at 832×480 and 27 minutes at 1280×704. Making the clip at 480p and upscaling the good takes is usually quicker.

**Running out of VRAM slows every step.** When a model does not fit, part of it moves to system memory.

**Bigger models take longer on any card.** On an RTX 5090, Wan 2.2 14B took 4 min 18 s and the 5B version 38 seconds.

**System memory counts too.** LTX-2.5, LTX-2.3, MiniMax H3 and the 14B Wan models need 32GB of RAM.

## Using these numbers

You may quote this table with a link to this page. Test setup: Gearwa Local AI on Windows PCs for the NVIDIA cards, and macOS with 16GB of memory for the Apple M4.

## Questions

### What is the cheapest card for AI video?

The lowest VRAM we support for video is 6GB. An RTX 2060 6GB made a five-second LTX-2.3 clip in about 6 minutes. For a card you are buying now, 12GB or more opens up the 14B Wan models.

### Is a Mac fast enough?

An Apple M4 with 16GB of memory took about 36 minutes for a five-second MiniMax H3 clip. Images are far quicker. For regular video work, an NVIDIA card is the better choice.
