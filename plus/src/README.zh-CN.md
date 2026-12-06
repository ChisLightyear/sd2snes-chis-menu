# Plus 菜单源码

[English](README.md) · **简体中文** · [仓库首页](../../README.zh-CN.md)

以 [sd2snes+ 2.19](https://github.com/ludufre/sd2snes/tree/6867510aba14693543577a87fa161595e1422b42/snes) 提交 `6867510` 的 `snes/` 为基础，在工作副本中覆盖 [standard/](standard/) 的内容。构建起司娘版时，再覆盖 [chis/](chis/) 中的三个主题文件。

使用 GNU Make、Python 3、C 预处理器和 snescom/sneslink 1.8.1.1，在准备好的 `snes/` 目录运行以下命令。五份语言表作为汇编输入提供，其中包括起司娘主题的渐变数据。

```sh
make -o const_lang.a65 -o const_lang_str.a65 -o const_lang_tab.a65 -o const_lang_cjk.a65 -o const_lang_fm.a65 m3nu.bin
```

输出文件为 `m3nu.bin`。在 MoriLoader 上，按[对应版本](../menus/)命名菜单，搭配 [lang/](../lang/) 里的资源使用。字体声明见 [LICENSES/](../../LICENSES/)。
