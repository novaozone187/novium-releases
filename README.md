<div align="center">

# Novium Releases

[![Latest Horizon](https://img.shields.io/badge/HORIZON-v0.3.75-10b981?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/latest)
[![Latest Pulsar](https://img.shields.io/badge/PULSAR-v0.1.15-38bdf8?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.15)
[![Latest BlackEye](https://img.shields.io/badge/BLACKEYE-v0.1.9-ef4444?style=for-the-badge&labelColor=050608)](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.9)
[![Downloads Page](https://img.shields.io/badge/WEBSITE-DOWNLOADS-f4f4f5?style=for-the-badge&labelColor=050608)](https://noviumecosystem.vercel.app/download)

Unified binary distribution, auto-updater feeds (`feeds/`), and daemon bundles for **Novium Horizon**, **Novium Pulsar**, **Novium BlackEye**, **pulsar-daemon**, and **blackeye-daemon**.

[**Latest Horizon (v0.3.75)**](https://github.com/novaozone187/novium-releases/releases/latest) • [**All Releases**](https://github.com/novaozone187/novium-releases/releases) • [**Index Manifest (`manifest.json`)**](https://raw.githubusercontent.com/novaozone187/novium-releases/main/manifest.json) • [**Source Repository**](https://github.com/novaozone187/Novium)

</div>

---

## Release Matrix (3 Apps + 2 Daemons)

| Component | Latest Tag | Platforms | Update Feed |
|---|---|---|---|
| **Novium Horizon** | `v0.3.75` | Windows x64 | [`feeds/horizon/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/horizon/latest.yml) |
| **Novium Pulsar** | `pulsar-v0.1.15` | Windows x64 | [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml) |
| **Novium BlackEye** | `blackeye-v0.1.9` | Windows x64 | [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml) |
| **Pulsar Daemon** | `pulsar-daemon-v0.1.5` | Win x64 / Linux x64 | [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json) |
| **BlackEye Daemon** | `blackeye-daemon-v0.1.4` | Win x64 / Linux x64 | [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json) |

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

## Latest Release: Novium Pulsar (`pulsar-v0.1.15`)

- **Release Page:** [Novium Pulsar v0.1.15](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-v0.1.15)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/pulsar/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/pulsar/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-Pulsar-Setup-0.1.15.exe](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.15/Novium-Pulsar-Setup-0.1.15.exe) | 98.3 MB | `6895119df2c3c7432dcd5f51c63e037b814d8d9b04c9dbf56d07fbdfe43b311a` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-Pulsar-Setup-0.1.15.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.15/Novium-Pulsar-Setup-0.1.15.exe.blockmap) | 104.7 KB | `3858101998db47f48ff83488f46580eff077e2bcd8df98edfd877d25d1452e54` |
| Auto-Updater | Electron Updater Feed | [pulsar.yml](https://github.com/novaozone187/novium-releases/releases/download/pulsar-v0.1.15/pulsar.yml) | 358 B | `4412f15f4f75d7b58ebd7711b08be2e0d0be177cc1a6579298e56e4615f54b6f` |

---

## Latest Release: Novium BlackEye (`blackeye-v0.1.9`)

- **Release Page:** [Novium BlackEye v0.1.9](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-v0.1.9)
- **Published:** `2026-11-29`
- **Updater Feed:** [`feeds/blackeye/latest.yml`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/blackeye/latest.yml)

| Target | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| Windows 10/11 x64 | One-Click NSIS Installer (.exe) | [Novium-BlackEye-Setup-0.1.9.exe](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.9/Novium-BlackEye-Setup-0.1.9.exe) | 80.8 MB | `4a3299ca78945d2abee9e977040ff4200ab118c4b570f9bd22755b7c3dbc8d5e` |
| Windows 10/11 x64 | Differential Blockmap | [Novium-BlackEye-Setup-0.1.9.exe.blockmap](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.9/Novium-BlackEye-Setup-0.1.9.exe.blockmap) | 86.2 KB | `01a6651f6e652906d6187415051913aa54a441fd5a7b5a9613e72686ebd54ae0` |
| Auto-Updater | Electron Updater Feed | [blackeye.yml](https://github.com/novaozone187/novium-releases/releases/download/blackeye-v0.1.9/blackeye.yml) | 358 B | `d20a097d55235f9199efd3125da9434cb7e18675bef78e5fb7c2fccf23b05e44` |

---

## Daemon Feed: pulsar-daemon (`pulsar-daemon-v0.1.5`)

- **Release Page:** [Novium Pulsar Daemon v0.1.5](https://github.com/novaozone187/novium-releases/releases/tag/pulsar-daemon-v0.1.5)
- **Published:** `2026-11-29`
- **Daemon Feed:** [`feeds/daemons/pulsar-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/pulsar-daemon.json)

| Platform | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| `win32-x64` | Daemon Bundle | [pulsar-daemon-0.1.5-win32-x64.zip](https://github.com/novaozone187/novium-releases/releases/download/pulsar-daemon-v0.1.5/pulsar-daemon-0.1.5-win32-x64.zip) | 5.0 MB | `a4a747b43a40d344dc24025601e14dddbf03206f8b3b99e8bd4ca4e00141532c` |
| `linux-x64` | Daemon Bundle | [pulsar-daemon-0.1.5-linux-x64.tar.gz](https://github.com/novaozone187/novium-releases/releases/download/pulsar-daemon-v0.1.5/pulsar-daemon-0.1.5-linux-x64.tar.gz) | 4.9 MB | `b57e3e8fb2a80eb6c9c67280f64b052b89c532b5af6e4895017e5296afe94355` |

---

## Daemon Feed: blackeye-daemon (`blackeye-daemon-v0.1.4`)

- **Release Page:** [Novium BlackEye Daemon v0.1.4](https://github.com/novaozone187/novium-releases/releases/tag/blackeye-daemon-v0.1.4)
- **Published:** `2026-11-29`
- **Daemon Feed:** [`feeds/daemons/blackeye-daemon.json`](https://raw.githubusercontent.com/novaozone187/novium-releases/main/feeds/daemons/blackeye-daemon.json)

| Platform | Package | File | Size | SHA-256 |
|---|---|---|---|---|
| `win32-x64` | Daemon Bundle | [blackeye-daemon-0.1.4-win32-x64.zip](https://github.com/novaozone187/novium-releases/releases/download/blackeye-daemon-v0.1.4/blackeye-daemon-0.1.4-win32-x64.zip) | 5.0 MB | `b7a62586c5f68270377183bdafe41feee0059523fc44369d0ae20ee8f9808ea5` |
| `linux-x64` | Daemon Bundle | [blackeye-daemon-0.1.4-linux-x64.tar.gz](https://github.com/novaozone187/novium-releases/releases/download/blackeye-daemon-v0.1.4/blackeye-daemon-0.1.4-linux-x64.tar.gz) | 4.8 MB | `1a49525dcec935691e9234b23971bcc63b7d08027df147bddd4c5c68767309ad` |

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
