# Perseus (beta)

Perseus is an AI assistant that runs on your Windows PC and that you can talk to from your Android phone, at home or away. It uses the AI provider you already have (an API key, or a Claude, ChatGPT or GitHub Copilot subscription, for example).

**This is a beta.** Perseus can run commands and change files on your PC, so use it on a computer with backups, and read the [beta terms](BETA_TERMS.md) before installing.

## Download

Get both files from the **[latest release](../../releases/latest)**:

| File | Install it on |
|---|---|
| `Perseus-<version>-beta.msi` | Your Windows PC (Windows 11; Windows 10 64-bit should work) |
| `Perseus-<version>-beta.apk` | Your Android phone (Android 15 or newer) |

Then follow the **[tester guide](TESTER_GUIDE.md)**. Setup takes about 10 minutes.

Each release also lists the SHA-256 checksum of each file in `SHA256SUMS.txt`. To check a download on Windows, run this in PowerShell and compare the result with that file:

```powershell
Get-FileHash .\Perseus-<version>-beta.msi -Algorithm SHA256
```

## Before you install

- **Windows will warn you.** The installer isn't signed yet, so Windows shows "Windows protected your PC". Click **More info**, then **Run anyway**.
- **Android will ask you to allow "Install unknown apps"**, because the app isn't on the Play Store yet. Google Play Protect may also warn you. Choose to install anyway.
- **Your PC has to be on and awake** for the phone to reach it.
- **To use it away from home**, set up Tailscale (free for personal use). The tester guide explains how.

## Updating

Download the new release and install it over the old one. Run the new `.msi` on the PC and open the new `.apk` on the phone. Your conversations, settings and pairing are kept.

## Feedback

Found a bug or have an idea? Open an issue at **[github.com/odblabstech/Perseus/issues](https://github.com/odblabstech/Perseus/issues)** (issues are public, so leave out private details). Say what you did, what you expected and what happened instead; a screenshot helps a lot.

## Legal

- [Beta terms](BETA_TERMS.md)
- [Third-party components and their licenses](THIRD_PARTY_NOTICES.txt)

Perseus is not open source. This repository holds only the downloads and these documents.
