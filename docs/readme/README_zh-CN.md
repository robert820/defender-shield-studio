<div align="center">

<a href="https://blog.dei3c.com/2026/12/defender-shield-studio.html" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | Windows Defender 全能管理工具 (DefenderShield Studio)" width="300" />
</a>

<h1>Windows Defender 全能管理工具 (DefenderShield Studio)</h1>

<p>专为 Windows 10（1809+）与 Windows 11（64 位）打造的单文件免安装 Windows Defender 管理工具，整合状态开关、防误杀调优、游戏性能优化、隔离救回与七大故障修复，零后台常驻。</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <strong>简体中文</strong> ·
  <a href="README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/defender-shield-studio/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/defender-shield-studio?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本工具为闭源免费软件（Freeware），本仓库仅提供说明、Releases 与 Issues，不含源代码。授权条款请见 [LICENSE](../../LICENSE)。

<p align="center"><img src="../assets/ui-main.png" alt="DefenderShield Studio 主界面" width="640" /></p>

## 主要功能

- **原子备份与写后回读验证**：停用 Defender、清理限制策略或应用防护等级前先建立 `.reg` 与 JSON 快照，写入后强制回读比对；还原时同步清除残留策略。
- **防再杀隔离救援流程**：以 UTF-8 解析最新版 `MpCmdRun.exe` 隔离列表并补齐威胁名称，救回时强制先写入排除列表再执行还原；原目录丢失（`0x80508014`）时可改救回至其他本地目录。
- **原生跨权限拖放与多杀软识别**：管理员运行下仍可直接从资源管理器拖放文件夹与文件加入排除列表；通过 `SecurityCenter2` GUID 与位掩码识别多套杀毒软件，不受系统语言影响。
- **总览与防误杀设置**：集中查看实时保护、行为监控、篡改防护与病毒库状态，提供「日常防误杀推荐」、智能应用控制（SAC）动态版本提示、安装来源、PUA、计划扫描与驱动阻止列表管理。
- **游戏性能优化**：支持内核隔离（HVCI）开关、单一游戏防卡顿例外（CFG，仅修改指定 `.exe`）、六大游戏平台目录扫描排除与后台扫描 CPU 上限调整。
- **进阶防护与日志**：涵盖四组防护等级、19 条 ASR 规则即时搜索与分类筛选、云端与受控文件夹访问（含 BDMO）、原生 `wevtapi` 拦截记录（Event ID 1123 一键放行）与配置快照差异比对。
- **七大故障体检修复与 CLI**：先只读体检再勾选修复（锁定不删隔离文件）；同一可执行文件内置 `--status`、`--disable-defender`、`--enable-defender` 等命令行参数。

## 下载与验证

前往 [GitHub Releases](https://github.com/robert820/defender-shield-studio/releases/latest) 下载最新版本并查看更新记录。

| 文件 | 大小 | VirusTotal |
| --- | --- | --- |
| [DefenderShieldStudio-v1.0.0.exe](https://github.com/robert820/defender-shield-studio/releases/latest) | `15.34 MB`（`16,089,600 bytes`） | [67/69](https://www.virustotal.com/gui/file/87ff9c245739c058e29498cfe2d8fd2d7cca9f60461d7e484e5dcf6a5390eaf9) |

`DefenderShieldStudio-v1.0.0.exe` 为 64 位单一可执行文件，免安装。

<details><summary><strong>SHA-256 哈希值与验证命令</strong></summary>

`87ff9c245739c058e29498cfe2d8fd2d7cca9f60461d7e484e5dcf6a5390eaf9`

```powershell
certutil -hashfile DefenderShieldStudio-v1.0.0.exe SHA256
```

[VirusTotal](https://www.virustotal.com/gui/file/87ff9c245739c058e29498cfe2d8fd2d7cca9f60461d7e484e5dcf6a5390eaf9)

</details>

> 本可执行文件未购买商业 EV 代码签名，2026-12-29 VirusTotal 扫描为 67/69 通过（Microsoft 与 BitDefender 等一线引擎均为未检出，仅 2 家冷门启发式引擎误判）；建议下载后比对 SHA-256 哈希值。

## 快速上手

1. 下载 `DefenderShieldStudio-v1.0.0.exe` 并核对 SHA-256 哈希值，以系统管理员身份双击运行。
2. 在左侧“总览与开关”确认实时保护、篡改防护与其他杀毒状态；建议先点左侧“将本工具加入排除”。
3. 按需切换至防误杀、游戏性能、救回隔离文件、排除列表、进阶防护与日志或一键体检修复；涉及策略或内核隔离的变更请按提示重启。

## 系统要求

| 操作系统 | 实测状态 | 说明 |
| --- | --- | --- |
| Windows 11（64 位） | 虚拟机实测通过 | Build `28000.3501`；支持 SAC 动态版本提示与 `MDCoreSvc` 检查 |
| Windows 10（1809+，64 位） | 虚拟机实测通过 | Build `19044.7846` LTSC；不具 SAC 的版本自动标示不适用 |
| Windows 8.1 / 8 / 7 / 32 位 | 不支持 | 纯 64 位可执行文件，需新版 Defender WMI 与系统组件 |

## 常见问题

<details>
<summary>Windows SmartScreen 显示“已保护你的电脑”怎么办？</summary>

请先确认文件 SHA-256 与上方一致，再点击“**更多信息**”→“**仍要运行**”。

</details>

<details>
<summary>为什么“停用防护”按钮显示已锁定？</summary>

当 Windows“篡改防护”处于开启状态，或系统已由第三方杀毒接管时，本工具会锁定停用按钮。如需停用，请先点击“开启篡改防护设置”手动关闭。

</details>

<details>
<summary>程序会联网做什么？</summary>

只在检查新版本时连接 GitHub（可在设置关闭自动检查）。所有备份与设置仅存本地，不会上传。

</details>

## 支持与官方页面

- 得翼科技 DEI 3C 官方博客：[blog.dei3c.com](https://blog.dei3c.com/2026/12/defender-shield-studio.html)
- 下载与更新记录：[GitHub Releases](https://github.com/robert820/defender-shield-studio/releases/latest)
- 问题反馈与建议：[GitHub Issues](https://github.com/robert820/defender-shield-studio/issues)

## 授权与第三方声明

- [LICENSE](../../LICENSE)
- [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
