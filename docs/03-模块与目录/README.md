# 03 - 模块与目录

目标：按「主程序结构 → 请求链路各模块 → 类型/错误/工具 → 子库与其它目录」理清代码组织，便于查找与修改。

| 文档 | 说明 |
|------|------|
| [主程序结构](主程序结构.md) | `ai-gateway/` 入口、配置、应用状态、app 与中间件栈 |
| [端点与映射](端点与映射.md) | endpoints、mappings、各厂商形态 |
| [中间件与路由](中间件与路由.md) | middleware、router、策略与发现 |
| [发现与转发](发现与转发.md) | discover、dispatcher、store、control_plane、logger |
| [类型错误与工具](类型错误与工具.md) | types、error、utils、metrics、tests |
| [子库与其它目录](子库与其它目录.md) | crates、infrastructure、scripts、benchmarks、examples |

可按「先主程序结构，再按请求走向看端点→中间件→路由→发现→转发」的顺序阅读。
