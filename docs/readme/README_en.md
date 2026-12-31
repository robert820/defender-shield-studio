<div align="center">

<a href="https://blog.dei3c.com/2026/12/defender-v100.html" target="_blank" rel="noopener noreferrer">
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
> DefenderShield Studio is closed-source freeware. This repository holds only documentation, Releases and Issues, with no source code. See [LICENSE](../../LICENSE).

<p align="center"><img src="../assets/ui-main.png" alt="DefenderShield Studio main window" width="640" /></p>

## Features

- **Atomic backup-first and read-back verification**: Exports `.reg` and JSON snapshots before disabling Defender, clearing policy residues, or applying security profiles, then reads values back to verify true system state.
- **Quarantine rescue without re-deletion**: Reads the latest `MpCmdRun.exe` list in UTF-8, enriches threat names via WMI `ThreatID`, and always adds the exclusion before restoring; supports fallback folder rescue for `0x80508014`.
- **Elevated drag-and-drop and multi-AV detection**: Supports `WM_DROPFILES` drag-and-drop from File Explorer while elevated, and detects third-party antivirus products via `SecurityCenter2` GUID and bitmasks independent of OS language.
- **Overview and false-positive tuning**: Shows real-time protection, behavior monitoring, tamper protection, and signature status with one-click presets, dynamic Smart App Control (SAC) build warnings, install source, PUA, scheduled scan, and driver blocklist controls.
- **Gaming optimization**: HVCI toggle, per-game CFG override (never touches global kernel CFG), automatic game library folder scanning across 6 launchers, and background scan CPU throttling.
- **Advanced protection and event logs**: Four preset levels, 19 searchable and filterable ASR rules, cloud and Controlled Folder Access (including BDMO), native `wevtapi` event log viewer with one-click Event ID 1123 allow, and profile snapshot diffing.
- **7-point diagnostics and CLI**: Read-only check and opt-in repair (never deletes Quarantine files), plus built-in CLI flags (`--status`, `--disable-defender`, `--enable-defender`, etc.) in the same executable.

## What's new in v1.0.1 (2026-12-31)

- **Deeper Windows Security check and repair** using native WinRT and WMIv2 (no PowerShell).
- **Core integrity gate**: verifies `MsMpEng.exe`, the latest Platform, `WdFilter.sys` and the `WinDefend`/`WdFilter` service definitions; on stripped-down or damaged systems it blocks ineffective repairs and points to an in-place repair from an official ISO.
- **Precise policy rule table** for "Your IT administrator has limited access": existing exclusions and ASR rules are kept, and the local `Registry.pol` is backed up reversibly.
- **Security app reset**: two-stage native WinRT reset of `SecHealthUI`, plus entries to system recovery and optional features.
- **Third-party antivirus detection**: signed executables distinguish an active product (protected) from leftover registrations (removed through native WMI after confirmation).
- **Real management detection** for AD, Entra ID and MDM, ignoring the built-in Windows 11 false lock, with a cross-account UAC warning.
- **Backups and reports**: automatic `.reg` and `manifest.json` backups before changes, "restore last backup", and a diagnostic report that masks computer, account, domain and MDM UPN.
- **Automatic read-only check** when opening the repair page, with no false green state, on-demand advanced options and no clipping at default or minimum window size.
- **Smoother page switching** through page caching and asynchronous quarantine loading.
- **Quarantine times are shown in your local time zone.**
- **Interface fixes**: confirmation dialogs close immediately, cleaner DISM/SFC progress, tiered restart summary, menu reordered by frequency of use, and a false-positive card on the exclusions page.
- **Updates and size**: shared GitHub Release update checker; the executable shrank from `15.34 MB` to `11.33 MB`.

## Download and verify

Get the latest version and release notes from [GitHub Releases](https://github.com/robert820/defender-shield-studio/releases/latest).

| File | Size | VirusTotal |
| --- | --- | --- |
| [DefenderShieldStudio-v1.0.1.exe](https://github.com/robert820/defender-shield-studio/releases/latest) | `11.33 MB` (`11,877,376 bytes`) | [68/70](https://www.virustotal.com/gui/file/701d4eb4089935e70250caa6672f201aa40cadf708e0541d83786bcf89d270d7) |

`DefenderShieldStudio-v1.0.1.exe` is a single portable 64-bit executable.

<details><summary><strong>SHA-256 and verification command</strong></summary>

`701d4eb4089935e70250caa6672f201aa40cadf708e0541d83786bcf89d270d7`

```powershell
certutil -hashfile DefenderShieldStudio-v1.0.1.exe SHA256
```

[VirusTotal](https://www.virustotal.com/gui/file/701d4eb4089935e70250caa6672f201aa40cadf708e0541d83786bcf89d270d7)

</details>

> The executable has no commercial EV code-signing certificate. VirusTotal scan (2026-12-31): 68/70 clean (Microsoft and BitDefender undetected; two heuristic engines flagged it). Please verify the SHA-256 hash after downloading.

## Quick start

1. Download `DefenderShieldStudio-v1.0.1.exe`, verify the SHA-256 hash, and run it as Administrator.
2. Check real-time protection, tamper protection, and third-party AV status on Overview; consider excluding this app first from the top of the Exclusions page.
3. Adjust false-positive, gaming, quarantine rescue, exclusion, advanced rule, or repair options as needed. Restart when prompted for policy or HVCI changes.

## System requirements

| Operating system | Test status | Notes |
| --- | --- | --- |
| Windows 11 (64-bit) | Passed in a virtual machine | Build `28000.3501`; includes SAC build hints and `MDCoreSvc` checks |
| Windows 10 (1809+, 64-bit) | Passed in a virtual machine | Build `19044.7846` LTSC; marks SAC as not applicable when absent |
| Windows 8.1 / 8 / 7 / 32-bit | Not supported | 64-bit only; requires modern Defender WMI and components |

## FAQ

<details>
<summary>Windows SmartScreen says it protected your PC. What now?</summary>

Confirm the SHA-256 matches the value above, then choose "**More info**" and "**Run anyway**".

</details>

<details>
<summary>Why is the Disable button locked?</summary>

The button is locked whenever Windows Tamper Protection is enabled or a third-party antivirus is active. Open Tamper Protection settings and disable it manually first if needed.

</details>

<details>
<summary>What does the app use the network for?</summary>

Only to check GitHub for new versions (automatic checks can be turned off in Settings). Backups and settings stay local.

</details>

## Support

- DEI 3C blog: [blog.dei3c.com](https://blog.dei3c.com/2026/12/defender-v100.html)
- Downloads and release notes: [GitHub Releases](https://github.com/robert820/defender-shield-studio/releases/latest)
- Bug reports and suggestions: [GitHub Issues](https://github.com/robert820/defender-shield-studio/issues)

## License and third-party notices

- [LICENSE](../../LICENSE)
- [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
