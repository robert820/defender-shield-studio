<div align="center">

<a href="https://blog.dei3c.com/2026/12/defender-shield-studio.html" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | Windows Defender 全能管理工具 (DefenderShield Studio)" width="300" />
</a>

<h1>Windows Defender 全能管理工具 (DefenderShield Studio)</h1>

<p>專為 Windows 10（1809+）與 Windows 11（64 位元）打造的單檔免安裝 Windows Defender 管理工具，整合狀態開關、防誤殺調校、遊戲效能優化、隔離救回與七大故障修復，零背景常駐。</p>

<p>
  <strong>繁體中文</strong> ·
  <a href="docs/readme/README_zh-CN.md">简体中文</a> ·
  <a href="docs/readme/README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/defender-shield-studio/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/defender-shield-studio?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D4?style=flat-square" alt="Platform" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本工具為閉源免費軟體（Freeware），本倉庫僅提供說明、Releases 與 Issues，不含原始碼。授權條款請見 [LICENSE](LICENSE)。

<p align="center"><img src="docs/assets/ui-main.png" alt="DefenderShield Studio 主畫面" width="640" /></p>

## 主要功能

- **原子備份與寫後回讀驗證**：停用 Defender、清理限制原則或套用防護等級前先建立 `.reg` 與 JSON 快照，寫入後強制回讀比對；還原時同步清除殘留原則。
- **防再殺隔離救援流程**：以 UTF-8 解析最新版 `MpCmdRun.exe` 隔離清單並補齊威脅名稱，救回時強制先寫入排除清單再執行還原；原目錄遺失（`0x80508014`）時可改救回至其他本機目錄。
- **原生跨權限拖放與多防毒辨識**：管理員執行下仍可直接從檔案總管拖放資料夾與檔案加入排除清單；透過 `SecurityCenter2` GUID 與位元遮罩辨識多套防毒，不受系統語系影響。
- **總覽與防誤殺設定**：集中檢視即時保護、行為監控、竄改防護與病毒碼狀態，提供「日常防誤殺推薦」、智慧程式控制（SAC）動態版本提示、安裝來源、PUA、排程掃描與驅動封鎖清單管理。
- **遊戲效能優化**：支援核心隔離（HVCI）開關、單一遊戲防卡頓例外（CFG，僅修改指定 `.exe`）、六大遊戲平台資料夾掃描排除與背景掃描 CPU 上限調整。
- **進階防護與日誌**：涵蓋四組防護等級、19 條 ASR 規則即時搜尋與分類篩選、雲端與受控資料夾存取（含 BDMO）、原生 `wevtapi` 攔截紀錄（Event ID 1123 一鍵放行）與設定快照差異比對。
- **七大故障體檢修復與 CLI**：先唯讀體檢再勾選修復（鎖定不刪隔離檔）；同一執行檔內建 `--status`、`--disable-defender`、`--enable-defender` 等命令列參數。

## 下載與驗證

前往 [GitHub Releases](https://github.com/robert820/defender-shield-studio/releases/latest) 下載最新版本與查看更新紀錄。

| 檔案 | 大小 | VirusTotal |
| --- | --- | --- |
| [DefenderShieldStudio-v1.0.0.exe](https://github.com/robert820/defender-shield-studio/releases/latest) | `15.34 MB`（`16,089,600 bytes`） | [67/69](https://www.virustotal.com/gui/file/87ff9c245739c058e29498cfe2d8fd2d7cca9f60461d7e484e5dcf6a5390eaf9) |

`DefenderShieldStudio-v1.0.0.exe` 為 64 位元單一執行檔，免安裝。

<details><summary><strong>SHA-256 雜湊值與驗證指令</strong></summary>

`87ff9c245739c058e29498cfe2d8fd2d7cca9f60461d7e484e5dcf6a5390eaf9`

```powershell
certutil -hashfile DefenderShieldStudio-v1.0.0.exe SHA256
```

[VirusTotal](https://www.virustotal.com/gui/file/87ff9c245739c058e29498cfe2d8fd2d7cca9f60461d7e484e5dcf6a5390eaf9)

</details>

> 本執行檔未購買商業 EV 程式碼簽章，2026-12-29 VirusTotal 掃描為 67/69 通過（Microsoft 與 BitDefender 等一線引擎皆未偵測，僅 2 家冷門啟發式引擎誤判）；建議下載後比對 SHA-256 雜湊值。

## 快速上手

1. 下載 `DefenderShieldStudio-v1.0.0.exe` 並核對 SHA-256 雜湊值，以系統管理員身分雙擊執行。
2. 於左側「總覽與開關」確認即時保護、竄改防護與其他防毒狀態；建議先點左側「將本工具加入排除」。
3. 依需求切換至防誤殺、遊戲效能、救回隔離檔案、排除清單、進階防護與日誌或一鍵體檢修復；涉及原則或核心隔離的變更請依提示重新開機。

## 系統需求

| 作業系統 | 實測狀態 | 說明 |
| --- | --- | --- |
| Windows 11（64 位元） | 虛擬機實測通過 | Build `28000.3501`；支援 SAC 動態版本提示與 `MDCoreSvc` 檢查 |
| Windows 10（1809+，64 位元） | 虛擬機實測通過 | Build `19044.7846` LTSC；不具 SAC 的版本自動標示不適用 |
| Windows 8.1 / 8 / 7 / 32 位元 | 不支援 | 純 64 位元執行檔，需新版 Defender WMI 與系統元件 |

## 常見問題

<details>
<summary>Windows SmartScreen 顯示「已保護您的電腦」怎麼辦？</summary>

請先確認檔案 SHA-256 與上方一致，再點擊「**其他資訊**」→「**仍要執行**」。

</details>

<details>
<summary>為什麼「停用防護」按鈕顯示已鎖定？</summary>

當 Windows「竄改防護」處於開啟狀態，或系統已由第三方防毒接管時，本工具會鎖定停用按鈕。如需停用，請先點擊「開啟竄改防護設定」手動關閉。

</details>

<details>
<summary>程式會連網做什麼？</summary>

只在檢查新版本時連線 GitHub（可在設定關閉自動檢查）。所有備份與設定僅存本機，不會上傳。

</details>

## 支援與官方專頁

- 得翼科技 DEI 3C 官方部落格：[blog.dei3c.com](https://blog.dei3c.com/2026/12/defender-shield-studio.html)
- 下載與更新紀錄：[GitHub Releases](https://github.com/robert820/defender-shield-studio/releases/latest)
- 問題回報與建議：[GitHub Issues](https://github.com/robert820/defender-shield-studio/issues)

## 授權與第三方聲明

- [LICENSE](LICENSE)
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
