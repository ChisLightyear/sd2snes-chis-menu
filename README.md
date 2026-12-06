# Chis SFC Menu / 起司 SFC 菜单

Chinese localization and Chis themes for [Original](original/) and [Plus](plus/).

原版和 Plus 的菜单、字库与使用说明分目录存放。展开对应版本即可查看截图。

<details>
<summary><strong>Original · sd2snes v1.11.2 / 原版菜单</strong></summary>

Six fixed-language ROMs cover the classic 8px, classic 12px and Chis 12px menus in English and Chinese. Each 3 MiB ROM includes its font. [Menu ROMs](original/roms/) · [v0.1.1 download](https://github.com/ChisLightyear/sd2snes-chis-menu/releases/tag/v0.1.1) · [Installation, sources and credits](original/README.md)

原版小字、原版大字与起司娘大字各有中、英文两版。每份 ROM 为 3 MiB，内置字库，英文版也可显示字库覆盖的中文文件名。

<a name="截图预览"></a>

## 截图预览 / Screenshots

| 版本 / Version | 主界面 / File browser | 设置菜单 / Settings |
| --- | --- | --- |
| 原版小字 · 中文<br>Original 8px · Chinese | <a href="images/screenshots/Original-8px-ZH-main.png"><img src="images/screenshots/Original-8px-ZH-main.png" alt="主界面 / File browser" width="320"></a> | <a href="images/screenshots/Original-8px-ZH-settings.png"><img src="images/screenshots/Original-8px-ZH-settings.png" alt="设置菜单 / Settings" width="320"></a> |
| 原版小字 · 英文<br>Original 8px · English | <a href="images/screenshots/Original-8px-EN-main.png"><img src="images/screenshots/Original-8px-EN-main.png" alt="主界面 / File browser" width="320"></a> | <a href="images/screenshots/Original-8px-EN-settings.png"><img src="images/screenshots/Original-8px-EN-settings.png" alt="设置菜单 / Settings" width="320"></a> |
| 原版大字 · 中文<br>Original 12px · Chinese | <a href="images/screenshots/Original-12px-ZH-main.png"><img src="images/screenshots/Original-12px-ZH-main.png" alt="主界面 / File browser" width="320"></a> | <a href="images/screenshots/Original-12px-ZH-settings.png"><img src="images/screenshots/Original-12px-ZH-settings.png" alt="设置菜单 / Settings" width="320"></a> |
| 原版大字 · 英文<br>Original 12px · English | <a href="images/screenshots/Original-12px-EN-main.png"><img src="images/screenshots/Original-12px-EN-main.png" alt="主界面 / File browser" width="320"></a> | <a href="images/screenshots/Original-12px-EN-settings.png"><img src="images/screenshots/Original-12px-EN-settings.png" alt="设置菜单 / Settings" width="320"></a> |
| 起司娘大字 · 中文<br>Chis 12px · Chinese | <a href="images/screenshots/Chis-12px-ZH-main.png"><img src="images/screenshots/Chis-12px-ZH-main.png" alt="主界面 / File browser" width="320"></a> | <a href="images/screenshots/Chis-12px-ZH-settings.png"><img src="images/screenshots/Chis-12px-ZH-settings.png" alt="设置菜单 / Settings" width="320"></a> |
| 起司娘大字 · 英文<br>Chis 12px · English | <a href="images/screenshots/Chis-12px-EN-main.png"><img src="images/screenshots/Chis-12px-EN-main.png" alt="主界面 / File browser" width="320"></a> | <a href="images/screenshots/Chis-12px-EN-settings.png"><img src="images/screenshots/Chis-12px-EN-settings.png" alt="设置菜单 / Settings" width="320"></a> |

</details>

<details>
<summary><strong>Plus · sd2snes+ 2.19 / Plus 菜单</strong></summary>

The standard and Chis editions use the same CF12 font and language resources. On the PSRAM VF407 running MoriLoader, copy [menus/](plus/menus/) and [lang/](plus/lang/) into the TF card’s `SD2SENS-CHIS/` directory. Both editions were tested on release 6 for first-boot clock setup, saving with A and returning to the file browser after a restart.

普通版 `Plus-2.19.bin` 和起司娘版 `Chis-Cream-Plus.bin` 共用大字字库。在使用 MoriLoader 的 PSRAM VF407 上，将两份菜单放入 `SD2SENS-CHIS/menus/`，配套资源放入同级的 `lang/`。两版均已在第 6 版 MCU 固件上验证首屏校时和按 A 保存，重启后直接进入文件列表。

| File browser / 文件列表 | Clock setup / 首屏校时 |
| --- | --- |
| <a href="plus/images/browser.png"><img src="plus/images/browser.png" alt="Plus file browser / Plus 文件列表" width="320"></a> | <a href="plus/images/clock.png"><img src="plus/images/clock.png" alt="Plus clock setup / Plus 校时界面" width="320"></a> |

[Plus 2.19 upstream](https://github.com/ludufre/sd2snes/tree/6867510aba14693543577a87fa161595e1422b42) · [Menu sources / 菜单源码](plus/src/)

</details>

[License / 许可](LICENSE) · [Font notices / 字体署名](LICENSES/)
