# Plus menu sources

**English** · [简体中文](README.zh-CN.md) · [Repository home](../../README.md)

## Small font (8px)

Overlay the save-state changes from [8px/standard/](8px/standard/) on the upstream Plus 2.19 `snes/` sources. The Chis header, palette and backgrounds are in [8px/chis/](8px/chis/). The distributed ROM uses the 2.19 release image with the save-state changes applied. Chis Cream also replaces the corresponding graphics regions.

## Large font (12px)

Start with the `snes/` directory from [sd2snes+ 2.19](https://github.com/ludufre/sd2snes/tree/6867510aba14693543577a87fa161595e1422b42/snes), commit `6867510`. In a working copy, overlay the files from [standard/](standard/). For Chis Cream, then overlay the three theme files from [chis/](chis/).

Use GNU Make, Python 3, the C preprocessor, and snescom/sneslink 1.8.1.1. Run this command in the prepared `snes/` directory. The five language tables are supplied as assembly inputs, including the Chis theme’s gradient data.

```sh
make -o const_lang.a65 -o const_lang_str.a65 -o const_lang_tab.a65 -o const_lang_cjk.a65 -o const_lang_fm.a65 m3nu.bin
```

The build produces `m3nu.bin`. The [prebuilt menus](../menus/) and [matching fonts](../lang/) are available separately. See [LICENSES/](../../LICENSES/) for font notices.
