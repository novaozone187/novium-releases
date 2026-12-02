<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.78-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.19-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.19)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.12-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.12)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.78)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.78` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.19` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.12` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.10` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |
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

## Latest Release: Novium Pulsar (`pulsar-v0.1.19`)

- **Release Page:** [Novium Pulsar v0.1.19](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.19)
- **Published:** `2026-12-01`
- **Updater Feed:** [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Pulsar-Setup-0.1.19.exe](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.19/Novium-Pulsar-Setup-0.1.19.exe) | 98.4 MB | `7b0573133593411afdb4a662eda17b0142abf413f98910489d4f07d81d089ebc` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Pulsar-Setup-0.1.19.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.19/Novium-Pulsar-Setup-0.1.19.exe.blockmap) | 104.2 KB | `e959e259cefae728589f3ddbbdf95c1c22a511e3e0fb3544bb895d7dab9c250c` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.19/latest.yml) | 358 B | `2637faa765e42e803ceb22cb766e7959db4cc65227c65880a7c07539fc3d083f` |

---

## Latest Release: Novium BlackEye (`blackeye-v0.1.12`)

- **Release Page:** [Novium BlackEye v0.1.12](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.12)
- **Published:** `2026-12-01`
- **Updater Feed:** [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-BlackEye-Setup-0.1.12.exe](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.12/Novium-BlackEye-Setup-0.1.12.exe) | 80.8 MB | `b7a4856b02550d74b76787771514bce8a0e68275a6facbaec936f1215b23631a` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-BlackEye-Setup-0.1.12.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.12/Novium-BlackEye-Setup-0.1.12.exe.blockmap) | 86.2 KB | `9028672a0f0eca69bc6f9777a651ee17b96046554e749600cf4b1c9cde3a45cb` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.12/latest.yml) | 361 B | `81d3d3150b935d768d754c80491477ce92158b96a524669f87d6e8092b970c77` |

---

## Daemon Feed: pulsar-daemon (`pulsar-daemon-v0.1.10`)

- **Release Page:** [Novium Pulsar Daemon v0.1.10](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-daemon-v0.1.10)
- **Published:** `2026-12-02`
- **Daemon Feed:** [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json)

| Platform | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| `win32-x64` | Daemon Bundle | [pulsar-daemon-0.1.10-win32-x64.zip](https://github.com/novaozone187/novium-releases/releases/download/pulsar-daemon-v0.1.10/pulsar-daemon-0.1.10-win32-x64.zip) | 5.0 MB | `1c7f2a96988d36bc5fa3da890b8bf20241828c2ba3564c1ffaed88aeca252ed9` |
| `linux-x64` | Daemon Bundle | [pulsar-daemon-0.1.10-linux-x64.tar.gz](https://github.com/novaozone187/novium-releases/releases/download/pulsar-daemon-v0.1.10/pulsar-daemon-0.1.10-linux-x64.tar.gz) | 4.9 MB | `462a7c50d360fd74b4d0fa3a6433e542ad42b2cfdbd21673ae4b3dd16ddadd9e` |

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
