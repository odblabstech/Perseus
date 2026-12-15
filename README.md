# Perseus (beta)

![Perseus: your PC does the work, your phone is the remote](media/banner.png)

Perseus is an AI assistant that runs on your Windows PC and that you can talk to from your Android phone, at home or away. It uses the AI provider you already have (an API key, or a Claude, ChatGPT or GitHub Copilot subscription, for example).

The short version: it's an assistant with your own computer behind it. It reads and changes files, runs commands, looks things up and answers out loud, and your phone is the remote control.

**▶ [Watch the one-minute tour](media/demo.mp4)** (1:12) — the whole thing in motion before you read any of this.

**This is a beta.** Perseus can run commands and change files on your PC, so use it on a computer with backups, and read the [beta terms](BETA_TERMS.md) before installing.

## Where it runs

**Windows and Android, for now.** Windows 11 is what we build and test on; Windows 10 (64-bit) should work but hasn't been tried, and the phone app needs Android 15 or newer.

There is no Mac, Linux or iPhone version yet. Linux and macOS are the next ones on the list, and iOS after that; there are no dates for either, so don't wait for them. If you're on something else, this beta isn't for you yet.

## What it can do

**On your PC**

- **One installer, nothing else to set up.** The Windows app runs the assistant itself: no Python, no terminal, no config files. Connect your provider in **Settings → Model providers** and start typing.
- **A real chat app.** Run several conversations at once, queue a follow-up while it's still working, press Ctrl+K to search everything, type `/` for commands and `@` to mention a file.
- **It works in your files.** Tidy a folder, fix a script, summarise a document, run a build, write the code for that thing you've been putting off.
- **Projects, agents and memory.** Point a project at a folder so it knows where to work, make agents for the jobs you repeat, and let Perseus remember the lasting facts about you.
- **You stay in charge.** It asks before risky things such as deleting files or installing software, and you can undo a turn's file edits and see everything a conversation changed.

![Perseus for Windows: a project open, edits as a diff, the steps it took and the model picker](media/desktop.png)

**On your phone**

- **Pair in seconds** by scanning a code shown on the PC. After that it just connects.
- **Talk or type.** Share a link or a picture to Perseus, ask for a file from your PC, have the answer read aloud.
- **It acts on your phone**: alarms, timers, music, the torch, opening an app.
- **Your phone's assistant.** Set Perseus as the digital assistant and open it with the power button, and pick one of ten themes.

![The phone app: ask for the invoice from your PC and for some music, both come back as cards](media/pocket.png)

One honest note on those phone actions: they're a fixed, short list of predefined things, not a way to run commands on your phone. Perseus can't invent new ones or reach into your phone on its own. They're all optional, each can be switched off in the app's Settings, and it only asks for a permission when a feature needs it.

### While you're away

Routines run on a schedule ("every morning at 8, summarise my news") or when something happens ("when I get in the car, tell me about the traffic"). Reports find you on the phone, a routine you scheduled arrives even with the app closed, and everything is there when you open it again.

![Routines on the phone: next run, last result, and a conversation for each](media/routines.png)

## Is it safe to install?

It's the same files we run ourselves, and you don't have to take our word for it:

- **Scanned before publishing.** Every release is checked on [VirusTotal](https://www.virustotal.com/gui/home/upload) before it goes up.
- **Check it yourself.** Upload the `.msi` or the `.apk` there and read the result. If anything looks off, tell us instead of installing it.
- **Checksums.** Each release lists the SHA-256 of both files in `SHA256SUMS.txt`, so you can confirm the download arrived intact (the command is under [Download](#download)).
- **Your data stays on your devices.** Conversations, memory, routines and settings live on your PC in `%APPDATA%\Jarvis` and on your phone. We have no servers and collect nothing; the phone and the PC talk to each other directly. What does leave the machine: the prompts and files you send to your AI provider, a few Google services the phone app uses (notifications, the code scanner, speech recognition), websites Perseus opens when you ask it to look something up, and Tailscale if you set it up. The [beta terms](BETA_TERMS.md) list them all.
- **It can change your files, which is the point and the risk.** It runs as your Windows user, so keep backups and read the beta terms.

## Download

Get both files from the **[latest release](../../releases/latest)**:

| File | Install it on |
|---|---|
| `Perseus-<version>-beta.msi` | Your Windows PC (Windows 11; Windows 10 64-bit should work) |
| `Perseus-<version>-beta.apk` | Your Android phone (Android 15 or newer) |

Then follow the **[tester guide](TESTER_GUIDE.md)**. Setup takes about 10 minutes.

![Pairing: a code on the PC, scanned from the phone, and the two are talking](media/setup.png)

To check a download on Windows, run this in PowerShell and compare the result with `SHA256SUMS.txt`:

```powershell
Get-FileHash .\Perseus-<version>-beta.msi -Algorithm SHA256
```

## Before you install

- **Windows will warn you.** The installer isn't signed yet, so Windows shows "Windows protected your PC". Click **More info**, then **Run anyway**.
- **Android will ask you to allow "Install unknown apps"**, because the app isn't on the Play Store yet. Google Play Protect may also warn you. Choose to install anyway.

## Known limits in this beta

- **Notifications don't always arrive while your phone is asleep or the app is fully closed.** Routines you scheduled still fire on time and everything is there when you open the app, but questions, approvals and some routine reports can wait. Proper background notifications are the next thing to do on our side.
- **Your PC has to be on and awake.** A sleeping PC can't answer.
- **Away from home you need Tailscale, set up by you.** On the same Wi-Fi it just works. From mobile data, work or travel, the phone reaches the PC through [Tailscale](https://tailscale.com/download) (free for personal use): install it on the PC and the phone, sign in with the same account, then pair again so the code includes the PC's Tailscale address. The [tester guide](TESTER_GUIDE.md) walks through it step by step.
- **Updates are manual**, and Windows shows the "protected your PC" warning each time until the installer is signed.
- **Expect bugs.** It's a beta, and reporting them is the most useful thing you can do.

## Make it yours

Nothing here is locked down. From the app you can:

- pick the provider and model you like, and switch whenever you want;
- write agents for the jobs you repeat, each with its own instructions;
- point projects at your folders so Perseus knows where to work;
- choose a theme (ten of them) and decide whether it speaks, listens, or waits for its wake word;
- teach it routines: on a schedule, or when your phone gets in the car, reaches home, leaves work or starts charging.

And Perseus is built to be extended rather than finished: the desktop app and the server behind it are made to grow, so adding features of your own to either side is where this is heading. Until the code is out, send your ideas as issues; they shape what comes next.

## Updating

Download the new release and install it over the old one. Run the new `.msi` on the PC and open the new `.apk` on the phone. Your conversations, settings and pairing are kept.

## Feedback

Found a bug or have an idea? Open an issue at **[github.com/odblabstech/Perseus/issues](https://github.com/odblabstech/Perseus/issues)** (issues are public, so leave out private details). Say what you did, what you expected and what happened instead; a screenshot helps a lot.

## Legal

- [Beta terms](BETA_TERMS.md)
- [Third-party components and their licenses](THIRD_PARTY_NOTICES.txt)

Perseus is not open source. This repository holds only the downloads and these documents.
