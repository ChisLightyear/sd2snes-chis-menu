# sd2snes 原版菜单

[English](README.md) · **简体中文** · [仓库首页](../README.zh-CN.md)

原版小字、原版大字和起司娘大字各有固定中文与固定英文两版。语言随 ROM 固定，英文版也能显示字库覆盖的中文文件名。每份 ROM 为 3 MiB。大字版的西文字形为 6×12，汉字为 12×12。

## 下载与安装

从 [v0.2.0](https://github.com/ChisLightyear/sd2snes-chis-menu/releases/download/v0.2.0/sfc-menu-v0.2.0.zip) 下载 `sfc-menu-v0.2.0.zip`，解压后打开 `original/`，或在下表选择单份 ROM。备份现有菜单，然后按固件要求将选用的文件命名为 `m3nu.bin` 或 `menu.bin`，放回原菜单目录。固件须支持原版菜单协议、地址布局和完整的 3 MiB 镜像。

随包的 `original/fonts/` 保存 8px 和 12px 字体原文件。日常使用只需选择菜单 ROM。

<details>
<summary>六个版本的 ROM 和截图</summary>

| 菜单版本 | 文件列表 | 设置菜单 |
| --- | --- | --- |
| [原版小字 · 中文](roms/Original-8px-ZH.bin) | <a href="../images/screenshots/Original-8px-ZH-main.png"><img src="../images/screenshots/Original-8px-ZH-main.png" alt="原版小字 · 中文 · 文件列表" width="320"></a> | <a href="../images/screenshots/Original-8px-ZH-settings.png"><img src="../images/screenshots/Original-8px-ZH-settings.png" alt="原版小字 · 中文 · 设置" width="320"></a> |
| [原版小字 · 英文](roms/Original-8px-EN.bin) | <a href="../images/screenshots/Original-8px-EN-main.png"><img src="../images/screenshots/Original-8px-EN-main.png" alt="原版小字 · 英文 · 文件列表" width="320"></a> | <a href="../images/screenshots/Original-8px-EN-settings.png"><img src="../images/screenshots/Original-8px-EN-settings.png" alt="原版小字 · 英文 · 设置" width="320"></a> |
| [原版大字 · 中文](roms/Original-12px-ZH.bin) | <a href="../images/screenshots/Original-12px-ZH-main.png"><img src="../images/screenshots/Original-12px-ZH-main.png" alt="原版大字 · 中文 · 文件列表" width="320"></a> | <a href="../images/screenshots/Original-12px-ZH-settings.png"><img src="../images/screenshots/Original-12px-ZH-settings.png" alt="原版大字 · 中文 · 设置" width="320"></a> |
| [原版大字 · 英文](roms/Original-12px-EN.bin) | <a href="../images/screenshots/Original-12px-EN-main.png"><img src="../images/screenshots/Original-12px-EN-main.png" alt="原版大字 · 英文 · 文件列表" width="320"></a> | <a href="../images/screenshots/Original-12px-EN-settings.png"><img src="../images/screenshots/Original-12px-EN-settings.png" alt="原版大字 · 英文 · 设置" width="320"></a> |
| [起司娘大字 · 中文](roms/Chis-12px-ZH.bin) | <a href="../images/screenshots/Chis-12px-ZH-main.png"><img src="../images/screenshots/Chis-12px-ZH-main.png" alt="起司娘大字 · 中文 · 文件列表" width="320"></a> | <a href="../images/screenshots/Chis-12px-ZH-settings.png"><img src="../images/screenshots/Chis-12px-ZH-settings.png" alt="起司娘大字 · 中文 · 设置" width="320"></a> |
| [起司娘大字 · 英文](roms/Chis-12px-EN.bin) | <a href="../images/screenshots/Chis-12px-EN-main.png"><img src="../images/screenshots/Chis-12px-EN-main.png" alt="起司娘大字 · 英文 · 文件列表" width="320"></a> | <a href="../images/screenshots/Chis-12px-EN-settings.png"><img src="../images/screenshots/Chis-12px-EN-settings.png" alt="起司娘大字 · 英文 · 设置" width="320"></a> |

</details>

## 源码与构建

[src/](src/) 包含六版独立汇编项目、共用代码 `common/` 和三种样式的源文件。[fonts/](fonts/) 保存字库输入和边框字形。2026-11-12 的改动包括中文绘字、主题排版与固定语言初始化。

需要 Python 3.12 或更新版本，以及 [snescom / sneslink 1.8.1.1](https://bisqwit.iki.fi/src/arch/snescom-1.8.1.1.tar.gz)。在 `original/` 目录运行以下命令。第一条构建全部六版，第二条仅构建原版大字英文菜单。

```sh
python ../build.py
python ../build.py --variant original_12px --language en
```

Windows 通过 WSL 调用工具。可用 `--wsl-distro` 选择发行版，用 `--snescom` 和 `--sneslink` 指定工具路径。输出位于仓库根目录的 `build/`。

## 鸣谢与许可

感谢 [sd2snes](https://github.com/mrehkopf/sd2snes) 的作者、维护者和贡献者。菜单基于 SD2SNES MENU v1.11.2，提交为 [cf7e21d](https://github.com/mrehkopf/sd2snes/commit/cf7e21d7a5978fcd74981d71c3cfbf6e982a4dd1)。特别感谢西班牙菜单中文小字与大字版本作者 **tiki** 分享思路。

8px 中文字形来自 [Fusion Pixel Font](https://github.com/TakWolf/fusion-pixel-font) 及其上游字体作者。12px 字形来自 M+ HZK，保留原署名 Copyright (c) 2020, op。菜单派生代码沿用 [GPLv2](../LICENSE)，字体和其他第三方素材的声明见 [LICENSES/](../LICENSES/)。
