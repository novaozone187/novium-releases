<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.63-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.5-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.5)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.2-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.2)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.63)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.63` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.5` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.2` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.2` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |
| **BlackEye Daemon** | `blackeye-daemon-v0.1.2` | Win x64 / Linux x64 | [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json) |

> [!NOTE]
> **Windows SmartScreen Notice:** Because Novium is a free, non-commercial open-source project without a commercial EV code-signing certificate (§§ 106–112 BGB), Windows SmartScreen may prompt on unsigned `.exe` installers. Click **"More info"** → **"Run anyway"** to proceed.

---

## Latest Release: Novium Horizon v0.3.63

- **Release Page:** [Novium Horizon v0.3.63](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.63)
- **Published:** `2026-11-28`
- **Updater Feed:** [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml)
- **Installer SHA-512:** `yqCOdNXN3yP7mmHUWce/TuIy3+n+UHDQB1i1HBWANmulA73annLdXsIwNPVYqnsq2bDpencPk+FaVtEWqG10yw==`

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Horizon-Setup-0.3.63.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.63/Novium-Horizon-Setup-0.3.63.exe) | 81.0 MB | `e1df62168552bd23fd664dba2d02712a366d41b93ae8b55f1a868477dd28cd4f` |
| Windows 10/11 x64 | Compatibility Alias (.exe) | [Novium.Horizon.Setup.0.3.63.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.63/Novium.Horizon.Setup.0.3.63.exe) | 81.0 MB | `e1df62168552bd23fd664dba2d02712a366d41b93ae8b55f1a868477dd28cd4f` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Horizon-Setup-0.3.63.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/v0.3.63/Novium-Horizon-Setup-0.3.63.exe.blockmap) | 86.7 KB | `d1cbbbd58f2a2157eeb81516c67d325a181b9bbd8e5e3df79f54e0225312794f` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/v0.3.63/latest.yml) | 359 B | `572b74f181afba3e46764f4cafab11d94749eeec9e8862eba459c716ad9fda09` |

### Release Notes (v0.3.63)

### Highlights in v0.3.63
- **Refined Matte Craft & Simple/Advanced Modes:** Cleaned up visual hierarchy across Overview, Hardware, Running Apps, Activity, and Companion Hub with synced Simple & Advanced terminology.
- **Unified Ecosystem Integration:** Official Horizon, Pulsar, and BlackEye logos everywhere, unified BlackEye baseline state sharing, and ask-first SHA-256 verified companion app installation.
- **Aggressive Memory Optimization:** Lazy-loaded secondary views, V8 heap bounds, and disabled spare Chromium renderers to keep full-stack RAM usage lightweight.

---

## Latest Release: Novium Pulsar (`pulsar-v0.1.5`)

- **Release Page:** [Novium Pulsar v0.1.5](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.5)
- **Published:** `2026-11-28`
- **Updater Feed:** [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Pulsar-Setup-0.1.5.exe](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.5/Novium-Pulsar-Setup-0.1.5.exe) | 98.3 MB | `c56c82c62606590fbab957e1900e560a74c924f3fdd27f475b0c0a6daa558f3b` |
| Windows 10/11 x64 | Compatibility Alias (.exe) | [Novium.Pulsar.Setup.0.1.5.exe](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.5/Novium.Pulsar.Setup.0.1.5.exe) | 98.3 MB | `c56c82c62606590fbab957e1900e560a74c924f3fdd27f475b0c0a6daa558f3b` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Pulsar-Setup-0.1.5.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.5/Novium-Pulsar-Setup-0.1.5.exe.blockmap) | 104.6 KB | `6b91530e92737edbf23655329d89435cb925ba2c1c4a5c8989a4165eee71875c` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.5/latest.yml) | 355 B | `c20621d707ee47f0634a931ecdef1d476908ed24f6d45fbcf6c343a170f87c01` |

---

## Latest Release: Novium BlackEye (`blackeye-v0.1.2`)

- **Release Page:** [Novium BlackEye v0.1.2](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.2)
- **Published:** `2026-11-28`
- **Updater Feed:** [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-BlackEye-Setup-0.1.2.exe](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.2/Novium-BlackEye-Setup-0.1.2.exe) | 80.8 MB | `fb7e6e43260fe863a8762acc1fdcdad41b36bac5b3a80beb7f7ec94e004d436f` |
| Windows 10/11 x64 | Compatibility Alias (.exe) | [Novium.BlackEye.Setup.0.1.2.exe](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.2/Novium.BlackEye.Setup.0.1.2.exe) | 80.8 MB | `fb7e6e43260fe863a8762acc1fdcdad41b36bac5b3a80beb7f7ec94e004d436f` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-BlackEye-Setup-0.1.2.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.2/Novium-BlackEye-Setup-0.1.2.exe.blockmap) | 86.3 KB | `1d2c0e2f940faf4819bed97491644ec3b960974a428ee89a89d861e98f749600` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.2/latest.yml) | 358 B | `1e1e95c146cd12cb9449525cdd8f8b26353c7728385010e6f26904c6e571f046` |

---

## Daemon Feed: pulsar-daemon (`pulsar-daemon-v0.1.2`)

- **Release Page:** [pulsar-daemon v0.1.2](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-daemon-v0.1.2)
- **Published:** `2026-11-28`
- **Daemon Feed:** [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json)

| Platform | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| `win32-x64` | Daemon Bundle | [pulsar-daemon-0.1.2-win32-x64.zip](https://github.com/novaozone187/novium-releases/releases/download/pulsar-daemon-v0.1.2/pulsar-daemon-0.1.2-win32-x64.zip) | 5.0 MB | `f6481032b74790044d3756a0ef0af549c9f67e50b7513729c496bda50e80c5c3` |
| `linux-x64` | Daemon Bundle | [pulsar-daemon-0.1.2-linux-x64.tar.gz](https://github.com/novaozone187/novium-releases/releases/download/pulsar-daemon-v0.1.2/pulsar-daemon-0.1.2-linux-x64.tar.gz) | 4.8 MB | `756ce9aa0407754e0173abe6199fbfce6da15773fa55a65aa6105b0f90c5ba43` |

---

## Daemon Feed: blackeye-daemon (`blackeye-daemon-v0.1.2`)

- **Release Page:** [blackeye-daemon v0.1.2](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-daemon-v0.1.2)
- **Published:** `2026-11-28`
- **Daemon Feed:** [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json)

| Platform | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| `win32-x64` | Daemon Bundle | [blackeye-daemon-0.1.2-win32-x64.zip](https://github.com/novaozone187/novium-releases/releases/download/blackeye-daemon-v0.1.2/blackeye-daemon-0.1.2-win32-x64.zip) | 5.0 MB | `a5b4b28eae48cb5d9210c25ae5711021b11ff475e666acbff4ed7277bea99f71` |
| `linux-x64` | Daemon Bundle | [blackeye-daemon-0.1.2-linux-x64.tar.gz](https://github.com/novaozone187/novium-releases/releases/download/blackeye-daemon-v0.1.2/blackeye-daemon-0.1.2-linux-x64.tar.gz) | 4.8 MB | `6d79bd9abe319985517e8ea38110e5e6948fd154411ca4a34eb4112f5d17ff46` |

---

## Recent Horizon Releases

| Tag | Published | Installer (.exe) |
|---|---|---|
| [v0.3.63](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.63) | 2026-11-28 | [Novium-Horizon-Setup-0.3.63.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.63/Novium-Horizon-Setup-0.3.63.exe) (81.0 MB) |
| [v0.3.62](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.62) | 2026-11-26 | [Novium-Horizon-Setup-0.3.62.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.62/Novium-Horizon-Setup-0.3.62.exe) (81.0 MB) |
| [v0.3.61](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.61) | 2026-11-26 | [Novium-Horizon-Setup-0.3.61.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.61/Novium-Horizon-Setup-0.3.61.exe) (81.0 MB) |
| [v0.3.59](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.59) | 2026-11-23 | [Novium-Horizon-Setup-0.3.59.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.59/Novium-Horizon-Setup-0.3.59.exe) (81.0 MB) |
| [v0.3.58](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.58) | 2026-11-23 | [Novium-Horizon-Setup-0.3.58.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.58/Novium-Horizon-Setup-0.3.58.exe) (81.0 MB) |

Full archive: [`novaozone187/novium-releases/releases`](https://github.com/novaozone187/novium-releases/releases)

---

## Verify Integrity (PowerShell)

```powershell
Get-FileHash -Path "Novium-Horizon-Setup-0.3.63.exe" -Algorithm SHA256
```
