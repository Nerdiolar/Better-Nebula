<div align="center">
  <img src="assets/banner.svg" alt="Better Nebula - A more polished cloud gaming experience" width="100%">
</div>

<div align="center">

**An unofficial community project with Nebula Cloud Gaming clients for Windows and Android, built for a better experience.**

[![Windows 9.4.0](https://img.shields.io/badge/Windows-9.4.0-7C3AED?style=for-the-badge&labelColor=1E1033)](#downloads)
[![Android 0.31.0](https://img.shields.io/badge/Android-0.31.0-7C3AED?style=for-the-badge&logo=android&logoColor=white&labelColor=1E1033)](#downloads)
[![Release soon](https://img.shields.io/badge/Release-coming%20soon-A855F7?style=for-the-badge&labelColor=1E1033)](#downloads)
[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=1E1033)](https://discord.gg/JyGc2SRB2V)

</div>

> [!IMPORTANT]
> **Better Nebula is not an official Nebula Technologies product** and is not
> affiliated with or endorsed by Nebula Technologies. Use it at your own risk.
> Nebula and related names are trademarks of their respective owners.

---

## What's new in 9.4.0 / 0.31.0

The next update brings the Windows and Android clients to the same feature
level. **It is in preparation and no release has been published for it yet.**

- **Windows and Android in sync.** Both clients now follow the same rules for
  sign-in, queue, pairing, session handling, catalog, cloud saves and local
  storage.
- **A queue that does not give up.** The fixed 5-minute cutoff is gone. Waiting
  continues until you cancel, switch games, sign out or close the app. Position,
  ETA, tier, GPU/CPU and region are shown when Nebula returns them, transient
  network errors are retried with backoff, and leaving the queue cancels your
  spot.
- **Session heartbeat and recovery.** Clients report the session as active or
  inactive, send a heartbeat every 60 seconds, separate authentication failures
  from network hiccups, and renew the login with saved credentials without
  replacing another device automatically. If the account is active somewhere
  else, the app asks for explicit confirmation first. Stream endings record the
  exact reason.
- **More reliable pairing.** Pairing is more resilient, with automatic retries
  and a fresh PIN when an attempt fails.
- **Stronger credential protection.** Windows and Android now protect saved
  credentials with the operating system's secure storage and migrate data from
  older versions automatically. Replacement consent is no longer persisted, and
  secrets are removed from logs and diagnostics.
- **Complete catalog in both clients.** Windows now ships its game catalog with
  the app (with fallbacks to local Nebula data) and combines it with Nebula's
  live app list, just like Android. If the live list is unavailable, the local
  catalog is used with a visible warning.
- **Cloud saves on Android too.** Android now matches Windows with cloud save
  listing, revisions, restore and delete, always asking for confirmation before
  restoring or deleting.
- **Built-in update checker.** Settings can check this repository's public
  GitHub Releases feed for a newer build on the same version line and shows its
  name, changelog and a button to open the release. It never downloads or
  installs anything automatically.
- **Translations and auto translate.** Windows supports Português (Brasil) and
  English, with the language picker limited to fully translated languages.
  Android offers system language, Português, English and Español, and now
  reports the auto translate preference when a stream starts.
- **Moonlight-based streaming stays intact.** Stream quality options, existing
  configuration files and the direct game launch flow keep working as before.

> [!NOTE]
> Reconnecting a dropped video stream is still not automatic; when a stream
> ends, the client reports why.

---

## Downloads

> [!NOTE]
> **Windows 9.4.0 and Android 0.31.0 have not been published yet.** This page
> describes the update ahead of its release. Builds will be added to the
> [Releases](https://github.com/Nerdiolar/Better-Nebula/releases) page when ready.

| Platform | Upcoming version | Status |
|:--|:--|:--|
| **Windows** | 9.4.0, standalone x64 | Release pending |
| **Android** | 0.31.0, arm64-v8a and armeabi-v7a APKs | Release pending |

The last public release is from the older 1.5.x line:
[Beta 1.5.5 (v2)](https://github.com/Nerdiolar/Better-Nebula/releases/tag/1.5.5-v2).
It does **not** include the updates listed above.

> [!WARNING]
> Download only from the repository's **Releases** page. Do not download or
> install files from unverified mirrors.

---

## Clients at a glance

| | Windows 9.4.0 | Android 0.31.0 |
|:--|:--|:--|
| **Distribution** | Self-contained x64 build with `moonlight/` and `catalog/` folders | Separate APKs for arm64-v8a and armeabi-v7a |
| **Interface** | WinForms app with Desktop and Console modes | Native Android activities with Desktop and Console layouts |
| **Streaming** | Bundled Moonlight-Qt 6.2 with the stream embedded in the app window | Moonlight Android 12.2 fork; direct game launch without the app list screen |
| **Account** | Nebula email/password, device name, conflict confirmation; can import data from the official Windows client | Nebula email/password, device name, replace-other-device confirmation |
| **Queue** | Live queue details while available | Same |
| **Catalog** | Bundled catalog combined with Nebula's live app list | Bundled catalog combined with Nebula's live app list |
| **Cloud saves** | List, revisions, restore, delete | Same |
| **Saved credentials** | Protected by Windows secure storage | Protected by Android secure storage |
| **Updates** | In-app check against GitHub Releases | Same |

Both clients also include search, favorites, recents, game covers with cache,
stream settings that mirror Moonlight, connection diagnostics, an optional
WireGuard `.conf` export (no embedded tunnel), log output and a Discord
community.

---

## Installation

> [!NOTE]
> The steps below apply to the 9.4.0 and 0.31.0 builds once they are published.
> Until then, use the [last public release](https://github.com/Nerdiolar/Better-Nebula/releases/tag/1.5.5-v2).

### Windows

1. Download the Windows build from the Releases page and extract the **entire**
   folder. Keep `moonlight/` and `catalog/` next to `nebula-client.exe`.
2. Run `nebula-client.exe` and sign in with your Nebula account.
3. If you already use the official Nebula client on the same Windows account,
   Better Nebula can import its local settings and login.

Settings, logs and the session file are stored in
`%APPDATA%\NebulaExternalClient`, not next to the executable. To update, close
the app and extract the new build over the folder, keeping your existing
`moonlight/` folder if you changed stream options there.

### Android

1. Download the APK that matches your device: `arm64-v8a` for most phones and
   `armeabi-v7a` for 32-bit devices.
2. Open the APK and, if prompted, allow your browser or file manager to install
   apps from that source.
3. Review the Android installation prompt and continue only if you trust the
   file.

> [!NOTE]
> The APK is not an official Play Store update and is not signed by Nebula
> Technologies. Android may refuse to install it over an existing official app.
> Check that you can sign in again before removing an existing copy. Builds on
> the 0.3x line keep the same package and signature so 0.31.0 can be installed
> over 0.30.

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
<summary><strong>Queue, session or account conflicts</strong></summary>

The queue no longer expires after a fixed time. If your position does not
change for a long time, check your connection and the server status shown in
the app; transient network failures are retried automatically. Canceling or
switching games leaves the queue and frees your spot.

If the app asks whether to disconnect another device, your account is signed in
somewhere else. Only confirm if you want to end that other session. Automatic
renewal never replaces another device on its own.

</details>

<details>
<summary><strong>Streaming or connection handshake errors</strong></summary>

A successful network test does not necessarily mean the streaming session has
finished starting. The problem may be in the client, network, or streaming
server. Restart the client and try again; if the issue continues, contact the
Nebula service provider with the error and the exact time of the attempt. The
app records why a stream ended, which helps diagnostics.

Do not open router ports automatically. For cloud streaming, required network
settings are generally controlled by the service; changing your router
configuration on your own may not help.

</details>

<details>
<summary><strong>Touch controls or controller detection</strong></summary>

Reconnect the controller and restart the streaming session. If using a
Bluetooth controller, check that Android reports it as connected before
launching the stream. Touch and mouse-control behavior may differ by device.

</details>

<details>
<summary><strong>Windows launch or update problems</strong></summary>

Close any running Better Nebula client before extracting an update or replacing
files. If Windows reports a missing file, extract the whole archive again
instead of copying only the executable, and keep `moonlight/` and `catalog/`
together with `nebula-client.exe`. If the app's update checker says a new
version exists, open the release link it shows and install it manually.

</details>

---

## Privacy and Security

- Release builds do not contain your Nebula profile, email, password or session
  token. Credentials stay on your device, protected by the operating system's
  secure storage, and data from older versions is migrated automatically.
- Use a trusted network while streaming. The optional WireGuard `.conf` export
  can be used with an external WireGuard client if you want an encrypted tunnel.
- The update checker only reads public release metadata from this repository's
  GitHub Releases page. It does not send account data and never downloads or
  installs updates by itself.
- **Do not publish** app configuration files, session files, credential files,
  authentication tokens, private keys, or unreviewed logs. They may contain
  credentials or other private information.
- When reporting a problem, include the release version, device/OS, selected
  resolution and FPS, and the exact error text. Redact personal information
  from screenshots and logs first.

---

## Under the hood

The Windows client is a C# / .NET 8 WinForms application with a bundled
Moonlight-Qt 6.2 runtime. The Android client is a fork of Moonlight Android 12.2
with a Kotlin layer for login, queue, catalog, covers and settings, plus native
cores for arm64-v8a and armeabi-v7a. The two clients share no code.

## Community

Questions, feedback, and bug reports are welcome on the
[Better Nebula Discord server](https://discord.gg/JyGc2SRB2V).

---

<div align="center">
  <sub>Better Nebula is an unofficial community project, not affiliated with Nebula Technologies.</sub>
</div>
