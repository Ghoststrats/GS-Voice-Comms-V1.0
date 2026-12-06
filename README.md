# GS Voice Comms — V1.0

**Standalone local-network voice communications for Windows.**

GS Voice Comms is a GhostStrats push-to-talk application for everyday voice communication between computers and mobile devices on the same trusted local network.

Featuring a cinematic purple-and-black interface, custom radio artwork, and a simplified hosting and joining experience.

## Key Features

- Standalone Windows desktop application.
- Push-to-talk voice communication.
- Host or join local voice channels.
- QR-code invitations and automatic joining.
- Optional private room protection.
- Support for up to eight connected sessions.
- Mobile-friendly interface.
- Connected participant list.
- Orange speaking indicators.
- Audible push-to-talk ready tone.
- One-second buffered audio to reduce stuttering.
- Microphone selection.
- Speaker volume and mute controls.
- Saved voice channels.
- Temporary session activity logs.
- No permanently saved voice recordings.
- No separate console window.
- Custom GhostStrats radio icon.

## Installation

1. Download `GS-Voice-Comms-V1.0-Setup.exe` from the Releases section.
2. Run the installer.
3. Complete the installation.
4. Launch GS Voice Comms using the desktop or Start menu shortcut.

Administrator access is not required. The installer is unsigned, so Windows may display a publisher warning.

## Hosting and Joining

GS Voice Comms supports communication between computers and mobile devices connected to the same trusted local network.

Mobile participants can join using the host's QR invitation. Trusted HTTPS certificates and browser microphone permissions are required on mobile devices.

Optional room-code protection is available for hosts who want additional access control.

## Privacy

GS Voice Comms is designed without permanent voice-recording storage.

- Audio is processed and relayed in memory.
- Temporary session activity is not permanently archived.
- No external cloud communication service is required.
- Room codes are not permanently saved.
- No GPS tracking, mapping, text messaging or file sharing.

TLS protects audio in transit. GS Voice Comms is not currently end-to-end encrypted. Open rooms can be joined by anyone who can reach the host on the local network.

## Technology

GS Voice Comms is built using:

- Go
- JavaScript
- HTML5
- CSS
- Web Audio API
- HTTPS
- Microsoft Edge app mode
- Windows installer integration

The application uses browser-based audio processing within an app-style desktop window rather than a fully native Windows audio engine.

## System Requirements

- Windows 64-bit operating system.
- Working microphone and speakers.
- Compatible web browser for mobile access.
- Trusted local network connection.

## Source Code

The complete source code includes:

- Application engine.
- Voice processing components.
- Hosting and connection components.
- User interface.
- Original GhostStrats artwork.
- Custom Windows icon resources.
- Windows installer source.
- Automated tests.
- Build instructions.
- Third-party notices.

## What's New in V1.0?

The official standalone release of GS Voice Comms introduces:

- Dedicated Windows installer.
- Desktop and Start menu shortcuts.
- Windows Installed Apps integration.
- Uninstallation support.
- Custom application icon.
- Preservation of the working desktop interface and audio engine.

This release is based on the previously tested V1.15 Desktop development build. The internal application header may still display that development version.

## Known Limitations

Mobile browser permissions and certificate requirements still apply.

Use the Exit Application button to ensure the background server shuts down properly.

The installer and executable are currently unsigned. Physical installation and uninstallation testing have not been independently verified.

## Disclaimer

GS Voice Comms is intended for everyday communication on trusted local networks.

Do not expose the application directly to the public internet or rely on it as your sole means of emergency communication.

---

**Developed by GhostStrats**

**GS Voice Comms — V1.0**

*Safety Is an Illusion.*
