# gpui_xterm

`gpui_xterm` 是一个可复用的 GPUI 终端组件，提供接近 xterm 的终端渲染、输入、选择、剪贴板与事件回调能力。

## 特性

- 基于 `alacritty_terminal` 处理终端状态与 ANSI 序列
- 提供可嵌入 GPUI 应用的 `TerminalView`
- 支持键盘输入、鼠标选择、滚动与剪贴板
- 支持标题、铃声、退出、尺寸变化等回调
- 支持颜色主题与基础渲染配置

## 安装

```toml
[dependencies]
gpui-kit = "0.6.0"
gpui_xterm = "0.2.0"
```

## 主要导出

- `TerminalView`
- `TerminalConfig`
- `TerminalState`
- `TerminalRenderer`
- `ColorPalette`
- `GpuiEventProxy`
- `TerminalEvent`

## 许可证

本项目基于 MIT License 发布。详见 `LICENSE`。
