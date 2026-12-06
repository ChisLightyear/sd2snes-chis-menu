# Original sd2snes menus

**English** · [简体中文](README.zh-CN.md) · [Repository home](../README.md)

Classic 8px, Classic 12px and Chis 12px each come in fixed Chinese and English editions. Each 3 MiB ROM includes its fonts, and the English editions can also display supported Chinese filenames. The large-font editions use 6×12 Latin glyphs and 12×12 Chinese glyphs.

## Download and install

Download `sfc-menu-v0.2.0.zip` from [v0.2.0](https://github.com/ChisLightyear/sd2snes-chis-menu/releases/download/v0.2.0/sfc-menu-v0.2.0.zip). Open `original/` in the archive, or choose a single ROM from the table. Back up the existing menu, rename the ROM to `m3nu.bin` or `menu.bin` as required by your firmware, and place it in the original menu directory. The firmware must support the original menu protocol, address layout and full 3 MiB image.

The archive includes the original 8px and 12px font files in `original/fonts/`. To use the menu, select a ROM with the font already embedded.

<details>
<summary>ROMs and screenshots for all six editions</summary>

| Edition | File browser | Settings |
| --- | --- | --- |
| [Classic 8px · Chinese](roms/Original-8px-ZH.bin) | <a href="../images/screenshots/Original-8px-ZH-main.png"><img src="../images/screenshots/Original-8px-ZH-main.png" alt="Classic 8px · Chinese · file browser" width="320"></a> | <a href="../images/screenshots/Original-8px-ZH-settings.png"><img src="../images/screenshots/Original-8px-ZH-settings.png" alt="Classic 8px · Chinese · settings" width="320"></a> |
| [Classic 8px · English](roms/Original-8px-EN.bin) | <a href="../images/screenshots/Original-8px-EN-main.png"><img src="../images/screenshots/Original-8px-EN-main.png" alt="Classic 8px · English · file browser" width="320"></a> | <a href="../images/screenshots/Original-8px-EN-settings.png"><img src="../images/screenshots/Original-8px-EN-settings.png" alt="Classic 8px · English · settings" width="320"></a> |
| [Classic 12px · Chinese](roms/Original-12px-ZH.bin) | <a href="../images/screenshots/Original-12px-ZH-main.png"><img src="../images/screenshots/Original-12px-ZH-main.png" alt="Classic 12px · Chinese · file browser" width="320"></a> | <a href="../images/screenshots/Original-12px-ZH-settings.png"><img src="../images/screenshots/Original-12px-ZH-settings.png" alt="Classic 12px · Chinese · settings" width="320"></a> |
| [Classic 12px · English](roms/Original-12px-EN.bin) | <a href="../images/screenshots/Original-12px-EN-main.png"><img src="../images/screenshots/Original-12px-EN-main.png" alt="Classic 12px · English · file browser" width="320"></a> | <a href="../images/screenshots/Original-12px-EN-settings.png"><img src="../images/screenshots/Original-12px-EN-settings.png" alt="Classic 12px · English · settings" width="320"></a> |
| [Chis 12px · Chinese](roms/Chis-12px-ZH.bin) | <a href="../images/screenshots/Chis-12px-ZH-main.png"><img src="../images/screenshots/Chis-12px-ZH-main.png" alt="Chis 12px · Chinese · file browser" width="320"></a> | <a href="../images/screenshots/Chis-12px-ZH-settings.png"><img src="../images/screenshots/Chis-12px-ZH-settings.png" alt="Chis 12px · Chinese · settings" width="320"></a> |
| [Chis 12px · English](roms/Chis-12px-EN.bin) | <a href="../images/screenshots/Chis-12px-EN-main.png"><img src="../images/screenshots/Chis-12px-EN-main.png" alt="Chis 12px · English · file browser" width="320"></a> | <a href="../images/screenshots/Chis-12px-EN-settings.png"><img src="../images/screenshots/Chis-12px-EN-settings.png" alt="Chis 12px · English · settings" width="320"></a> |

</details>

## Sources and build

[src/](src/) contains the six standalone assembly projects, shared code in `common/`, and sources for the three styles. [fonts/](fonts/) contains the font inputs and border glyphs. The changes dated 2026-11-12 cover Chinese text rendering, theme layout and fixed-language initialization.

Install Python 3.12 or later and [snescom / sneslink 1.8.1.1](https://bisqwit.iki.fi/src/arch/snescom-1.8.1.1.tar.gz). Run the commands below from `original/`. The first builds all six editions, while the second builds only the English Classic 12px menu.

```sh
python ../build.py
python ../build.py --variant original_12px --language en
```

On Windows, the build uses WSL. Set `--wsl-distro` to choose a distribution and `--snescom` or `--sneslink` to specify tool paths. Output is written to `build/` at the repository root.

## Credits and license

Thanks to the authors, maintainers and contributors of [sd2snes](https://github.com/mrehkopf/sd2snes). These menus are based on SD2SNES MENU v1.11.2 at [cf7e21d](https://github.com/mrehkopf/sd2snes/commit/cf7e21d7a5978fcd74981d71c3cfbf6e982a4dd1). Special thanks to **tiki**, author of the small- and large-font Chinese versions of the Spanish menu, for sharing ideas.

The 8px Chinese glyphs come from [Fusion Pixel Font](https://github.com/TakWolf/fusion-pixel-font) and its upstream font authors. The 12px glyphs use M+ HZK, Copyright (c) 2020, op. The menu code follows [GPLv2](../LICENSE). Fonts and other third-party materials retain their own [notices](../LICENSES/).
