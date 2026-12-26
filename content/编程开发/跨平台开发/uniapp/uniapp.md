# uniapp

> 归属：[框架](./框架.md) · https://uniapp.dcloud.net.cn/

## 速览

| 项 | 说明 |
|----|------|
| 定位 | Vue.js 开发所有前端应用的框架，一套代码发布 iOS、Android、Web、各小程序、快应用 |
| 生态 | DCloud 900 万开发者；阿里小程序工具内置 uni-app；腾讯课堂官方培训课程 |
| 兼容 | 组件和 API 与微信小程序一致，兼容 weex 原生渲染 |
| 技术栈 | Vue 语法、微信小程序 API、内嵌 mpvue |
| 插件 | 开放生态，插件市场；支持 npm、微信小程序自定义组件及 SDK；App 端支持与原生混合编码 |

## 说明 · uniapp 框架

- **HTML5Plus**：跨 iOS/Android 的 JS 增强引擎，大量 JS 跨端 API
- **nvue**（native vue）：WebView 渲染 + 原生渲染双引擎，集成 weex；在 weex 上补充 uni 的 JS API
  - 小程序多数场景性能较好；左右拖拽长列表等 WebView 吃力的场景可用 nvue
  - nvue 性能高，但 App 不能完整用 nvue 开发（否则无法编译到小程序，坑多）；适合局部使用
- **renderjs**：引入 Web 库
- **native js**：将 OS 原生对象映射为 JS 对象，在 JS 里写原生代码；系统底层 API 多，不能都封装到 H5+
  - 区分 iOS 和 Android，非跨平台，需分平台开发（如 Android 调用原生接口拨打电话）
- **uni iOS SDK / uni Android SDK**：部分交互对性能要求极高，不适合 JS 运行（如摄像头实时滤镜）
- **条件编译**：支持 H5 专有 API、各公司小程序通用插件及 API

## 说明 · 开发环境

- **HBuilderX**
- **Vue-cli**
  - HBuilderX 为 uni-app 做了大量优化；其他 IDE 可用但未专门优化
  - 其他 IDE 没有 uni-app 的 app 和 uniCloud 运行、调试工具 — 开发 app 和 uniCloud 须用 HBuilderX
  - 其他 IDE 没有内置 uni-app 编译器，只能把编译器装在项目下（cli 项目格式）
- **cli 创建的项目**：传统 node 项目结构；工程代码在 `src`，编译器在项目下，编译结果在 `dist`
- **HBuilderX 可视化创建的项目**：免 node 开发概念；工程代码在项目目录，编译器在 HBuilderX 目录而非项目下，编译结果在 `unpackage`
  - 底层仍调用 npm 的 run、build 等命令；编译器不在项目下而在 HBuilderX 目录
  - 一个开发者有多个 uni-app 项目，每项目下放编译器不合理：创建慢、占磁盘（编译器数万个文件）、升级麻烦
  - 免 node 开发：编译器在小程序开发工具里，创建项目时不在项目下带编译器（小程序也要把 wxml 等编译为 js）
