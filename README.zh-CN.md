# 起司 SFC 菜单

[English](README.md) · **简体中文**

这里收录 sd2snes 原版和 Plus 的中文菜单及起司娘主题。展开对应版本即可选择 ROM、查看安装说明和截图。

**[下载 sfc-menu-v0.2.0.zip](https://github.com/ChisLightyear/sd2snes-chis-menu/releases/download/v0.2.0/sfc-menu-v0.2.0.zip)**。内含 Original 和 Plus 的小字、大字菜单，以及配套字体。

<details>
<summary><strong>Original · sd2snes 原版菜单 1.11.2</strong></summary>

六份 ROM 各为 3 MiB，内置字库。下表的版本名直接链接到对应 ROM。 [下载菜单包](https://github.com/ChisLightyear/sd2snes-chis-menu/releases/download/v0.2.0/sfc-menu-v0.2.0.zip) · [安装、构建与鸣谢](original/README.zh-CN.md)

<a name="截图预览--screenshots"></a>
<a name="截图预览"></a>

| 菜单版本 | 文件列表 | 设置菜单 |
| --- | --- | --- |
| [原版小字 · 中文](original/roms/Original-8px-ZH.bin) | <a href="images/screenshots/Original-8px-ZH-main.png"><img src="images/screenshots/Original-8px-ZH-main.png" alt="原版小字 · 中文 · 文件列表" width="320"></a> | <a href="images/screenshots/Original-8px-ZH-settings.png"><img src="images/screenshots/Original-8px-ZH-settings.png" alt="原版小字 · 中文 · 设置" width="320"></a> |
| [原版小字 · 英文](original/roms/Original-8px-EN.bin) | <a href="images/screenshots/Original-8px-EN-main.png"><img src="images/screenshots/Original-8px-EN-main.png" alt="原版小字 · 英文 · 文件列表" width="320"></a> | <a href="images/screenshots/Original-8px-EN-settings.png"><img src="images/screenshots/Original-8px-EN-settings.png" alt="原版小字 · 英文 · 设置" width="320"></a> |
| [原版大字 · 中文](original/roms/Original-12px-ZH.bin) | <a href="images/screenshots/Original-12px-ZH-main.png"><img src="images/screenshots/Original-12px-ZH-main.png" alt="原版大字 · 中文 · 文件列表" width="320"></a> | <a href="images/screenshots/Original-12px-ZH-settings.png"><img src="images/screenshots/Original-12px-ZH-settings.png" alt="原版大字 · 中文 · 设置" width="320"></a> |
| [原版大字 · 英文](original/roms/Original-12px-EN.bin) | <a href="images/screenshots/Original-12px-EN-main.png"><img src="images/screenshots/Original-12px-EN-main.png" alt="原版大字 · 英文 · 文件列表" width="320"></a> | <a href="images/screenshots/Original-12px-EN-settings.png"><img src="images/screenshots/Original-12px-EN-settings.png" alt="原版大字 · 英文 · 设置" width="320"></a> |
| [起司娘大字 · 中文](original/roms/Chis-12px-ZH.bin) | <a href="images/screenshots/Chis-12px-ZH-main.png"><img src="images/screenshots/Chis-12px-ZH-main.png" alt="起司娘大字 · 中文 · 文件列表" width="320"></a> | <a href="images/screenshots/Chis-12px-ZH-settings.png"><img src="images/screenshots/Chis-12px-ZH-settings.png" alt="起司娘大字 · 中文 · 设置" width="320"></a> |
| [起司娘大字 · 英文](original/roms/Chis-12px-EN.bin) | <a href="images/screenshots/Chis-12px-EN-main.png"><img src="images/screenshots/Chis-12px-EN-main.png" alt="起司娘大字 · 英文 · 文件列表" width="320"></a> | <a href="images/screenshots/Chis-12px-EN-settings.png"><img src="images/screenshots/Chis-12px-EN-settings.png" alt="起司娘大字 · 英文 · 设置" width="320"></a> |

</details>

<details>
<summary><strong>Plus · sd2snes+ 2.19 普通版与起司娘版</strong></summary>

经典版使用蓝色界面，起司娘版使用奶油色背景和起司娘头像。两种样式都有小字和大字版。

| 字号 | 经典版 | 起司娘版 |
| --- | --- | --- |
| 小字 · 8px | [Plus-2.19-8px.bin](plus/8px/Plus-2.19-8px.bin) | [Chis-Cream-Plus-8px.bin](plus/8px/Chis-Cream-Plus-8px.bin) |
| 大字 · 12px | [Plus-2.19.bin](plus/menus/Plus-2.19.bin) | [Chis-Cream-Plus.bin](plus/menus/Chis-Cream-Plus.bin) |

解压下载包，打开 `plus/8px/` 或 `plus/12px/`。先备份旧菜单，把选好的 ROM 改成原菜单文件名（`menu.bin` 或 `m3nu.bin`）放回原位置。把同一字号目录中 `lang/` 的文件复制到 SD 卡的 `sd2snes/lang/`，同名文件选覆盖。起司娘小字版附有 `Chis-Cream.thm`，卡上已启用其他皮肤时，可在菜单中选它切换。

**大字版截图**

| 菜单 ROM | 文件列表 | 校时或设置 |
| --- | --- | --- |
| [Plus 普通版](plus/menus/Plus-2.19.bin) | <a href="plus/images/browser.png"><img src="plus/images/browser.png" alt="普通版文件列表" width="320"></a> | <a href="plus/images/clock.png"><img src="plus/images/clock.png" alt="普通版校时" width="320"></a> |
| [Plus 起司娘版](plus/menus/Chis-Cream-Plus.bin) | <a href="plus/images/chis-browser.png"><img src="plus/images/chis-browser.png" alt="起司娘文件列表" width="320"></a> | <a href="plus/images/chis-settings.png"><img src="plus/images/chis-settings.png" alt="起司娘设置菜单" width="320"></a> |

[菜单源码与构建说明](plus/src/README.zh-CN.md) · [sd2snes+ 2.19](https://github.com/ludufre/sd2snes/tree/6867510aba14693543577a87fa161595e1422b42/snes)

</details>

[许可](LICENSE) · [字体署名](LICENSES/)
