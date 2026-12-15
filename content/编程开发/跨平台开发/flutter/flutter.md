# flutter

> 归属：[框架](./框架.md)

## 速览

| 项 | 说明 |
|----|------|
| 定位 | Google 开源 UI 工具包，支持移动、Web、桌面、嵌入式 |
| 核心 | 组件（Widget）构建 UI，现代响应式框架 |
| IDE | Android Studio / Visual Studio Code |
| 文档 | [flutterchina.club/technical-overview](https://flutterchina.club/technical-overview/) · [jspang.com/article/41](https://jspang.com/article/41) |

## 常用命令

```bash
flutter doctor
flutter package get
```

Flutter 报 `Cannot run with sound null safety`：Android Studio → **Run** → **Edit Configurations** → **Add Additional Run args** → `--no-sound-null-safety`

## 说明 · 框架对比（笔记摘录）

参考：[myzaker 对比文](http://www.myzaker.com/article/60efe2a38e9f09569529193c)

- **layui**：国人 2016 开源轻量前端，原生 html/css/js；为服务端程序员量身定做，无需复杂前端工具配置；类 AMD 模块化；易上手但功能不完善，交互仍靠 DOM
- **easyui**：功能更完善但非开源；easyui = jquery + html4（后台管理界面）
- **bootstrap**：成熟完善，响应式更好；bootstrap = jquery + html5；PC + 移动端兼顾；强交互站点（如商城）前后端分离时 layui 更合适
- **vue**：渐进式 JS 框架，核心只关注视图层；双向绑定；数据驱动 + 组件化；结合 webpack 等打包发布
- **react**：轻量 UI 库，组件化、声明式、函数式；生态如 Ant Design；React Native
- **flutter**：Google 开源 UI 工具包；Widget 构建 UI；Google I/O'19 发布 Jetpack Compose，declarative UI 在移动端应用增多
- **SwiftUI**（mac）：Apple declarative UI，iOS/iPadOS/macOS/watchOS/tvOS；Xcode 深度优化，代码量低于 Flutter，可定制性较弱
