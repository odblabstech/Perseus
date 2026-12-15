# Perseus beta: terms of use

Last updated: 15 December 2026

Perseus is an AI assistant that runs on your Windows PC and that you can use from your Android phone. This is a **free, pre-release test version** (the "beta"), offered by David Bellon ("we"). By installing or using it, you agree to these terms. If you don't agree, please don't install it.

## 1. Please read this first: Perseus acts on your computer

Perseus does more than chat. On the PC where it is installed, it can:
- run commands and programs;
- read, create, change and delete files;
- take screenshots.

On your phone, it can set alarms and timers, play music and react to events such as arriving home.

- **It can make mistakes.** AI models misunderstand requests and sometimes act wrongly with full confidence.
- **Approvals are not a safety barrier.** Perseus asks before some actions, but that is a convenience, not a security boundary. The assistant is not isolated from the rest of your PC.
- **Protect yourself:** keep backups of anything important. Don't use the beta on a work computer, on a PC holding data you must protect for others, or with files you cannot afford to lose. Read what Perseus proposes before you approve it.

## 2. What you may do

We give you a personal, free, non-transferable right to install and use the beta on your own devices, for your own use, while the beta lasts. Please don't:
- upload or host the installers or the app file anywhere else: to share Perseus, send people to its download page instead;
- give your pairing codes to anyone;
- publish, sell or redistribute Perseus or any part of it;
- remove the notices that come with it.

Perseus includes third-party components that are used under their own licenses, listed in `THIRD_PARTY_NOTICES.txt`. Nothing in these terms limits your rights under those licenses.

## 3. Your AI provider and its costs

Perseus has no AI model of its own: you connect a model provider of your choice. Whatever you give the assistant goes to that provider under the provider's own terms and privacy policy. That includes your messages, and any files, screenshots and other content the assistant works with. Some free models may use what you send to train their models, so check before you choose one. **Any charges from your provider are between you and the provider.** An assistant that runs routines or long tasks can use a lot of your provider's quota.

## 4. Your data

- **It stays on your devices.** Perseus runs on your PC. Your conversations, memory, routines and settings are stored there (in `%APPDATA%\Jarvis`) and on your phone. Phone and PC talk to each other directly, on your home network or through Tailscale if you set it up.
- **We don't collect it.** We have no servers for this beta. Perseus sends us no analytics, crash reports or usage data.
- **Other services contacted:**
  - your AI provider (above);
  - Google: the phone app gets a notification token from Firebase Cloud Messaging, scanning a pairing code uses Google's code scanner, and voice input uses your phone's speech recognition service, which may be Google's;
  - websites the assistant opens when it searches or browses for you;
  - YouTube Music when you ask for music;
  - Tailscale, if you use it.
- **Feedback and logs.** If you send us feedback or log files, we use them only to fix and improve Perseus. Feedback goes through GitHub issues, which **anyone can read**: logs can contain personal content from your conversations, so look through them and remove anything private before you post them.

## 5. It's a beta

- Expect bugs, missing features and changes. A beta version may stop working properly or stop being supported, and data may be lost.
- We have no obligation to provide support, updates or fixes, and we can end the beta, or your access to it, at any time.
- Perseus may become a paid product. Taking part in the beta does not by itself entitle you to future versions for free.

## 6. No warranty, and limits on liability

The beta is provided **"as is", without warranty of any kind**. To the fullest extent the law allows, we are not liable for any loss or damage from using it. That includes lost or damaged files or data, actions taken on your PC or phone, and charges from AI providers or other services. Nothing in these terms limits any liability that cannot be limited by law, or your rights as a consumer under the law of the country where you live.

## 7. Feedback

You don't have to send feedback. If you do, we may use it freely to improve Perseus, with no obligation to you.

## 8. Stopping

You can stop at any time by uninstalling Perseus from your PC and phone. Uninstalling on Windows keeps your data. To remove it too, delete the folder `%APPDATA%\Jarvis` (the folder carries the app's former name).

## 9. Contact

Questions, problems or feedback: open an issue at https://github.com/odblabstech/Perseus/issues. Issues are public, so don't post private details there.
