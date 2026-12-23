<div align="center">
  <img src="assets/banner.svg" alt="Better Nebula - Cloud gaming with fewer bugs and more control" width="100%">
</div>

<div align="center">

**An unofficial community project with modified Nebula Cloud Gaming clients for Android and Windows.**

[![Latest release](https://img.shields.io/github/v/release/Nerdiolar/Better-Nebula?style=for-the-badge&color=7C3AED&labelColor=1E1033&label=Release)](https://github.com/Nerdiolar/Better-Nebula/releases)
[![Android](https://img.shields.io/badge/Android-APK-7C3AED?style=for-the-badge&logo=android&logoColor=white&labelColor=1E1033)](https://github.com/Nerdiolar/Better-Nebula/releases/latest)
[![Windows](https://img.shields.io/badge/Windows-Client-7C3AED?style=for-the-badge&labelColor=1E1033)](https://github.com/Nerdiolar/Better-Nebula/releases/latest)
[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=1E1033)](https://discord.gg/JyGc2SRB2V)

</div>

> [!IMPORTANT]
> **Better Nebula is not an official Nebula Technologies product** and is not
> affiliated with or endorsed by Nebula Technologies. Use it at your own risk.
> Nebula and related names are trademarks of their respective owners.

---

## Downloads

**Current release: Beta 1.5.5 (v2)** · [View release notes and all assets](https://github.com/Nerdiolar/Better-Nebula/releases/tag/1.5.5-v2)

| Platform | Asset | Description |
|:--|:--|:--|
| **Android** | [`Better-Nebula-1.5.5-v2.apk`](https://github.com/Nerdiolar/Better-Nebula/releases/download/1.5.5-v2/Better-Nebula-1.5.5-v2.apk) | Modified Android client |
| **Windows** | [`Better-Nebula-PC-1.5.3-V2-Setup.exe`](https://github.com/Nerdiolar/Better-Nebula/releases/download/1.5.5-v2/Better-Nebula-PC-1.5.3-V2-Setup.exe) | Standalone test client; opens without the selector |

> [!WARNING]
> Download only from the repository's **Releases** page. Do not download or
> install files from unverified mirrors.

---

## Installation

### Android

1. Download `Better-Nebula-1.5.5-v2.apk` from the
   [current release](https://github.com/Nerdiolar/Better-Nebula/releases/tag/1.5.5-v2).
2. Open the APK on your Android device.
3. If prompted, allow your browser or file manager to install apps from that
   source.
4. Review the Android installation prompt and continue only if you trust the
   file.

> [!NOTE]
> The modified APK is not an official Play Store update and may have a different
> signature or application identity from the official app. Android may therefore
> refuse to install it over an existing copy. Check that you can sign in again
> before removing an existing app.

### Windows (no selector)

1. Download `Better-Nebula-PC-1.5.3-V2-Setup.exe` from the
   [current release](https://github.com/Nerdiolar/Better-Nebula/releases/tag/1.5.5-v2).
2. Run the installer and choose an installation folder.
3. Open **Start Menu → Better Nebula - Test Direct → Open Better Nebula (No Selector)**.
4. Sign in if requested.

This installer contains the complete test client, installs it in a separate
folder, and does **not** replace the existing Nebula installation. It launches
the client directly without the resolution selector.

The test client can share the Nebula settings and login already stored on the
same Windows account. Those personal settings and credentials are not included
in the installer.

To remove the test copy, use **Start Menu → Better Nebula - Test Direct →
Uninstall** or remove **Better Nebula - Test Direct** from Windows Installed
apps. The uninstaller removes the separate test installation, not the original
Nebula client.

> [!WARNING]
> The community Windows installer is not digitally signed. Windows SmartScreen
> may show a warning. Verify that you downloaded it from the release linked
> above; do not disable security software or add broad antivirus exclusions.

---

## Resolution and Frame Rate

The client provides options up to **2K/1440p**, **4K/2160p**, and **120 FPS**
where supported. To use a high-resolution or high-frame-rate mode, the
streaming server, game, client device, video decoder, display, and network all
need to support it.

If the stream stutters, try a lower mode such as 1080p at 60 FPS and check
whether the network connection is stable. Higher settings may increase
bandwidth use and decoding load.

---

## Troubleshooting

<details>
<summary><strong>Streaming or RTSP handshake errors</strong></summary>

A successful network-port test does not necessarily mean the streaming session
has completed its RTSP negotiation. The problem may be in the client, network,
or streaming server. Restart the client and try again; if the issue continues,
contact the Nebula service provider with the error and the approximate time of
the attempt.

Do not open router ports automatically. For cloud streaming, required ports
and routing are generally controlled by the service infrastructure; port
forwarding on the client router may not help.

</details>

<details>
<summary><strong>Touch controls or controller detection</strong></summary>

Reconnect the controller and restart the streaming session. If using a
Bluetooth controller, check that Android reports it as connected before
launching the stream. Touch and mouse-control behavior may differ by device.

</details>

<details>
<summary><strong>Windows installer or launch problems</strong></summary>

Close any running Better Nebula test client before updating or uninstalling.
If Windows reports a missing file, download the installer again from the
official repository Releases page.

</details>

---

## Community

Questions, feedback, and bug reports are welcome on the
[Better Nebula Discord server](https://discord.gg/JyGc2SRB2V).

## Privacy and Safe Bug Reports

- The release installer does not contain your personal Nebula profile or
  account credentials.
- The Windows test client may use the existing local Nebula profile, so its
  settings and sign-in state can be shared with the original installation.
- **Do not publish** `Nebula.ini`, session files, authentication tokens, private
  keys, or unreviewed logs. They may contain credentials or other private
  information.
- When reporting a problem, include the release version, device/OS, selected
  resolution and FPS, and the exact error text. Redact personal information
  from screenshots and logs first.

---

<div align="center">
  <sub>Better Nebula is an unofficial community project, not affiliated with Nebula Technologies.</sub>
</div>
