# Make AI songs with vocals on your own PC, free and without a subscription

Last updated: 2026-12-30

You can write lyrics and get a finished song on an ordinary PC. The fast version of ACE-Step 1.5 Turbo is a 3.4GB download and made a 30-second track in 21 seconds on a GTX 1650 4GB. A PC with only built-in Intel graphics needed 2 min 11 s.

We measured these on our own PCs with Gearwa Local AI, a free app we make for Windows and Mac.

## Time for a 30-second track

| PC | First track |
| --- | --- |
| RTX 5090 (32GB) | 5 s |
| RTX 3090 (24GB) | 6 s |
| RTX 5060 (8GB) | 9 s |
| RTX 2060 (6GB) | 10 s |
| GTX 1650 (4GB) | 21 s |
| No graphics card, Intel UHD 630, Core i7-10700, 16GB RAM | 2 min 11 s |

These are instrumental tracks made with ACE-Step 1.5 Turbo (fast). Loading the model is included. A 60-second song with Korean lyrics took 4 min 19 s on the UHD 630 PC and 36 seconds on a Mac with an M4 and 16GB.

## Which model to choose

| Model | Best for | Length | VRAM | Download | License |
| --- | --- | --- | --- | --- | --- |
| ACE-Step 1.5 Turbo (fast) | Quick drafts, background music, old PCs | 10 s to 4 min | 4GB, or none | 3.4GB | MIT |
| ACE-Step 1.5 XL Turbo | Fuller sound | 10 s to 4 min | 6GB, 24GB recommended | 20GB | MIT |
| MiniMax-Music3 | Clear lyrics and a full song structure | 10 s to 5 min | 6GB, 12GB recommended, NVIDIA | 12GB | MiniMax-Music3 Community |

We gave both the same Korean lyrics for a one-minute song and transcribed the results. MiniMax-Music3 sang every word correctly. ACE-Step 1.5 Turbo blurred two places. MiniMax-Music3 is slower: 46 seconds on an RTX 3090, about 2 minutes on an RTX 3060 and 6 min 26 s on an RTX 5060.

## Local apps and Suno

| | Price | Commercial use | Works offline |
| --- | --- | --- | --- |
| [Gearwa Local AI](https://ai.gearwa.com/en/) | Free, no song limit | Allowed by the ACE-Step license | Yes, after the download |
| [ACE-Step 1.5 official package](https://github.com/ace-step/ACE-Step-1.5) | Free, open source | Allowed by the MIT license | Yes, after the download |
| [Suno](https://suno.com/pricing) | Free with 50 credits a day, or $10 a month for Pro | Paid plans only | No |

Suno is the easier choice if you want polished vocals right away and don't mind a monthly plan. The official ACE-Step package has more controls, such as covers and repainting, and opens in a browser. Gearwa Local AI has one installer and also makes video, images and voice.

Prices and features were read on December 30, 2026.

## Make the first song

1. Install [Gearwa Local AI](https://ai.gearwa.com/en/).
2. Choose Music, then ACE-Step 1.5 Turbo (fast).
3. Describe the style, for example "slow acoustic ballad, warm female voice, piano".
4. Add lyrics, or leave them empty for an instrumental. Press Generate.

Start with 30 seconds. Make the full length once you like the style.

## Questions

### Can I sell the songs or use them on YouTube?

ACE-Step 1.5 uses the MIT license, which allows commercial use. MiniMax-Music3 also allows it; a product that uses the model must show its name, and a separate permit is needed above $20 million in annual revenue. Copyright protection for AI-made songs differs by country.

### Which languages can it sing?

ACE-Step lists more than 50 languages. We tested Korean lyrics on both models.

### Do I need a graphics card?

No. ACE-Step 1.5 Turbo (fast) also runs on built-in graphics. A 30-second track then takes minutes instead of seconds.
