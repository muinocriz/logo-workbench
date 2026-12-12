# Go × PCB Logo Workbench

基于太极构图、融合左侧围棋棋盘与右侧电路板（45° 走线与过孔）的纯静态交互式 SVG 参数工作台。零外部依赖，可直接托管于 GitHub Pages。

## 功能特性

- **实时参数调节**：外轮廓线宽、围棋网格间距/线宽、棋子与过孔（Via）对称联动、主干 45° 转折位置、辅助走线开关及深浅色配色。
- **多场景可读性预览**：支持浅色、深色及双模式并排对比，内置透明棋盘格底纹，以及圆形头像、圆角方形头像、32px / 16px 低分辨率缩略检验。
- **纯净矢量导出**：一键导出 `logo-light.svg`、`logo-dark.svg`、基于 `prefers-color-scheme` 自动切换的 `logo-auto.svg`，或直接复制 SVG 源码。
- **一键重置**：随时恢复原始默认配置。

## 本地运行

直接用浏览器打开 `index.html` 即可，无需安装依赖或构建步骤。

## 在线预览

部署到 GitHub Pages 后访问：`https://muinocriz.github.io/go-pcb-logo-workbench/`