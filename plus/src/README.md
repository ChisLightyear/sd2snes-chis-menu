# Plus menu sources / Plus 菜单源码

Use the [sd2snes+ 2.19 source at commit 6867510](https://github.com/ludufre/sd2snes/tree/6867510aba14693543577a87fa161595e1422b42/snes) as the base. In a working copy of its `snes/` directory, copy the contents of [standard/](standard/) over the upstream files. For the Chis theme, then copy the contents of [chis/](chis/) over the same files.

Use GNU Make, Python 3, the C preprocessor, and snescom/sneslink 1.8.1.1. Run this command in the prepared `snes/` directory. The five language tables are supplied as assembly inputs, including the Chis theme’s gradient data.

```sh
make -o const_lang.a65 -o const_lang_str.a65 -o const_lang_tab.a65 -o const_lang_cjk.a65 -o const_lang_fm.a65 m3nu.bin
```

The build produces `m3nu.bin`. Use [the menu filenames](../menus/) for MoriLoader and install the matching [language resources](../lang/). Font notices are in [LICENSES](../../LICENSES/).

以同一提交的 `snes/` 为基础，把 `standard/` 中的文件覆盖进去。构建起司娘版时，再覆盖 `chis/` 中的三个主题文件。在准备好的 `snes/` 下执行上面的命令，使用随附的五份汇编语言表。生成的 `m3nu.bin` 按对应菜单命名，配套使用 `lang/` 里的资源。
