# Cherry Blossom QR Code

一个基于 WebGPU 的交互式樱花树与 QR 码动画项目。

## 功能特性

- 🌳 **3D 樱花树渲染** - 使用 WebGPU 渲染精美的 3D 樱花树
- 📷 **QR 码生成** - 动态生成自定义内容的 QR 码
- 🔄 **视图切换** - 支持 3D 樱花树模式与 2D QR 码模式之间平滑过渡
- ✨ **飘落花瓣动画** - 实时渲染樱花花瓣飘落效果
- 📱 **响应式设计** - 自适应不同屏幕尺寸

## 效果展示

### 樱花树模式

![樱花树模式](cherry-blossom-qrcode/imgs/cherry.png)

### 二维码模式

![二维码模式](cherry-blossom-qrcode/imgs/cherry_qrcode.png)

## 技术栈

- **WebGPU** - 高性能图形渲染
- **QRCode.js** - QR 码生成
- **原生 JavaScript** - ES6+ 模块化

## 快速开始

### 前置要求

- Chrome 113+ 或 Edge 113+（支持 WebGPU 的浏览器）

## 使用说明

1. 在底部输入框中输入想要生成 QR 码的内容（默认为 GitHub 链接）
2. 点击输入框聚焦时，视图切换到 2D QR 码模式（便于扫码）
3. 点击输入框外部或按 Tab 键失焦时，视图切换回 3D 樱花树模式

## 项目来源

本项目基于 GitHub 仓库 [enzomanuelmangano/demos](https://github.com/enzomanuelmangano/demos/tree/main/src/animations/cherry-blossom-qrcode) 的实现。

## License

MIT
