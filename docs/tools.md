# 工具与环境

| 项目 | 版本 / 说明 |
|---|---|
| 电脑 | Apple Silicon（arm64），macOS 26.6.2 |
| Python | 3.14.7（Homebrew），可直接运行 mtkclient |
| mtkclient | bkerler/mtkclient，提交 `cd25cf9c1ff6d36e82697ac2c798e69e9cfb78c3` |
| libfuse | macFUSE 5.5.0（`brew install --cask macfuse`） |
| 依赖（CLI） | pyusb、pycryptodome、pycryptodomex、colorama、pyserial、mfusepy、keystone-engine、capstone、unicorn |

## 安装步骤

```bash
git clone https://github.com/bkerler/mtkclient.git
cd mtkclient && git checkout cd25cf9c1ff6d36e82697ac2c798e69e9cfb78c3 && cd ..
python3 -m venv venv
./venv/bin/pip install pyusb pycryptodome pycryptodomex colorama pyserial mfusepy keystone-engine capstone unicorn
brew install --cask macfuse   # 需要管理员权限，安装后可能需要在系统设置中允许扩展
./venv/bin/python mtkclient/mtk.py --help
```

## 常用命令（需要 sudo）

```bash
sudo ./venv/bin/python mtkclient/mtk.py printgpt --noreconnect
sudo ./venv/bin/python mtkclient/mtk.py rl <目录> --noreconnect
sudo ./venv/bin/python mtkclient/mtk.py r preloader <文件> --parttype boot1 --noreconnect
```

- 每条命令前需要重新插拔设备：拔线 → 运行命令 → 等待 `Waiting for PreLoader VCOM` → 按住音量加插入 USB。
- 命令必须写在同一行。`--parttype` 与值之间用空格，不要粘贴换行。

## 常见问题

- `Access denied (insufficient permissions)`：macOS 下需要 sudo。
- `Unable to find libfuse`：安装 macFUSE。
- `Couldn't detect partition: preloader`：通常是 `--parttype` 没有被传入（命令被截断）。
