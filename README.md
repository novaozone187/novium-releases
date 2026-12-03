<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.79-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.21-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.21)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.13-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.13)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.79)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.79` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.21` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.13` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.11` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |
| **BlackEye Daemon** | `blackeye-daemon-v0.1.5` | Win x64 / Linux x64 | [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json) |

> [!NOTE]
> **Windows SmartScreen Notice:** Because Novium is a free, non-commercial open-source project without a commercial EV code-signing certificate (§§ 106–112 BGB), Windows SmartScreen may prompt on unsigned `.exe` installers. Click **"More info"** → **"Run anyway"** to proceed.

---

## Latest Release: Novium Horizon v0.3.79

- **Release Page:** [Novium Horizon v0.3.79](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.79)
- **Published:** `2026-12-03`
- **Updater Feed:** [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml)
- **Installer SHA-512:** `jhUi5YgnA8auPAuSREc3MTWQ7zNQGq/bZW9qxmcSK+oGQDTW9En3qEB2HKpZSu882D46swMDOm9OVJ0L6J/N7g==`

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Horizon-Setup-0.3.79.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.79/Novium-Horizon-Setup-0.3.79.exe) | 82.2 MB | `b02a95bda2711d5618951ad39dbd263e2b92297e62c779daa4e55a379fff83a6` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Horizon-Setup-0.3.79.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/v0.3.79/Novium-Horizon-Setup-0.3.79.exe.blockmap) | 87.6 KB | `0dab8924c6d4aef3df383400814752906258242639805618322d64fcc6a65510` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/v0.3.79/latest.yml) | 359 B | `edf604b0e33a42d55cebbcb50c339ee320b5cef3461f3b7926bab2a1c1981aa7` |

### Release Notes (v0.3.79)

### What's New in Horizon v0.3.79
- **Dynamic Capsule Overhaul:** Rebuilt capsule actions, expanded deck controls, and pointer hit-testing (`useIslandHitTest`) for reliable hover, click, and drag interactions.
- **Capsule Notifications, Queue Physics & Side Bubble:** Upgraded notification queue with dwell physics, alert monitoring, and refined Side Bubble transitions.
- **Native Media Helper Update:** Recompiled `novium-media.exe` to automatically mute the endpoint when volume reaches 0%.
- **Novium Design System v2:** Adopted shared `@novium/ui` 8-state tactile controls, spring motion primitives, sidebar polish, and unified Companion installer modal.

---

## Latest Release: Novium Pulsar (`pulsar-v0.1.21`)

- **Release Page:** [Novium Pulsar v0.1.21](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.21)
- **Published:** `2026-12-03`
- **Updater Feed:** [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Pulsar-Setup-0.1.21.exe](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.21/Novium-Pulsar-Setup-0.1.21.exe) | 99.4 MB | `ebc0c9f6dbd97c0a39346ddf79aeb43d706b1de313423adf371484b9489acd17` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Pulsar-Setup-0.1.21.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.21/Novium-Pulsar-Setup-0.1.21.exe.blockmap) | 106.2 KB | `0f28856603761a7a7d894ea168fa6a084688f68bc6a9bbb5c0d47e2d5ddaf224` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.21/latest.yml) | 358 B | `b240bb0002d96c7ff308f81d3d7c04819b3012a38593bab21e53e9acb76e4afe` |

---

## Latest Release: Novium BlackEye (`blackeye-v0.1.13`)

- **Release Page:** [Novium BlackEye v0.1.13](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.13)
- **Published:** `2026-12-03`
- **Updater Feed:** [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-BlackEye-Setup-0.1.13.exe](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.13/Novium-BlackEye-Setup-0.1.13.exe) | 82.0 MB | `196f4fcc2d108448df94665786b6ba7770e0292c94703d326fca6dcbe995e950` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-BlackEye-Setup-0.1.13.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.13/Novium-BlackEye-Setup-0.1.13.exe.blockmap) | 87.3 KB | `3044abf946662bbe71e73406df54aedf89b76f0e35b1046ca362882d61a0e12b` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.13/latest.yml) | 361 B | `4ce1c8fa59995ea4298ea52706cf6e9e768b82c69115f768700d98c34be19c65` |

---

## Daemon Feed: pulsar-daemon (`pulsar-daemon-v0.1.11`)

- **Release Page:** [Novium Pulsar Daemon v0.1.11](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-daemon-v0.1.11)
- **Published:** `2026-12-03`
- **Daemon Feed:** [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json)

| Platform | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| `win32-x64` | Daemon Bundle | [pulsar-daemon-0.1.11-win32-x64.zip](https://github.com/novaozone187/novium-releases/releases/download/pulsar-daemon-v0.1.11/pulsar-daemon-0.1.11-win32-x64.zip) | 5.0 MB | `fb33fe6179e675c5bad83abcf6c82e0a49a91689a3c063838c42b35cb3181d02` |
| `linux-x64` | Daemon Bundle | [pulsar-daemon-0.1.11-linux-x64.tar.gz](https://github.com/novaozone187/novium-releases/releases/download/pulsar-daemon-v0.1.11/pulsar-daemon-0.1.11-linux-x64.tar.gz) | 4.9 MB | `d80a402a08d84270fd19736dae520b3bf738fb8203595cbea3585f027eec3582` |

---

## Daemon Feed: blackeye-daemon (`blackeye-daemon-v0.1.5`)

- **Release Page:** [Novium BlackEye Daemon v0.1.5](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-daemon-v0.1.5)
- **Published:** `2026-11-29`
- **Daemon Feed:** [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json)

| Platform | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| `win32-x64` | Daemon Bundle | [blackeye-daemon-0.1.5-win32-x64.zip](https://github.com/novaozone187/novium-releases/releases/download/blackeye-daemon-v0.1.5/blackeye-daemon-0.1.5-win32-x64.zip) | 5.0 MB | `90c2097e8559ecf7a5274a47b10a0298e5c562b4cdb53a8a5d1b56fcee1acff9` |
| `linux-x64` | Daemon Bundle | [blackeye-daemon-0.1.5-linux-x64.tar.gz](https://github.com/novaozone187/novium-releases/releases/download/blackeye-daemon-v0.1.5/blackeye-daemon-0.1.5-linux-x64.tar.gz) | 4.8 MB | `a5a768c110c457b566afd4acb21f0c2754c4540c57704b6d0425f173633647d2` |

---

## Recent Horizon Releases

| Tag | Published | Installer (.exe) |
|---|---|---|
| [v0.3.79](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.79) | 2026-12-03 | [Novium-Horizon-Setup-0.3.79.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.79/Novium-Horizon-Setup-0.3.79.exe) (82.2 MB) |
| [v0.3.78](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.78) | 2026-12-01 | [Novium-Horizon-Setup-0.3.78.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.78/Novium-Horizon-Setup-0.3.78.exe) (81.0 MB) |
| [v0.3.77](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.77) | 2026-12-01 | [Novium-Horizon-Setup-0.3.77.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.77/Novium-Horizon-Setup-0.3.77.exe) (81.0 MB) |
| [v0.3.76](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.76) | 2026-12-01 | [Novium-Horizon-Setup-0.3.76.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.76/Novium-Horizon-Setup-0.3.76.exe) (81.0 MB) |
| [v0.3.75](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.75) | 2026-11-29 | [Novium-Horizon-Setup-0.3.75.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.75/Novium-Horizon-Setup-0.3.75.exe) (81.0 MB) |

Full archive: [`novaozone187/novium-releases/releases`](https://github.com/novaozone187/novium-releases/releases)

---

## Verify Integrity (PowerShell)

```powershell
Get-FileHash -Path "Novium-Horizon-Setup-0.3.79.exe" -Algorithm SHA256
```
