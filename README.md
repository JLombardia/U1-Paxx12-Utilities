# Paxx12 Utilities

Companion applications for a Snapmaker U1 running Paxx12 mUlt1ACE firmware, a BIQU Panda Breath device running DragonBreath firmware, and the PrintTag NFC web tool.

## Folders

- `Windows/` — the self-extracting Windows installer.
- `Android/` — the batch installer APK, **Aplicaciones Paxx**.
- `screenshots/` — captures of the available web interfaces and app icons.

## Windows

Run `Windows/Paxx12-Instalador.exe`. It asks for two different IPv4 addresses: one for the Snapmaker U1 and one for the BIQU Panda Breath. It installs the six U1 applications, Panda Breath, and PrintTag under `C:\Program Files\Paxx12`, with shortcuts grouped in the Start menu under Paxx12. The Panda Breath address can later be changed from its app.

Requirements: Windows x64 and Microsoft Edge WebView2 Runtime.

## Android

Install `Android/Aplicaciones Paxx.apk` once and open it. Enter separate IPv4 addresses for the Snapmaker U1 and BIQU Panda Breath, allow app installs from this source in Android Settings when prompted, then tap **Install all apps**. The APK contains the eight signed app packages and submits them together in a single batch to Android's package installer. Android will ask you to approve the batch. This requires Android 10 (API 29) or newer.

After the batch is approved, the eight apps appear separately in the launcher, preconfigured with the addresses entered in Aplicaciones Paxx. Each app can change its saved address later. PrintTag opens `https://printtag-web.pages.dev/` in Chrome for NFC. Web NFC requires a supported Android browser and a secure HTTPS page.

## Available tools

| Tool | What it opens |
| --- | --- |
| mUl1ACE | Snapmaker U1 MultiACE (`/multiace/`) |
| fluidd | Snapmaker U1 Fluidd (`/`) |
| Configuracion Paxx12 | Firmware configuration (`/firmware-config`) |
| Pantalla Remota | Remote touchscreen (`/screen`) |
| Cámara Snapmaker | WebRTC camera (`/webcam/webrtc`) |
| Filament | Filament manager (`/filament`) |
| Panda Breath | BIQU Panda Breath with DragonBreath firmware (`http://<device-ip>/`) |
| PrintTag | Secure PrintTag web app (HTTPS) |

## Screenshots

The website screenshots were captured from the configured Snapmaker U1 and PrintTag. Local printer network identifiers in the firmware configuration capture and the device name in the MultiACE capture have been obscured. Panda Breath could not be captured because its IP was not provided; its icon is included instead.

| Tool | Image |
| --- | --- |
| mUl1ACE | ![mUl1ACE](screenshots/mUl1ACE.png) |
| fluidd | ![Fluidd](screenshots/Fluidd.png) |
| Configuracion Paxx12 | ![Firmware configuration](screenshots/Configuracion-Paxx12.png) |
| Pantalla Remota | ![Remote screen](screenshots/Pantalla-Remota.png) |
| Cámara Snapmaker | ![Camera](screenshots/Camara-Snapmaker.png) |
| Filament | ![Filament](screenshots/Filament.png) |
| Panda Breath | ![Panda Breath icon](screenshots/Icon-Panda-Breath.png) |
| PrintTag | ![PrintTag](screenshots/PrintTag.png) |

## References

- [DragonBreath firmware project](https://github.com/plastikman/DragonBreath)
- [PrintTag Web](https://printtag-web.pages.dev/)
- [Chrome Web NFC documentation](https://developer.chrome.com/docs/capabilities/nfc/)
