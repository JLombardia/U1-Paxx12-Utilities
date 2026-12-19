# Paxx12 Utilities

Companion applications for a Snapmaker U1 running Paxx12 mUlt1ACE firmware, a BIQU Panda Breath running DragonBreath, the PrintTag NFC site, and Spoolman.

## Folders

- `Windows/` — self-extracting Windows installer for all nine desktop apps.
- `Android/` — nine independent Android APKs. Install only the apps you want.
- `screenshots/` — captures of the available web interfaces and app icons.

## Windows

Run `Windows/Paxx12-Instalador.exe`. At startup it asks for three distinct IPv4 addresses: the Snapmaker U1, the BIQU Panda Breath, and the Spoolman server. Spoolman uses port `7912`. The installer creates nine Start menu shortcuts grouped under Paxx12 and installs the apps in `C:\Program Files\Paxx12`. Each shortcut uses the app name without a Paxx12 prefix. Use **Cambiar IP** in any device app to update its address. The six U1 apps share the updated address on the next launch. Panda Breath and Spoolman each have their own address. Connection errors offer **Cambiar IP** and **Reintentar**.

Requirements: Windows x64 and Microsoft Edge WebView2 Runtime.

## Android

Install each APK separately. Launcher names use the app name without a Paxx12 prefix. The **Change IP** button is below the system bars and is also available on the connection error screen. The six Snapmaker U1 apps request the U1 IPv4 address on first launch and let you change it later. Panda Breath and Spoolman each request their own device address and also provide a way to change it later. Spoolman opens `http://<spoolman-ip>:7912/`. PrintTag opens `https://printtag-web.pages.dev/` in Chrome for NFC; Web NFC requires a supported Android browser and a secure HTTPS page.

Each Android app stores its own address. The APKs retain their previous package IDs and signing key for updates.

## Applications

| App | What it opens |
| --- | --- |
| mUl1ACE | Snapmaker U1 MultiACE (`/multiace/`) |
| fluidd | Snapmaker U1 Fluidd (`/`) |
| Configuración / Configuration | Firmware configuration (`/firmware-config`) |
| Pantalla Remota | Remote touchscreen (`/screen`) |
| Cámara Snapmaker | WebRTC camera (`/webcam/webrtc`) |
| Filament | Filament manager (`/filament`) |
| Panda Breath | BIQU Panda Breath with DragonBreath (`http://<panda-ip>/`) |
| PrintTag | Secure PrintTag web app (HTTPS) |
| Spoolman | Spool inventory manager (`http://<spoolman-ip>:7912/`) |

## Screenshots

The website screenshots were captured from the configured Snapmaker U1 and PrintTag. Local printer network identifiers in the firmware configuration capture and the device name in the MultiACE capture have been obscured. Panda Breath and Spoolman were not captured from a live server; their app icons are included instead.

| App | Image |
| --- | --- |
| mUl1ACE | ![mUl1ACE](screenshots/mUl1ACE.png) |
| fluidd | ![Fluidd](screenshots/Fluidd.png) |
| Configuración / Configuration | ![Firmware configuration](screenshots/Configuracion-Paxx12.png) |
| Pantalla Remota | ![Remote screen](screenshots/Pantalla-Remota.png) |
| Cámara Snapmaker | ![Camera](screenshots/Camara-Snapmaker.png) |
| Filament | ![Filament](screenshots/Filament.png) |
| Panda Breath | ![Panda Breath icon](screenshots/Icon-Panda-Breath.png) |
| PrintTag | ![PrintTag](screenshots/PrintTag.png) |
| Spoolman | ![Spoolman icon](screenshots/Icon-Spoolman.png) |

## References

- [DragonBreath firmware project](https://github.com/plastikman/DragonBreath)
- [Spoolman](https://github.com/Donkie/Spoolman)
- [PrintTag Web](https://printtag-web.pages.dev/)
- [Chrome Web NFC documentation](https://developer.chrome.com/docs/capabilities/nfc/)
