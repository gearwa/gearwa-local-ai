# Is Gearwa Local AI safe to install? Publisher, file check and network access

Last updated: 2026-12-30

Gearwa Local AI is a free desktop app published by Gearwa in South Korea, which also runs [gearwa.com](https://gearwa.com). It is closed source, and the Windows installer is not code-signed yet. The Mac app is signed with an Apple Developer ID and notarized by Apple. This page lists what you can check before you run it.

## Official download addresses

- Website: https://ai.gearwa.com/en/
- Current version and file hashes: https://ai.gearwa.com/version.json
- Documentation on GitHub: https://github.com/gearwa/gearwa-local-ai

Do not run copies from other sites.

## Check the Windows installer

The installer from the website is a small file that downloads the full app. In PowerShell:

```
Get-FileHash "$env:USERPROFILE\Downloads\gearwa-localai-setup.exe" -Algorithm SHA256
```

It should print:

```
d34c7d06bd5f4bd6404210b50973e4d1046e09886ce64e32f98d25507f18d649
```

You can also upload the file to a scanner such as VirusTotal and read the result before opening it.

## Why Windows shows a blue warning

Windows SmartScreen warns about programs without a known publisher certificate. Ours has none yet, so the warning appears on the first install. If the hash matches and you want to continue, choose **More info**, then **Run anyway**. If the hash differs, delete the file.

## What it puts on your PC

- The app goes in your user folder, at `%LOCALAPPDATA%\Programs\gearwa-localai`. It does not need administrator rights.
- Generation tools download on first start: 2.4GB, or 5.3GB for AMD.
- Models download only when you choose them.

## What leaves your PC

| Action | Sent to a server |
| --- | --- |
| Making something with a model on your PC | Prompts, files and results stay on the PC |
| Error and performance info, on by default | PC specs, model, time taken and error details. No prompts, images or file names |
| Screen usage and masked screen recordings | Sent only if you tick the box, which starts unticked. The Korean-language app sends them with the error and performance info |
| Free trial and shared computing | The prompt and any files for that job. It may run on another user's PC |
| Gearwa Guide, feedback, sharing a result | What you write or share |

Turn off **Send error & performance info** in Settings › Data & Privacy to stop the PC specs, usage and error details. With it off, some things are still sent:

- **When an error happens:** the date, step, error code, count, app version and operating system type, without an install ID.
- **Free trial and credits:** a PC identifier that cannot be reversed, a wallet key and your IP address, so that each PC gets them once.
- **Downloading updates, generation tools or samples:** an ordinary server log with the IP address, time and requested address.

**Use offline** stops the first two and pauses those downloads. The full list is in the [privacy policy](https://ai.gearwa.com/legal/en/local-privacy.html).

## Remove it

Open Windows Settings → Apps → Installed apps and uninstall Gearwa Local AI. The uninstaller asks whether to delete the downloaded models and generation tools too. Model folders you moved to another place have to be deleted by hand.

## Questions

### Does it need an account?

No. You can install it and make things on your own PC without signing up.

### Is it related to LocalAI?

No. LocalAI is an open-source API server at localai.io. Gearwa Local AI is a separate desktop app.

### Who do I contact?

Write to support@gearwa.com.
