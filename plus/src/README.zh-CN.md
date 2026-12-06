# Plus 菜单源码

[English](README.md) · **简体中文** · [仓库首页](../../README.zh-CN.md)

## 小字版（8px）

在同一份 Plus 2.19 上游 `snes/` 源码上覆盖 [8px/standard/](8px/standard/) 中的即时存档修改。起司娘小字版的头图、调色板和背景来自 [8px/chis/](8px/chis/)。发行 ROM 沿用 2.19 发行镜像，应用即时存档改动；起司娘版再替换对应图形区域。

## 大字版（12px）

以 [sd2snes+ 2.19](https://github.com/ludufre/sd2snes/tree/6867510aba14693543577a87fa161595e1422b42/snes) 提交 `6867510` 的 `snes/` 为基础，在工作副本中覆盖 [standard/](standard/) 的内容。构建起司娘版时，再覆盖 [chis/](chis/) 中的三个主题文件。

使用 GNU Make、Python 3、C 预处理器和 snescom/sneslink 1.8.1.1，在准备好的 `snes/` 目录运行以下命令。五份语言表作为汇编输入提供，其中包括起司娘主题的渐变数据。

```sh
make -o const_lang.a65 -o const_lang_str.a65 -o const_lang_tab.a65 -o const_lang_cjk.a65 -o const_lang_fm.a65 m3nu.bin
```

构建输出为 `m3nu.bin`。[预编译菜单](../menus/)和[配套字库](../lang/)可直接下载。字体声明见 [LICENSES/](../../LICENSES/)。
