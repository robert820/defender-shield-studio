<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="DEI 3C | DefenderShield Studio" width="300" />
</a>

<h1>DefenderShield Studio</h1>

<p>A single-file, portable Windows Defender management utility for Windows 10 (1809+) and Windows 11 (64-bit) with safe toggle, false-positive tuning, gaming optimization, quarantine rescue, and 7-point repair—zero background residency.</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <a href="README_zh-CN.md">简体中文</a> ·
  <strong>English</strong>
</p>

<p>
  <a href="https://github.com/robert820/defender-shield-studio/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/defender-shield-studio?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> This is closed-source freeware. See [LICENSE](../../LICENSE) for terms.

<p align="center"><img src="../assets/ui-main.png" alt="DefenderShield Studio Main Window" width="640" /></p>

## Key Features

- Atomic backup-first and read-back verification: Exports `.reg` and JSON snapshots before disabling Defender, clearing policy residues, or applying security profiles, then reads values back to verify true system state without leaving residual IT-restricted messages.
- Quarantine rescue without re-deletion: Reads the latest `MpCmdRun.exe` list in UTF-8, enriches threat names via WMI `ThreatID`, and always adds the exclusion before restoring. Supports fallback folder rescue for `0x80508014`.
- Elevated drag-and-drop and multi-AV detection: Supports `WM_DROPFILES` drag-and-drop from File Explorer even while elevated, and detects third-party antivirus products via `SecurityCenter2` GUID and bitmasks independent of OS language.
- Overview and daily false-positive tuning: Displays real-time protection, behavior monitoring, tamper protection, and signature status with one-click presets, dynamic Smart App Control (SAC) build warnings, install source, PUA, scheduled scan, and driver blocklist controls.
- Gaming optimization: HVCI toggle, per-game CFG mitigation override (never touches global kernel CFG), automatic game library folder scanning across 6 launchers, and background scan CPU throttling.
- Advanced protection and event logs: Four preset levels, 19 searchable and filterable ASR rules, cloud and Controlled Folder Access (including BDMO), native `wevtapi` event log viewer with one-click Event ID 1123 allow, and profile snapshot diffing.
- 7-point read-only diagnostics and CLI: Checks and repairs Detection History crashes (without touching Quarantine), policy restrictions, blank Security UI, core services, leftover AV entries, stuck signatures, and DISM/SFC system repair. Built-in CLI flags (`--status`, `--disable-defender`, `--enable-defender`, etc.) live in the same executable.

## Download & Verification

Download the latest release and view release notes on [GitHub Releases](https://github.com/robert820/defender-shield-studio/releases/latest).

| File | Size | VirusTotal |
| --- | --- | --- |
| `DefenderShieldStudio-v1.0.0.exe` | `15.34 MB` | [67/69 passed](https://www.virustotal.com/gui/file/87ff9c245739c058e29498cfe2d8fd2d7cca9f60461d7e484e5dcf6a5390eaf9) |

<details><summary><strong>SHA-256 Hash & Verification Command</strong></summary>

`87ff9c245739c058e29498cfe2d8fd2d7cca9f60461d7e484e5dcf6a5390eaf9`

```powershell
certutil -hashfile DefenderShieldStudio-v1.0.0.exe SHA256
```

</details>

> This binary is not signed with a commercial EV certificate. Major engines including Microsoft and BitDefender report zero detections; a couple of smaller heuristic engines may flag unsigned binaries. Verify the SHA-256 hash above before running.

## System Requirements

| OS | Status | Notes |
| --- | --- | --- |
| Windows 11 (64-bit) | Full support | Verified on Build 28000; includes SAC build hints and `MDCoreSvc` checks |
| Windows 10 (1809+, 64-bit) | Full support | Verified on Build 19044 LTSC; marks SAC as not applicable when absent |
| Windows 8.1 / 8 / 7 / 32-bit | Not supported | 64-bit only; requires modern Defender WMI and components |

## Support & Links

- DEI 3C Official Blog: [blog.dei3c.com](https://blog.dei3c.com/)
- Downloads & Changelog: [GitHub Releases](https://github.com/robert820/defender-shield-studio/releases/latest)
- Issues & Feedback: [GitHub Issues](https://github.com/robert820/defender-shield-studio/issues)

## License & Third-Party Notices

- License: [LICENSE](../../LICENSE)
- Third-Party Notices: [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
