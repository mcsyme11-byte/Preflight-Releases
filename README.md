<p align="center"><img src="brand/preflight-patch-256.png" width="160" height="160" alt="Preflight patch"></p>

<h1 align="center">Preflight</h1>

<p align="center"><b>Sign in. Your apps are ready.</b><br>
A free Windows launcher that opens the apps you choose after you sign in or wake your PC, and skips any that are already open.</p>

---

## Status

**Version 0.6.0**: an installer, and updates with one click. Download [Preflight-Setup.exe](https://mcsyme11-byte.github.io/Preflight-Releases/Preflight-Setup.exe) from the website; each version has a page under [Releases](../../releases). The website is [mcsyme11-byte.github.io/Preflight-Releases](https://mcsyme11-byte.github.io/Preflight-Releases/), with the [Settings guide](https://mcsyme11-byte.github.io/Preflight-Releases/guide.html) and [Get help](https://mcsyme11-byte.github.io/Preflight-Releases/help.html). Its files are in `docs/`; the update files installed copies read are in `docs/updates/`.

## What it does

- **After sign-in and after a wake:** once you are on the desktop, Preflight opens the apps on your list, one after another, minimized if you want.
- **Nothing opens twice:** an app that is already running is left alone, including apps that start through an updater, Microsoft Store apps and Chrome web apps.
- **A short notice first:** a countdown with **Skip** and **Pause**, and holding **Shift** skips a run.
- **Settings window:** add apps from the Start menu, as program files or as Store apps; set the order, a wait for each app, and when it runs.

## Built to be safe

| Promise | What it means |
|---|---|
| Never as administrator | Preflight runs as you and never asks for elevation. A program that needs administrator rights is not started by it. |
| Never closes anything | It never closes, restarts or changes another program, or touches other apps' files or settings. |
| No tracking | No account, no tracking. Its only connection: a once-a-day look for a new version on its own website, installed when you press Update now (never while the simulator runs). |
| Only real, local programs | Each app is checked before every launch. If its publisher changes, it waits for you to confirm. |
| Easy to remove | Installed for your account only. Uninstall it in Windows Settings › Apps: that removes its start-up entry too. Nothing system-wide. |

## Requirements

Windows 11, 64-bit. Nothing else to install: the .NET runtime is built into `Preflight.exe`, and the settings window uses Microsoft Edge WebView2, which comes with Windows.

## Help and contact

Questions and problem reports: [mcsyme11@gmail.com](mailto:mcsyme11@gmail.com).

## Licence

Preflight is free to use. It may not be sold or repackaged. It is provided as is, without warranty. The full [Terms of Use](https://mcsyme11-byte.github.io/Preflight-Releases/terms.html) and [Privacy Policy](https://mcsyme11-byte.github.io/Preflight-Releases/privacy.html) are on the website. The source code is not published. Components built into Preflight are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Credit

Idea, design, direction and testing by Malcolm Syme. The code is written with Claude, an AI coding assistant.

---

<p align="center"><sub>Preflight · © 2026 Malcolm Syme · All rights reserved · <a href="mailto:mcsyme11@gmail.com">mcsyme11@gmail.com</a><br>Preflight and the Preflight patch are trademarks of Malcolm Syme.</sub></p>
