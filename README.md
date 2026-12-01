<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.76-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.18-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.18)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.11-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.11)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.76)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.76` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.18` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.11` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.7` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |
| **BlackEye Daemon** | `blackeye-daemon-v0.1.5` | Win x64 / Linux x64 | [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json) |

> [!NOTE]
> **Windows SmartScreen Notice:** Because Novium is a free, non-commercial open-source project without a commercial EV code-signing certificate (§§ 106–112 BGB), Windows SmartScreen may prompt on unsigned `.exe` installers. Click **"More info"** → **"Run anyway"** to proceed.

---

## Latest Release: Novium Horizon v0.3.76

- **Release Page:** [Novium Horizon v0.3.76](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.76)
- **Published:** `2026-12-01`
- **Updater Feed:** [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml)
- **Installer SHA-512:** `iQ+oGVUz016NygM8OPP4cXG5iO1D8S+d+bi4MQ6Nz9EPRcl/prNHKtKSKFOoJyCAJHpZUKZ2BhY7P+5kCl8p1g==`

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Horizon-Setup-0.3.76.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.76/Novium-Horizon-Setup-0.3.76.exe) | 81.0 MB | `36a989f307edfe432d6410ae911cb685b5154b59ce516a068d07736a9360475b` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Horizon-Setup-0.3.76.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/v0.3.76/Novium-Horizon-Setup-0.3.76.exe.blockmap) | 86.5 KB | `2aa9d4da8764c8c2cf839aa7997a3ff1b58e546e7456b0f8bd612d1797e6f06c` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/v0.3.76/latest.yml) | 359 B | `b73d9e7c2d6a368bdc48a88a9b0cdd26e60b57f0af5fd7517d2aa83d75f80651` |

### Release Notes (v0.3.76)

### What's New in Horizon v0.3.76
- **Process Explorer Filters & Inspector:** Added **All / Active CPU / Heavy RAM** quick filters, live aggregate CPU% & RAM summary, and click-to-expand process details (PID, user, memory, full command line, and Copy path).
- **Updated Ecosystem Mark:** Synced the steady BlackEye icon treatment across the Ecosystem Hub.

---

## Latest Release: Novium Pulsar (`pulsar-v0.1.18`)

- **Release Page:** [Novium Pulsar v0.1.18](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.18)
- **Published:** `2026-12-01`
- **Updater Feed:** [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Pulsar-Setup-0.1.18.exe](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.18/Novium-Pulsar-Setup-0.1.18.exe) | 98.3 MB | `0bde6573a06f12543981ff6067852c2c2ce58e3866959202e524b2060ea74391` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Pulsar-Setup-0.1.18.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.18/Novium-Pulsar-Setup-0.1.18.exe.blockmap) | 104.1 KB | `79fabc350ec8e14adf625b01addeae154e962cbbfe559bea5c2577aafac9debf` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.18/latest.yml) | 358 B | `41a67e4f9d84462a08093bc1fc635213176eb2fef7798dc4313bb1066811a9b7` |

---

## Latest Release: Novium BlackEye (`blackeye-v0.1.11`)

- **Release Page:** [Novium BlackEye v0.1.11](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.11)
- **Published:** `2026-12-01`
- **Updater Feed:** [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-BlackEye-Setup-0.1.11.exe](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.11/Novium-BlackEye-Setup-0.1.11.exe) | 80.8 MB | `21049e77efb8b5025ee668a9f8bee1829ad43ee140fb85458ebce54af1c1854a` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-BlackEye-Setup-0.1.11.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.11/Novium-BlackEye-Setup-0.1.11.exe.blockmap) | 86.0 KB | `733b2bceaf22ccc06e83592ceecc6173abdd733bf1d9870754067ded22f57bcf` |
| Auto-Updater | Electron Updater Feed | [latest.yml](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.11/latest.yml) | 361 B | `07cba937ef24c8e6748c4454fca62004d8d150685d25f447c51df2029334fc6b` |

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
| [v0.3.76](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.76) | 2026-12-01 | [Novium-Horizon-Setup-0.3.76.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.76/Novium-Horizon-Setup-0.3.76.exe) (81.0 MB) |
| [v0.3.75](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.75) | 2026-11-29 | [Novium-Horizon-Setup-0.3.75.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.75/Novium-Horizon-Setup-0.3.75.exe) (81.0 MB) |
| [v0.3.74](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.74) | 2026-11-29 | [Novium-Horizon-Setup-0.3.74.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.74/Novium-Horizon-Setup-0.3.74.exe) (81.0 MB) |
| [v0.3.73](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.73) | 2026-11-29 | [Novium-Horizon-Setup-0.3.73.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.73/Novium-Horizon-Setup-0.3.73.exe) (81.0 MB) |
| [v0.3.72](https://github.com/novaozone187/novium-releases/releases/tag/v0.3.72) | 2026-11-29 | [Novium-Horizon-Setup-0.3.72.exe](https://github.com/novaozone187/novium-releases/releases/download/v0.3.72/Novium-Horizon-Setup-0.3.72.exe) (81.0 MB) |

Full archive: [`novaozone187/novium-releases/releases`](https://github.com/novaozone187/novium-releases/releases)

---

## Verify Integrity (PowerShell)

```powershell
Get-FileHash -Path "Novium-Horizon-Setup-0.3.76.exe" -Algorithm SHA256
```
