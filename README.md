<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.78-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.20-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.20)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.13-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.13)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.78)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.78` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.20` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.13` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.11` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |
| **BlackEye Daemon** | `blackeye-daemon-v0.1.5` | Win x64 / Linux x64 | [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json) |

> [!NOTE]
> **Windows SmartScreen Notice:** Because Novium is a free, non-commercial open-source project without a commercial EV code-signing certificate (§§ 106–112 BGB), Windows SmartScreen may prompt on unsigned `.exe` installers. Click **"More info"** → **"Run anyway"** to proceed.

---

## Latest Release: Novium Horizon v0.3.78

- **Release Page:** [Novium Horizon v0.3.78](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.78)
- **Published:** `2026-12-01`
- **Updater Feed:** [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml)
- **Installer SHA-512:** `LOkG873Jj+RTnaAxq+qCNvrOhRrM+XSzAF4tW3pCQHqnLN8WZXoNOpTFRsSR2DMcL41WhkK/lWBmC9ovheKnxw==`

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Horizon-Setup-0.3.78.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.78/Novium-Horizon-Setup-0.3.78.exe) | 81.0 MB | `0214337a14753e3f32eeda5ec54235bad33134a4a9393e0fb73efcdbb2b81081` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Horizon-Setup-0.3.78.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/v0.3.78/Novium-Horizon-Setup-0.3.78.exe.blockmap) | 86.5 KB | `51c5e5c738c21ff4055e129b76ce1bc3d9f32e196caf4fe02a61cfb748947fcc` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/v0.3.78/latest.yml) | 359 B | `12ef710d7ac66119c4f56e8588865a7743d8c1fe182f5bc867517ad3aed6de23` |

### Release Notes (v0.3.78)

### What's New in Horizon v0.3.78
- **UI & Motion Unslop Pass:** Removed neon glows, decorative `animate-bounce` / `animate-pulse` loops, shouty uppercase labels, and stray borders for a calm, borderless matte obsidian interface.
- **Sidebar & Companion Fixes:** Fixed the missing Horizon icon in the sidebar Companion apps list, aligned active nav pills, and refined AirPlay 2 status pills and proportions.

---

## Latest Release: Novium Pulsar (`pulsar-v0.1.20`)

- **Release Page:** [Novium Pulsar v0.1.20](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.20)
- **Published:** `2026-12-02`
- **Updater Feed:** [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Pulsar-Setup-0.1.20.exe](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.20/Novium-Pulsar-Setup-0.1.20.exe) | 98.4 MB | `b613e5db0b1fc9b6df5a4863b6dee585b63195ba5cef1ecd4dd36ac204a9ad45` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Pulsar-Setup-0.1.20.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.20/Novium-Pulsar-Setup-0.1.20.exe.blockmap) | 105.5 KB | `de241efe61848da3915822a68c1f918312faed332434ac48722b1b516bf97d48` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.20/latest.yml) | 358 B | `4437c6558a0ab02ff1067e547bc6ebdff2e15d28a4c95f36f738e18fbecb81a9` |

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
| [v0.3.78](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.78) | 2026-12-01 | [Novium-Horizon-Setup-0.3.78.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.78/Novium-Horizon-Setup-0.3.78.exe) (81.0 MB) |
| [v0.3.77](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.77) | 2026-12-01 | [Novium-Horizon-Setup-0.3.77.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.77/Novium-Horizon-Setup-0.3.77.exe) (81.0 MB) |
| [v0.3.76](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.76) | 2026-12-01 | [Novium-Horizon-Setup-0.3.76.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.76/Novium-Horizon-Setup-0.3.76.exe) (81.0 MB) |
| [v0.3.75](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.75) | 2026-11-29 | [Novium-Horizon-Setup-0.3.75.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.75/Novium-Horizon-Setup-0.3.75.exe) (81.0 MB) |
| [v0.3.74](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.74) | 2026-11-29 | [Novium-Horizon-Setup-0.3.74.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.74/Novium-Horizon-Setup-0.3.74.exe) (81.0 MB) |

Full archive: [`novaozone187/novium-releases/releases`](https://github.com/novaozone187/novium-releases/releases)

---

## Verify Integrity (PowerShell)

```powershell
Get-FileHash -Path "Novium-Horizon-Setup-0.3.78.exe" -Algorithm SHA256
```
