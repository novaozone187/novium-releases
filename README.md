<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.75-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.17-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.17)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.10-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.10)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.75)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.75` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.17` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.10` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.7` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |
| **BlackEye Daemon** | `blackeye-daemon-v0.1.5` | Win x64 / Linux x64 | [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json) |

> [!NOTE]
> **Windows SmartScreen Notice:** Because Novium is a free, non-commercial open-source project without a commercial EV code-signing certificate (§§ 106–112 BGB), Windows SmartScreen may prompt on unsigned `.exe` installers. Click **"More info"** → **"Run anyway"** to proceed.

---

## Latest Release: Novium Horizon v0.3.75

- **Release Page:** [Novium Horizon v0.3.75](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.75)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml)
- **Installer SHA-512:** `SXVPYeYlGydHRS2lei4xufySeE+OyGx/8C1qb4jRoCTrAfop4Kq8yBAV9VKyKtrajEdDLT3DmLzyDmyR5qqSEg==`

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Horizon-Setup-0.3.75.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.75/Novium-Horizon-Setup-0.3.75.exe) | 81.0 MB | `e1b781ffa24b194d5e12ea6ade871d712c0b1f1775f9c223a9b64ddc89311c68` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Horizon-Setup-0.3.75.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/v0.3.75/Novium-Horizon-Setup-0.3.75.exe.blockmap) | 86.6 KB | `9fe4f48cfcd7fce91567f734f9060dae1e698a825733b5d0b30b8c727d1a5a07` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/v0.3.75/latest.yml) | 359 B | `163e8486a76cb167fda0083b0cd7f18f10728ee8e1f51ab9b8e9f035314a414b` |

### Release Notes (v0.3.75)

### Improvements
- Always-on background daemons: when Horizon launches on Windows, it automatically starts any installed Pulsar background daemon silently (--hidden) alongside embedded BlackEye (:48205), keeping both local daemons ready without manual startup.
- Ships updated bundled BlackEye Daemon v0.1.4 device probing capabilities.

---

## Latest Release: Novium Pulsar (`pulsar-v0.1.17`)

- **Release Page:** [Novium Pulsar v0.1.17](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.17)
- **Published:** `2026-11-30`
- **Updater Feed:** [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Pulsar-Setup-0.1.17.exe](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.17/Novium-Pulsar-Setup-0.1.17.exe) | 98.3 MB | `591d3a84318a33ac4c6ad47cd06211cdc23f3924b7aad51daec5d7d73c655fc6` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Pulsar-Setup-0.1.17.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.17/Novium-Pulsar-Setup-0.1.17.exe.blockmap) | 104.2 KB | `1abbdebc5c79e1ec70e6534933402b9c0d9afbe3ca55265de17544a67388a812` |
| Auto-Updater | Electron Updater Feed | [pulsar.yml](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.17/pulsar.yml) | 358 B | `7f010b370c43b5174f8ec4b1798ae11f3de36344d0bd85023df71fd448d87265` |

---

## Latest Release: Novium BlackEye (`blackeye-v0.1.10`)

- **Release Page:** [Novium BlackEye v0.1.10](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.10)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-BlackEye-Setup-0.1.10.exe](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.10/Novium-BlackEye-Setup-0.1.10.exe) | 80.8 MB | `e24d437f140f070082a88b8b6040df6cbd7a6a2531b552239f25c9c13e20edb3` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-BlackEye-Setup-0.1.10.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.10/Novium-BlackEye-Setup-0.1.10.exe.blockmap) | 86.1 KB | `cb839bc825c8b20dc5ee2040e9b216d5552e2a978829d668133341287d53ecb3` |
| Auto-Updater | Electron Updater Feed | [blackeye.yml](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.10/blackeye.yml) | 361 B | `bedd3770858e6a11cf9e99c2cc036f6abc7f7315dd6edad045a3285273746b49` |

---

## Daemon Feed: pulsar-daemon (`pulsar-daemon-v0.1.7`)

- **Release Page:** [Novium Pulsar Daemon v0.1.7](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-daemon-v0.1.7)
- **Published:** `2026-11-30`
- **Daemon Feed:** [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json)

| Platform | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| `win32-x64` | Daemon Bundle | [pulsar-daemon-0.1.7-win32-x64.zip](https://github.com/novaozone187/novium-releases/releases/download/pulsar-daemon-v0.1.7/pulsar-daemon-0.1.7-win32-x64.zip) | 5.0 MB | `684739a97934c083343321102f447f068065ec478b80be9d9abb7a9b0413583a` |
| `linux-x64` | Daemon Bundle | [pulsar-daemon-0.1.7-linux-x64.tar.gz](https://github.com/novaozone187/novium-releases/releases/download/pulsar-daemon-v0.1.7/pulsar-daemon-0.1.7-linux-x64.tar.gz) | 4.9 MB | `ede2dc2024f160516b952855678adf57aef524493c02a659dcaf74b85b1de86e` |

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
| [v0.3.75](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.75) | 2026-11-29 | [Novium-Horizon-Setup-0.3.75.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.75/Novium-Horizon-Setup-0.3.75.exe) (81.0 MB) |
| [v0.3.74](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.74) | 2026-11-29 | [Novium-Horizon-Setup-0.3.74.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.74/Novium-Horizon-Setup-0.3.74.exe) (81.0 MB) |
| [v0.3.73](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.73) | 2026-11-29 | [Novium-Horizon-Setup-0.3.73.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.73/Novium-Horizon-Setup-0.3.73.exe) (81.0 MB) |
| [v0.3.72](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.72) | 2026-11-29 | [Novium-Horizon-Setup-0.3.72.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.72/Novium-Horizon-Setup-0.3.72.exe) (81.0 MB) |
| [v0.3.71](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.71) | 2026-11-29 | [Novium-Horizon-Setup-0.3.71.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.71/Novium-Horizon-Setup-0.3.71.exe) (81.0 MB) |

Full archive: [`novaozone187/novium-releases/releases`](https://github.com/novaozone187/novium-releases/releases)

---

## Verify Integrity (PowerShell)

```powershell
Get-FileHash -Path "Novium-Horizon-Setup-0.3.75.exe" -Algorithm SHA256
```
