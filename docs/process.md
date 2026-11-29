# 过程记录

## 1. 识别设备

- macOS 上通过 `ioreg -p IOUSB` 看到 `USB Product Name = LX04`，`idVendor = 3725`（0x0E8D，MediaTek），`idProduct = 8200`（0x2008，PreLoader/BROM）。
- `adb devices` 中没有该设备，说明系统没有运行在可用的 ADB 模式下。

## 2. 安装 mtkclient 及依赖

- 克隆 [bkerler/mtkclient](https://github.com/bkerler/mtkclient)，检出提交 `cd25cf9c1ff6d36e82697ac2c798e69e9cfb78c3`（与 X04G 教程一致）。
- 创建 Python 虚拟环境，只安装 CLI 依赖，没有安装 PySide6 等 GUI 依赖（它们安装时间很长，对命令行没有帮助）。
- 运行 `mtk.py --help` 时报错 `OSError: Unable to find libfuse`，原因是 `mfusepy` 需要 libfuse。

## 3. 解决 libfuse

- 通过 `brew install --cask macfuse` 安装 macFUSE 5.5.0。安装后 `/usr/local/lib/libfuse.dylib` 存在，`mtk.py --help` 正常输出。
- 结论：**Python 3.14 可以直接使用，不需要另装 3.12。**

## 4. 读取分区表

- 第一次尝试没有 sudo：设备被识别为 BROM 模式，但在发送 Kamakiri 载荷时报 `Access denied (insufficient permissions)`，没有写入。
- 使用 `sudo` 运行 `printgpt --noreconnect` 成功：加载 DA，读出 eMMC 信息和分区表。分区布局见 [gpt-layout.md](gpt-layout.md)。

## 5. 完整备份（只读）

- `rl` 读取全部分区，约 2 小时，期间保持 USB 连接。
- 结果：27 个分区加 `gpt.bin`、`gpt_backup.bin`。`userdata` 大小与 GPT 声明一致（0x43f80000 字节）。
- 再用 `r preloader --parttype boot1/boot2` 读取两个 2 MiB 的 preloader 引导区。

### 遇到的问题

- 第二步第一条命令报错：`Couldn't detect partition: preloader`。原因是命令在粘贴时被换行截断，`--parttype=boot1` 变成了单独的命令，于是 mtkclient 在用户分区中查找 `preloader`。
- 修正：把命令写在同一行，使用 `--parttype boot1`（空格，不用等号）。修正后两条命令都成功。

## 6. 校验

- 对所有备份文件计算 SHA-256（本地保存，不公开）。
- 文件大小与 GPT 和 preloader 预期一致。

## 操作约定

- 所有读取都使用 `--noreconnect`，每条命令前重新插拔设备：拔线 → 运行命令 → 等待 `Waiting for PreLoader VCOM` → 按住音量加插入 USB。
- 备份完成后没有开机，没有做任何写入。
