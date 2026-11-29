# 小米小爱触屏音箱 LX04 研究记录

[English](docs/README.en.md) | 中文

这是一份公开的研究记录，记录如何在本机识别 LX04、读取分区表、备份分区，以及后续让音箱运行第三方桌面和安装自己需要的 APK 的规划。

## 目标

1. 保留并备份原机数据（只读，不写入设备）。
2. 让音箱开机后显示自己的界面。
3. 之后可以在不同桌面之间切换，并安装自己需要的 APK。

## 目前状态

| 项目 | 状态 |
|---|---|
| 设备识别（USB，MediaTek BROM 模式） | 已完成 |
| 读取 GPT 分区表 | 已完成 |
| 备份全部分区 | 已完成（只读，本地保存，**不公开**） |
| 备份 preloader 引导区 | 已完成（本地保存，**不公开**） |
| 写入、刷机、解锁 | 未开始 |

## 文件说明

| 路径 | 内容 |
|---|---|
| `README.md` | 本文件（中文，默认）。 |
| `docs/README.en.md` | 英文版说明。 |
| `docs/process.md` | 从识别到备份的完整过程，包括遇到的问题和解决办法。 |
| `docs/gpt-layout.md` | 设备的分区布局（名称、偏移、大小），不含任何设备标识。 |
| `docs/tools.md` | 本次使用的工具、版本、环境配置和常用命令。 |
| `docs/roadmap.md` | 后续目标与可选路线，以及每条路线的风险。 |
| `docs/references.md` | 参考的第三方项目和教程。 |
| `.gitignore` | 排除备份文件、设备身份文件和第三方源码。 |

## 不包含的内容

以下内容只保存在本机，**不会上传**：
- 分区镜像（`.bin`）和 preloader 引导区；
- `proinfo`、`nvram` 等设备身份或无线参数分区；
- 设备序列号、ME_ID、SOC_ID；
- 第三方固件和工具源码。

如果你想复现，需要使用自己的设备并自行备份。

## 免责声明

刷机和分区写入可能导致设备无法启动、失去保修或数据丢失。本仓库内容仅供研究参考，所有操作风险自负。

---

# Xiaomi Xiaoai Touch Speaker LX04 Research Notes (English)

This is a public research log: identifying the LX04 over USB, reading the partition table, backing up partitions, and planning how to run a custom home screen and install your own APKs.

## Goals

1. Keep a full read-only backup of the original device (no writes).
2. Boot into a custom UI.
3. Later, switch between launchers and install the APKs you need.

## Status

| Item | Status |
|---|---|
| Device detection (USB, MediaTek BROM mode) | Done |
| Read GPT partition table | Done |
| Full partition backup | Done (read-only, kept locally, **not published**) |
| Preloader boot backup | Done (kept locally, **not published**) |
| Write, flash, unlock | Not started |

## Files

| Path | Content |
|---|---|
| `README.md` | This file (Chinese, default). |
| `docs/README.en.md` | English version. |
| `docs/process.md` | Full process from detection to backup, with problems and fixes. |
| `docs/gpt-layout.md` | Partition layout (names, offsets, sizes), no device identifiers. |
| `docs/tools.md` | Tools, versions, environment setup, common commands. |
| `docs/roadmap.md` | Next goals, possible routes, and risks. |
| `docs/references.md` | Third-party projects and guides referenced. |
| `.gitignore` | Excludes backups, device identity files, and third-party sources. |

## Not included

These stay local and are **not uploaded**: partition images (`.bin`) and preloader boot images; `proinfo`/`nvram` and other identity or wireless parameter partitions; serial numbers, ME_ID, SOC_ID; third-party firmware and tool sources.

To reproduce, use your own device and make your own backup.

## Disclaimer

Flashing or writing partitions can brick the device, void warranty, or cause data loss. This content is for research reference only. Use at your own risk.
