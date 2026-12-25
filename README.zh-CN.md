# macOS 主题

[English](README.md)

macOS 原生外观：系统蓝，朴素的侧边栏，页面与窗口齐平。

![macOS，浅色](previews/light.png)

![macOS，深色](previews/dark.png)

## 安装

打开 atomd 的**插件市场**，找到 **macOS 主题**，点**安装**，然后在**设置 → 外观 → 主题**里选 **macOS**。浅色和深色跟随系统。

主题只改颜色和窗口框架（侧边栏、标签栏、页面卡片），不运行代码，也不需要任何权限。

## 做一个自己的主题

复制这个仓库，修改 `themes/macos.json`（每个键的含义见[主题指南](https://atomd.ai/docs/dev/theming)），再在 `manifest.json` 和 `nsh.json` 里换成你自己的 `id`。

## 许可

MIT
