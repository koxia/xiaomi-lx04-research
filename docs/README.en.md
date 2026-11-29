# Xiaomi Xiaoai Touch Speaker LX04 Research Notes

[中文](../README.md) | English

This is a public research log: identifying the LX04 over USB, reading the partition table, backing up partitions, and planning how to run a custom home screen and install your own APKs.

## Goals

1. Keep a full read-only backup of the original device (no writes).
2. Boot into a custom UI.
3. Later, switch between launchers and install the APKs you need.

## Hardware constraint

**This project makes no hardware changes.** That includes not replacing the eMMC to expand storage, no soldering or modding, and no external storage or add-on boards. All goals must be achieved on the stock hardware, so the available storage and RAM are fixed and app plans must fit within them.

## Storage and memory

| Item | Value | Source |
|---|---|---|
| eMMC user area total | About 3.5 GiB (`0xe2000000` bytes) | GPT data from the local backup |
| `userdata` (app and data area) | About 1.06 GiB (`0x43f80000` bytes) | GPT data from the local backup |
| `system_a` / `system_b` | About 896 MiB each | GPT data from the local backup |
| `vendor_a` / `vendor_b` | 256 MiB each | GPT data from the local backup |
| RAM | Community reports about 1 GB, **not yet confirmed on this device** | Community repo `Orbick/-LX04-` |

- Usable app space on stock is only about 1 GiB, so installing many APKs will be limited.
- The advertised storage is 4 GB; the actual eMMC user area is about 3.5 GiB.
- RAM must be confirmed over ADB via `/proc/meminfo`.

## Status

| Item | Status |
|---|---|
| Device detection (USB, MediaTek BROM mode) | Done |
| Read GPT partition table | Done |
| Full partition backup | Done (read-only, kept locally, **not published**) |
| Preloader boot backup | Done (kept locally, **not published**) |
| Confirm RAM | Pending (needs ADB) |
| Write, flash, unlock | Not started |

## Files

| Path | Content |
|---|---|
| `README.md` | Chinese version (default), at the repository root. |
| `docs/README.en.md` | This file (English). |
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
