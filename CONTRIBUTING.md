# 贡献指南 / Contributing Guide

感谢你有兴趣为 AEGIS 做贡献。无论是报告问题、改进文档还是提交代码，我们都欢迎。

## 报告问题 / Reporting Issues

- **Bug**：请使用 [Bug 报告模板](https://github.com/tcef/aegis-crypto-Community/issues/new?template=bug_report.md)。
- **功能建议**：请使用 [功能请求模板](https://github.com/tcef/aegis-crypto-Community/issues/new?template=feature_request.md)。
- **安全漏洞**：请勿公开报告，见 [SECURITY.md](./SECURITY.md)。

报告问题前，请先搜索已有 Issue，避免重复。

## 开发环境 / Development Environment

- **Rust**：stable toolchain
- **Python**：≥ 3.10（Python SDK 与部署链路）
- **Node.js**：≥ 18（前端，仅 UI 相关改动需要）

## 构建 / Build

```bash
make rust        # 编译 Rust workspace（含 aegis 二进制）
make rust-ui     # 编译含 UI 子命令的 CLI
make python      # 编译并安装 Python SDK（需 maturin）
make frontend    # 构建前端静态资源（需 npm）
```

## 测试 / Testing

```bash
cargo test       # 运行全部 Rust 测试
make check       # clippy + 前端类型检查
```

测试规范：

- 测试统一放在 `<crate>/tests/{module}_test.rs`，一个模块一个测试文件；
- 不要在源码 `.rs` 文件内写 `#[test]`。

## 提交规范 / Commit Guidelines

- 一个 PR 只做一件事，主题清晰；
- 提交信息描述「做了什么」与「为什么」；
- 新增或修改公开 API 时，补充对应的 `///` 文档注释；
- 提交前请本地运行相关测试，确保通过。

## 行为准则 / Code of Conduct

参与本项目即表示你同意遵守 [行为准则](./CODE_OF_CONDUCT.md)。
