<div align="center">

**English** | [Русский](./README.ru.md)

<img src="./assets/hero.svg" width="900" alt="CypherHUD - Voice AI Assistant and Desktop Overlay for Windows">

<br>

[**Download Installer**](https://github.com/AvaToch/CypherHUD/releases/latest/download/CypherHUD-Setup.exe) · [**Latest Release**](https://github.com/AvaToch/CypherHUD/releases/latest) · [**All Releases**](https://github.com/AvaToch/CypherHUD/releases) · [**Report a Bug**](https://github.com/AvaToch/CypherHUD/issues)

`Windows 11 x64` `Python` `PySide6` `Gemini Live API` `Vosk` `Windows DPAPI`

</div>

---

# CypherHUD

A voice-controlled AI assistant with a floating desktop overlay for Windows.

Activate the assistant using a local wake phrase or push-to-talk, communicate through Gemini Live and view responses in the HUD.

## 01 / Download & Releases

| Distribution | Description |
|---|---|
| [**CypherHUD-Setup.exe**](https://github.com/AvaToch/CypherHUD/releases/latest/download/CypherHUD-Setup.exe) | Windows installer |
| [**SHA256SUMS.txt**](https://github.com/AvaToch/CypherHUD/releases/latest/download/SHA256SUMS.txt) | SHA-256 checksums |
| [**Latest Release**](https://github.com/AvaToch/CypherHUD/releases/latest) | Downloads and release notes |
| [All Releases](https://github.com/AvaToch/CypherHUD/releases) | Previous versions |

> [!IMPORTANT]
> Download the installer and checksum file from the same release.

Verify the installer in PowerShell:

```powershell
Get-FileHash .\CypherHUD-Setup.exe -Algorithm SHA256
```

Compare the result with the matching filename in `SHA256SUMS.txt`. Do not proceed if the hashes differ.

## 02 / Features

| Feature | Description |
|---|---|
| Voice assistant | Voice conversations through Gemini Live API |
| Floating HUD | Display assistant responses in a desktop overlay |
| Local wake-word detection | Detect the activation phrase through Vosk |
| Push-to-talk | Activate the assistant through a keyboard shortcut |
| Game mode | Dedicated manual voice activation during gameplay |
| Screen context | Provide requested screen context to the assistant |
| Audio configuration | Select input and output devices |
| Protected settings | Encrypt saved API and proxy settings using Windows DPAPI |
| Conversation data | Local history and memory storage |

## 03 / Architecture

```text
CypherHUD
├── Desktop Interface
│   └── PySide6 HUD
├── Voice Activation
│   ├── Vosk Wake-word Detection
│   └── Push-to-Talk
├── AI Communication
│   └── Gemini Live API
├── Windows Integration
│   ├── Global Hotkeys
│   └── Windows DPAPI
└── Local Application Data
    ├── Settings
    ├── History
    └── Memory
```

| Component | Responsibility |
|---|---|
| Python | Application coordination and assistant logic |
| PySide6 | Floating HUD and settings interface |
| Vosk | Local wake phrase recognition |
| Gemini Live API | Cloud-based voice conversations |
| Windows DPAPI | Encryption of saved API key and proxy data |

### Voice processing

```text
Microphone
    |
    +--> Local Vosk wake-word detection
    |
    +--> Push-to-talk activation
                |
                v
         Gemini Live API
                |
                v
        Audio response + HUD
```

> [!NOTE]
> Wake-word detection is local. Gemini Live conversations require network access and cloud processing.

## 04 / Requirements & Limitations

| Requirement | Details |
|---|---|
| Operating system | Windows 11 x64 |
| Audio input | Working microphone |
| Audio output | Speakers or headphones |
| Internet | Required for Gemini Live |
| API access | Gemini API key with Live access |
| Model | Supported Gemini Live model |

> [!IMPORTANT]
> CypherHUD requires your own Gemini API access. Model availability and usage restrictions depend on the provider and your account.

### Privacy and data processing

| Data | Processing or storage |
|---|---|
| Wake phrase | Local recognition through Vosk |
| Active voice conversation | Gemini Live cloud processing |
| Requested screen context | May be transmitted to the cloud |
| Saved API key | Windows DPAPI encryption |
| Saved proxy settings | Windows DPAPI encryption |
| History and memory | Local application data |

> [!WARNING]
> Audio and requested screen context can leave your computer during cloud interactions.
>
> Close sensitive windows and avoid sharing confidential information.

## 05 / Quick Start & User Guide

### Installation

1. Download and verify `CypherHUD-Setup.exe`.
2. Quit any older running instance through the system tray.
3. Run the installer.
4. Install CypherHUD into a dedicated folder.
5. Launch the application.

### Initial configuration

1. Open **Settings**.
2. Configure your Gemini API key.
3. Select a supported Gemini Live model.
4. Choose your microphone.
5. Choose your audio output device.
6. Select an activation mode.
7. Save the settings.
8. Restart CypherHUD and verify the configuration.

### API key configuration

CypherHUD supports two configuration methods:

| Method | Description |
|---|---|
| Application settings | Enter and save the key in the settings interface |
| Environment variable | Provide the key using `GEMINI_API_KEY` |

Do not commit API keys to GitHub or include them in screenshots, logs or public configuration files.

### Activation modes

| Mode | Behavior |
|---|---|
| **Wake phrase** | Activate using the phrase `сайфер` |
| **Push-to-talk** | Activate through the configured keyboard shortcut |
| **Combined** | Use both voice activation and push-to-talk |
| **Game mode** | Disable wake detection and use manual voice activation |

### Keyboard shortcuts

| Shortcut | Action |
|---|---|
| <kbd>Alt</kbd> + <kbd>V</kbd> | Voice activation / push-to-talk |
| <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>G</kbd> | Toggle game mode |
| <kbd>Alt</kbd> + <kbd>~</kbd> | Hold to talk in game mode |

### Game mode

Game mode changes the activation behavior:

- Local wake-word detection is disabled.
- Voice interaction uses manual activation.
- Hold `Alt+~` to speak.
- Use `Ctrl+Alt+G` to switch modes.

## 06 / Security & Local Storage

### Windows DPAPI

CypherHUD encrypts the saved API key and proxy configuration using the Windows Data Protection API.

The protected values are associated with the current Windows user.

> [!WARNING]
> DPAPI protects stored values but does not isolate applications running under the same Windows account.
>
> Environment variables are separate from DPAPI-protected application settings.

### Removing an API key

1. Open Settings.
2. Clear the saved API key field.
3. Save the configuration.
4. Remove any `GEMINI_API_KEY` environment override separately.
5. Restart the application.

If a key was previously exposed, revoke it through the provider.

### Application data

CypherHUD uses the following local directory:

```text
%APPDATA%\JarvisHUD
```

This directory also contains application history and memory.

### Reset

1. Close CypherHUD completely.
2. Back up any data you want to preserve.
3. Rename the `JarvisHUD` folder.
4. Restart the application.

### Uninstall

1. Disable automatic startup.
2. Exit the application through the system tray.
3. Open Windows **Settings > Apps > Installed apps**.
4. Locate **Cypher HUD**.
5. Select **Uninstall**.
6. Remove remaining local data only if you no longer need it.

## 07 / Feedback & Bug Reports

Please include:

- CypherHUD version
- Windows version and build
- Selected Gemini model
- Activation mode
- Audio device information
- Steps to reproduce
- Expected and actual results

> [!CAUTION]
> Never include API keys, proxy credentials, private conversations or sensitive screen content in public bug reports.

| Contact | Link |
|---|---|
| GitHub Issues | [Open an issue](https://github.com/AvaToch/CypherHUD/issues) |
| Email | [ambroztimur@gmail.com](mailto:ambroztimur@gmail.com) |
| Telegram | [@avatoch](https://t.me/avatoch) |

---

<div align="center">

[**AvaToch**](https://github.com/AvaToch) · [Website](https://avatoch.github.io/) · [Releases](https://github.com/AvaToch/CypherHUD/releases)

Copyright (c) 2026 AvaToch - All Rights Reserved

[License](./LICENSE)

</div>
