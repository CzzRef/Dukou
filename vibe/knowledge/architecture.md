# Dukou 工程结构

渡口是 macOS 上的本地聊天记录转发工具。分享扩展负责接收，菜单栏 App 负责暂存和发送。后续界面优化先以当前仓的原生分享行为为准。

- [SwiftPM manifest](../../Package.swift)。目标平台为 macOS 14+。
- [Sources](../../Sources)。包含 `DukouApp`、`DukouShare`、`DukouShareTargetsHost` 和共用 `DukouCore`。
- [Scripts](../../Scripts)。拥有 App 组装、安装以及发布检查入口。
- [Tests](../../Tests)。保存既有 SwiftPM 测试。
