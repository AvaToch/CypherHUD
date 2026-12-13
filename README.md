<p align="center">
<a href="README.md"><img src="https://img.shields.io/badge/English-27272a?style=for-the-badge&labelColor=09090b" alt="English"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-18181b?style=for-the-badge&labelColor=09090b" alt="Русский"></a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=09090b&height=124&text=CypherHUD&fontColor=f4f4f5&fontSize=44&desc=AvaToch&descAlignY=80&descColor=71717a" alt="CypherHUD">

# CypherHUD

Talk to a Windows assistant by voice and see its replies in a floating HUD.

<a href="https://github.com/AvaToch/CypherHUD/releases/latest"><img src="https://img.shields.io/badge/Download-18181b?style=for-the-badge&labelColor=09090b" alt="Download"></a> <a href="https://github.com/AvaToch/CypherHUD/releases"><img src="https://img.shields.io/badge/Windows%20x64-27272a?style=for-the-badge&labelColor=09090b" alt="Windows x64"></a>

## Architecture

Python and PySide6 render the HUD. Vosk detects the wake phrase locally. Gemini Live handles cloud conversations. Windows DPAPI encrypts the saved API key and proxy for the current Windows user.

## Requirements and limitations

Windows 11 x64, microphone, speakers, internet and a Gemini key with Live access. Audio and requested screen context can leave the PC. Close sensitive windows. DPAPI does not isolate other apps running as you.

## Quick Start & User Guide

1. From the same release download [CypherHUD-Setup.exe](https://github.com/AvaToch/CypherHUD/releases/latest/download/CypherHUD-Setup.exe) and [SHA256SUMS.txt](https://github.com/AvaToch/CypherHUD/releases/latest/download/SHA256SUMS.txt). Compare the PowerShell hash with the matching filename. Stop if it differs.

   ```powershell
   Get-FileHash .\CypherHUD-Setup.exe -Algorithm SHA256
   ```

2. Quit older copies in the tray. Install into a dedicated folder. Open Settings, enter the key or set GEMINI_API_KEY, choose a supported model and select audio devices. Save and restart to check the settings.

3. Choose wake phrase, push-to-talk or both. Say “сайфер” or use Alt+V. Ctrl+Alt+G toggles game mode, where wake detection stops and you hold Alt+~ to talk.

4. To remove a saved key, clear the field and save. Remove any environment override separately. Revoke previously exposed keys with the provider.

5. Turn off autostart, exit via the tray and uninstall Cypher HUD through Windows Installed apps. For a reset, rename `%APPDATA%\JarvisHUD` while closed. This folder also holds history and memory.

## Feedback & Bug Reports

Include the app version, Windows build, steps, expected result and actual result. Remove keys, personal paths and private data from screenshots and logs.

[ambroztimur@gmail.com](mailto:ambroztimur@gmail.com) · [GitHub Issues](https://github.com/AvaToch/CypherHUD/issues) · [Telegram @avatoch](https://t.me/avatoch)

Copyright (c) 2026 AvaToch - [All Rights Reserved](LICENSE)
