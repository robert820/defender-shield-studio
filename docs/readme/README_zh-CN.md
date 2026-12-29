<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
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
> 本软件为闭源免费软件（Freeware），授权条款请见 [LICENSE](../../LICENSE)。

<p align="center"><img src="../assets/ui-main.png" alt="DefenderShield Studio 主界面" width="640" /></p>

## 主要功能

- 原子备份与写后回读验证：停用 Defender、清理限制策略或应用防护等级前先建立 `.reg` 与 JSON 快照，写入后强制回读比对；还原时同步清除残留策略，避免出现系统管理员已限制访问提示。
- 防再杀隔离救援流程：动态以 UTF-8 解析最新版 `MpCmdRun.exe` 隔离列表并补齐威胁名称，一键救回时强制先写入排除列表再执行还原；原目录丢失（`0x80508014`）时可改救回至其他本地目录。
- 原生跨权限拖放与多杀软识别：管理员运行下仍可直接从资源管理器拖放文件夹与文件加入排除列表；通过 `SecurityCenter2` GUID 与位掩码识别多套杀毒软件，不受 Windows 语言影响。
- 总览与防误杀设置：集中查看实时保护、行为监控、篡改防护与病毒库状态，提供「日常防误杀推荐」快速场景、智能应用控制（SAC）动态版本提示、安装来源、PUA、计划扫描与驱动阻止列表管理。
- 游戏性能优化：支持内核隔离（HVCI）开关、单一游戏防卡顿例外（CFG，仅修改指定 `.exe` 不碰系统全局设置）、六大游戏平台目录扫描排除与后台扫描 CPU 上限调整。
- 进阶防护与日志：涵盖四组防护等级、19 条 ASR 规则即时搜索与分类筛选、云端与受控文件夹访问（含 BDMO）、原生 `wevtapi` 拦截记录（Event ID 1123 一键放行）与配置快照差异比对。
- 七大故障一键体检修复与 CLI：先只读体检再勾选修复保护历史闪退（锁定不删隔离文件）、策略限制、安全中心空白、核心服务异常、多杀软残留、病毒库更新卡死与系统组件修复；同一可执行文件内置 `--status`、`--disable-defender`、`--enable-defender` 等命令行参数。

## 下载与验证

前往 [GitHub Releases](https://github.com/robert820/defender-shield-studio/releases/latest) 下载最新版本并查看更新记录。

| 文件 | 大小 | VirusTotal |
| --- | --- | --- |
| `DefenderShieldStudio-v1.0.0.exe` | `15.34 MB` | [67/69 通过](https://www.virustotal.com/gui/file/87ff9c245739c058e29498cfe2d8fd2d7cca9f60461d7e484e5dcf6a5390eaf9) |

<details><summary><strong>SHA-256 哈希值与验证命令</strong></summary>

`87ff9c245739c058e29498cfe2d8fd2d7cca9f60461d7e484e5dcf6a5390eaf9`

```powershell
certutil -hashfile DefenderShieldStudio-v1.0.0.exe SHA256
```

</details>

> 本可执行文件未购买商业 EV 代码签名，Microsoft 与 BitDefender 等一线杀毒引擎均为未检出；少数冷门引擎可能出现启发式误报，建议下载后比对上方 SHA-256 哈希值。

## 系统需求

| 操作系统 | 支持状态 | 说明 |
| --- | --- | --- |
| Windows 11（64 位） | 完整支持 | 已实机验证（Build 28000）；支持 SAC 动态版本提示与 `MDCoreSvc` 检查 |
| Windows 10（1809+，64 位） | 完整支持 | 已实机验证（Build 19044 LTSC）；不具 SAC 的版本自动标示不适用 |
| Windows 8.1 / 8 / 7 / 32 位 | 不支持 | 纯 64 位可执行文件，需新版 Defender WMI 与系统组件 |

## 支持与官方页面

- DEI 3C 官方博客：[blog.dei3c.com](https://blog.dei3c.com/)
- 下载与更新记录：[GitHub Releases](https://github.com/robert820/defender-shield-studio/releases/latest)
- 问题反馈与建议：[GitHub Issues](https://github.com/robert820/defender-shield-studio/issues)

## 授权与第三方声明

- 授权条款：[LICENSE](../../LICENSE)
- 第三方组件授权声明：[THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
