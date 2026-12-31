<div align="center">

<a href="https://blog.dei3c.com/2026/12/defender-v100.html" target="_blank" rel="noopener noreferrer">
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

## v1.0.1 更新紀錄（2026-12-31）

- **安全性中心深度體檢與安全修復**：改用原生 WinRT／WMIv2（不呼叫 PowerShell）。
- **核心完整性守門**：核驗 `MsMpEng.exe`、Platform 最新版、`WdFilter.sys` 與 `WinDefend`／`WdFilter` 服務定義；精簡版或核心缺失時攔截無效修復，引導以原版 ISO 原地修復。
- **精準原則規則表**：修復「IT 系統管理員已限制存取」時保留既有排除清單與 ASR 規則，本機 `Registry.pol` 可逆備份。
- **安全中心重置**：原生 WinRT 兩段式重置 `SecHealthUI`，並提供系統復原與選用功能入口。
- **第三方防毒分辨**：以簽章執行檔區分有效防毒（鎖定保護）與幽靈殘留（確認後以原生 WMI 清理）。
- **真實納管辨識**：辨識 AD／Entra ID／MDM，排除 Windows 11 內建假鎖定，並提示跨帳號 UAC 提權。
- **備份與報告**：異動前自動建立 `.reg` 與 `manifest.json` 備份，新增「還原上次備份」與「匯出診斷報告」（自動遮蔽電腦名、帳號、網域與 MDM UPN）。
- **進頁自動背景體檢**：唯讀檢查、不顯示假綠燈，進階選項按需展開，預設與最小視窗一屏零裁切。
- **切頁更順**：分頁快取與非同步隔離區載入。
- **隔離時間改為本機時區**顯示。
- **介面整理**：確認彈窗即時關閉、清理 DISM／SFC 進度顯示、修復後分級重開機摘要、選單依使用頻率重排、排除清單頂部新增防誤殺卡片。
- **更新與體積**：改用共用 GitHub Release 更新檢查器，單檔由 `15.34 MB` 縮減為 `11.33 MB`。

## 下載與驗證

前往 [GitHub Releases](https://github.com/robert820/defender-shield-studio/releases/latest) 下載最新版本與查看更新紀錄。

| 檔案 | 大小 | VirusTotal |
| --- | --- | --- |
| [DefenderShieldStudio-v1.0.1.exe](https://github.com/robert820/defender-shield-studio/releases/latest) | `11.33 MB`（`11,877,376 bytes`） | [68/70](https://www.virustotal.com/gui/file/701d4eb4089935e70250caa6672f201aa40cadf708e0541d83786bcf89d270d7) |

`DefenderShieldStudio-v1.0.1.exe` 為 64 位元單一執行檔，免安裝。

<details><summary><strong>SHA-256 雜湊值與驗證指令</strong></summary>

`701d4eb4089935e70250caa6672f201aa40cadf708e0541d83786bcf89d270d7`

```powershell
certutil -hashfile DefenderShieldStudio-v1.0.1.exe SHA256
```

[VirusTotal](https://www.virustotal.com/gui/file/701d4eb4089935e70250caa6672f201aa40cadf708e0541d83786bcf89d270d7)

</details>

> 本執行檔未購買商業 EV 程式碼簽章，2026-12-31 VirusTotal 掃描為 68/70 通過（Microsoft 與 BitDefender 未偵測，僅 2 家啟發式引擎標記）；建議下載後比對 SHA-256 雜湊值。

## 快速上手

1. 下載 `DefenderShieldStudio-v1.0.1.exe` 並核對 SHA-256 雜湊值，以系統管理員身分雙擊執行。
2. 於左側「總覽與開關」確認即時保護、竄改防護與其他防毒狀態；建議先到「排除清單管理」頂部將本工具加入排除。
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

- 得翼科技 DEI 3C 官方部落格：[blog.dei3c.com](https://blog.dei3c.com/2026/12/defender-v100.html)
- 下載與更新紀錄：[GitHub Releases](https://github.com/robert820/defender-shield-studio/releases/latest)
- 問題回報與建議：[GitHub Issues](https://github.com/robert820/defender-shield-studio/issues)

## 授權與第三方聲明

- [LICENSE](LICENSE)
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
