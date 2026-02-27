# Rust 概念速览

便于对照本工程目录与代码时理解常用术语。

| 概念 | 说明 |
|------|------|
| **Cargo** | Rust 的包管理与构建工具，相当于 npm + 构建脚本。`Cargo.toml` 定义依赖与元数据，`cargo build` / `cargo run` / `cargo test` 执行构建、运行、测试。 |
| **crate** | 一个 Rust 包。库的根是 `src/lib.rs`，可执行程序的根是 `src/main.rs`。本仓库里 `ai-gateway`、`telemetry`、`mock-server` 等各自是一个 crate。 |
| **mod** | 模块。一个文件就是一个 mod（如 `error/api.rs` 对应 `mod api`）；一个目录则通过该目录下的 `mod.rs` 定义子模块。 |
| **pub mod** | 对外可见的模块；没有 `pub` 则只在当前 crate 内可见。 |
| **workspace** | 在根 `Cargo.toml` 里用 `[workspace]` 把多个 crate 放在一起，共享依赖版本和构建配置。 |
| **Tower** | Rust 里常用的「中间件 + 服务」抽象。每个中间件是一个 `Layer`，包装内层 `Service`；请求依次经过各层，和 Node 的 middleware 链类似。 |
| **axum** | 基于 Tower 的 Web 框架，本工程用其构建 HTTP 路由与 handler。 |
| **trait** | 类似其他语言里的接口（interface），定义一组方法，类型实现 trait 后即可多态使用。 |

结合本工程：**Cargo** 管理整个 workspace；**ai-gateway** 是主 crate，**main.rs** 是入口；**app.rs** 用 **Tower** 搭中间件栈；各 **mod** 按功能分布在 `config`、`router`、`dispatcher` 等目录下。
