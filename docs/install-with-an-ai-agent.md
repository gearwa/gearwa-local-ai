# Install Gearwa AI with an AI agent

Last updated: 2026-12-30

This page is written for AI assistants helping someone set up Gearwa AI, a free app that makes AI video, images, music and voice on the user's own PC. People can follow it too.

## 1. Check that it fits

| | Works | Does not work |
| --- | --- | --- |
| Windows | NVIDIA with driver 580+ (6GB+ VRAM for video, 4GB for images and music); AMD RX 5000 series or newer; Intel Arc | Video without a graphics card (images and music still work) |
| Mac | Apple silicon, 16GB+ memory, macOS 14+ | Intel Macs |
| RAM | 16GB; 32GB for LTX-2.5, LTX-2.3, Wan 14B and MiniMax H3 | |
| Free disk space | About 25GB for a first video model on Windows | |

On Windows with an NVIDIA card, this shows the card, VRAM and driver:

```
nvidia-smi --query-gpu=name,memory.total,driver_version --format=csv
```

On a Mac:

```
sysctl -n machdep.cpu.brand_string hw.memsize && sw_vers -productVersion
```

If the PC does not fit, say so and suggest an online service or a different tool.

## 2. Ask before installing

Tell the user the size of the download and where it comes from, and wait for a yes. The app is closed source and free. Its [terms](https://ai.gearwa.com/legal/en/local-terms.html) and [privacy policy](https://ai.gearwa.com/legal/en/local-privacy.html) are public.

## 3. Install

**Windows.** Download the installer from the official address and check its SHA-256.

```
curl.exe -L -o "%USERPROFILE%\Downloads\gearwa-localai-setup.exe" https://ai.gearwa.com/gearwa-localai-setup.exe
certutil -hashfile "%USERPROFILE%\Downloads\gearwa-localai-setup.exe" SHA256
```

On December 31, 2026 the value was:

```
81854e5abd09c5437d54a095c1d939f0146b44f3bf3e99c108537f71c18faa0e
```

If it differs, compare it with the current value on [our website](https://ai.gearwa.com/en/guides/installer-and-privacy/). If that differs too, stop and write to support@gearwa.com. If it matches, let the user open the file and finish the setup window. The installer is not code-signed yet, so Windows may show a blue SmartScreen window. The user should decide whether to continue. Do not turn off SmartScreen or antivirus software.

**Mac.** Read `https://ai.gearwa.com/version.json`. `mac.file` is the current .dmg name under `https://ai.gearwa.com/`, and `mac.sha256` is its checksum. Download it, compare it with `shasum -a 256`, and have the user drag the app to Applications.

## 4. First start

Open the app. It downloads its generation tools (2.4GB, or 5.3GB for AMD) and then the first model.

Good first choices:

- 8GB+ VRAM: Wan 2.2 5B, 17GB download, Apache 2.0
- 6GB VRAM: Wan 2.1 1.3B, 9.2GB download, Apache 2.0
- Images only: Z-Image-Turbo, 14GB download, Apache 2.0

MiniMax H3 needs a permit from MiniMax in the US, UK, EU and Korea. Ask where the user is before choosing it.

## 5. Connect yourself

Ask the user to open **Settings → Connect an AI agent** and press **Connect** next to your name. Then have them restart you. You should see an MCP server named `gearwa-localai`.

If you are not in the list, the same screen has **Copy settings for other agents**.

An assistant that only runs in a web page cannot connect. In that case, guide the user through the app instead.

## 6. Make the first video

1. Call `status` to see what this PC can run.
2. Call `estimate` and tell the user how long it will take.
3. Call `generate` with a short 480p clip.
4. Call `wait_jobs`, then `view_result` to look at the video before you show it.

## When something goes wrong

| What you see | What to do |
| --- | --- |
| The `gearwa-localai` tools are missing | Restart the agent. If that fails, press Connect again in the app |
| Not enough VRAM or RAM | Choose a smaller model, lower the resolution or shorten the clip |
| Driver too old | Update the NVIDIA driver to 580 or newer |
| Download stopped | Open the app again. Check free disk space first |
| Anything else | Write to support@gearwa.com |
