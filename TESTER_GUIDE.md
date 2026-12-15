# Perseus beta: tester guide

Thanks for trying Perseus! It's an AI assistant that runs on your Windows PC and that you can talk to from your Android phone, at home or away. Setup takes about 10 minutes.

Before you start, please read the **beta terms** (`BETA_TERMS.md`). Perseus can run commands and change files on your PC, so use it on a computer with backups.

## What you need

- **A Windows PC** that you leave on when you want to use Perseus. Windows 11 is tested. Windows 10 (64-bit) should work but hasn't been tried yet.
- **An Android phone with Android 15 or newer.** Older versions can't install the app.
- **An AI model provider**: an API key or an account with one of the providers Perseus offers, for example a Claude, ChatGPT or GitHub Copilot subscription. Perseus has no model of its own, and your provider bills you directly.
- **The two files from the latest release** (or that you were sent): the Windows installer (`Perseus-…-beta.msi`) and the phone app (`Perseus-…-beta.apk`).

## 1. Install Perseus on your PC

1. Run the `.msi` file.
2. Windows will probably say **"Windows protected your PC"**. That's because this beta isn't signed yet. Click **More info**, then **Run anyway**.
3. Perseus installs for your Windows user only, so it doesn't ask for administrator rights. Open it from the Start menu. It also lives in the tray, near the clock.
4. If Windows Firewall asks whether to allow network access, **allow it on private networks**. Without it your phone can't reach the PC.

The first start takes a little longer: Perseus sets up its built-in assistant engine and downloads a few parts, so stay online.

## 2. Connect an AI model

On the PC, open **Settings → Model providers** and choose **Connect a provider…**. Pick your provider, then paste an API key or sign in, whichever it offers. When it shows as connected, pick a model from the model picker at the top.

## 3. Install the app on your phone

1. Copy the `.apk` file to your phone, or open it from the message or link you received.
2. Android asks you to allow your browser or Files app to **install unknown apps**. Allow it for that app.
3. If Google Play Protect warns about an unknown app, choose to install anyway. It's unknown to Play only because the beta isn't on the Play Store yet.

## 4. Pair the phone with the PC

For the first pairing, have the phone on the **same Wi-Fi** as the PC.

1. On the PC: **Settings → Phones → Show code**. A QR code appears for 2 minutes.
2. On the phone: open Perseus and tap **Scan pairing code**, then point the camera at the code.
3. The phone tries every address in the code and connects. Send a message to check it answers.

## 5. Permissions on the phone

Perseus asks for each permission when a feature needs it. All of them are optional:

| Permission | Used for |
|---|---|
| Microphone | Talking to Perseus instead of typing |
| Notifications | Routine reports, questions and approvals |
| Alarms & reminders | Notifying you on time when a routine runs |
| Location (including "Allow all the time") | Routines that start when you arrive somewhere or leave |
| Nearby devices (Bluetooth) | Routines that start when a device connects, e.g. your car |
| Notification access, Display over other apps | Playing music in YouTube Music without leaving what you're doing |

## 6. Using Perseus away from home (Tailscale)

On the same Wi-Fi, Perseus works without anything else. To reach your PC from anywhere (mobile data, work, travel), use **Tailscale**. It's free for personal use and creates a private network between your devices.

1. Install Tailscale on the PC (tailscale.com/download) and on the phone (Google Play), and **sign in with the same account on both**.
2. On the PC, open **Settings → Phones → Show code** again and scan it from the phone. The code now includes the PC's Tailscale address, and the phone keeps the best one that works.
3. Keep Tailscale connected on the phone. Android's "Always-on VPN" setting for Tailscale is the easiest way.

## Known limitations in this beta

- **No notifications while the phone app is fully closed** for questions, approvals, routines started by something happening on the PC, and routines you created while the app was closed. Scheduled routines still notify on time, and everything appears when you open the app.
- **The PC has to be on and awake.** A sleeping PC can't answer.
- **Updates are manual** (see below), and Windows shows the "protected your PC" warning each time.
- Expect bugs: it's a beta. Telling us about them is the most useful thing you can do.

## Updating

- **PC:** run the new `.msi`. It replaces the old version and keeps your conversations and settings.
- **Phone:** open the new `.apk`. It installs over the old one and stays paired.

## Uninstalling

- **PC:** Windows Settings → Apps → Perseus → Uninstall. Your data stays in `%APPDATA%\Jarvis` (the app's former name). Delete that folder to remove everything.
- **Phone:** uninstall it like any app.

## Feedback and problems

Send feedback, bugs and ideas as an issue at **[github.com/odblabstech/Perseus/issues](https://github.com/odblabstech/Perseus/issues)**. Issues are public, so leave out anything private. What helps most: what you did, what you expected, and what happened instead. A screenshot is great.

If something on the PC goes wrong, the log is in `%APPDATA%\Jarvis\logs` (`gateway.log`). It can include text from your conversations, so look through it and remove anything private before you post it.

## Legal

- Beta terms: `BETA_TERMS.md`
- Third-party components and their licenses: `THIRD_PARTY_NOTICES.txt`
