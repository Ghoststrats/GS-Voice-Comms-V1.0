# GS Voice Comms — V1.0

**Standalone local-network voice communications for Windows.**

GS Voice Comms is a GhostStrats push-to-talk application for everyday voice communication between computers and mobile devices on the same trusted local network. It features a purple-and-black interface, custom radio icon and a simplified hosting and joining experience.

## Features

- Windows desktop and Start menu shortcuts, per-user installer and uninstall support.
- Host or join a local voice room; up to eight sessions.
- QR invitations and automatic joining, with optional room-code protection.
- Mobile-friendly interface and graphical hold-to-talk control.
- Local ready beep, participant roster and orange speaking indicators.
- One-second buffered audio to reduce playback stuttering.
- Desktop microphone selection, speaker volume and mute controls.
- Saved channel profiles and temporary sent/received activity history.
- No separate console window; no permanently saved voice recordings.

## Installation

1. Run `GS-Voice-Comms-V1.0-Setup.exe` from the official release.
2. Confirm installation and open GS Voice Comms using its desktop or Start menu shortcut.

The default installation directory is `%LOCALAPPDATA%\Programs\GhostStrats\GS Voice Comms`. The installer is unsigned. Windows may show a publisher warning; do not disable security software. Administrator access is not required by setup.

## Usage

Choose Host or Join in the application. Mobile participants can use the current QR invitation on the same trusted network. Browser microphone permission and trust of the host's temporary HTTPS certificate are required. See `START-HERE.txt` for the original application guidance and limitations.

Use **Exit application** to stop the background server. Closing the window alone does not guarantee shutdown.

## Privacy and limitations

Audio is relayed in memory. TLS protects audio in transit, but the application is not end-to-end encrypted. Open rooms can be joined by anyone who can reach the host on the private network. Use only on trusted networks; do not expose the service publicly or rely on it for emergency communications. Saved channel names and addresses persist in the browser profile, not room codes. Optional troubleshooting retains only the latest clips temporarily in RAM. No text chat, GPS, mapping or file sharing is included.

## Source code

The source archive contains the exact Go application source, HTML/CSS/JavaScript interface, artwork, Windows icon resources, automated tests, third-party notices, and installer source from the V1.0 release. The installer embeds the original working executable and icon as its payload. The application uses Microsoft Edge app mode when available (default browser fallback), not a fully native Windows audio engine. The installer uses Windows PowerShell and WScript.Shell for shortcuts and registration.

The app and installer are separate Go modules. The original build instructions are in `START-HERE.txt`. Go 1.23.2 was used for the release; a maintained Go compiler is recommended for future redistribution. Third-party notices are included in `app-source/THIRD-PARTY.txt`. No new project license is asserted by this README.

## Release notes — V1.0

Official standalone release packaging of the working V1.15 Desktop application. The original application executable is unchanged; the in-app header therefore still displays V1.15 Desktop. The release adds a per-user Windows installer, custom desktop and Start menu shortcuts, Installed Apps registration, and uninstall support.

The working desktop build was confirmed by the user. Windows compilation and archive integrity were verified during release packaging; actual installation and uninstall behavior have not been independently tested here. The installer and application are unsigned. Uninstallation removes application files and shortcuts, but browser-managed saved channels and permissions remain; a temporary cleanup helper may remain in Windows Temp.

**GhostStrats — GS Voice Comms**
