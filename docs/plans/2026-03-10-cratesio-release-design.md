# gpui_xterm 发布设计

## 目标
- 将包许可证调整为纯 `MIT`
- 补齐发布到 crates.io 的必要元数据
- 在不改动功能代码的前提下完成校验、提交、推送与发布

## 方案选择
采用最小充分方案：
1. 修改 `Cargo.toml` 中许可证为 `MIT`
2. 新增标准 `LICENSE`
3. 补齐元数据：`repository`、`homepage`、`documentation`、`readme`、`keywords`、`categories`
4. 若仓库缺少 `README.md`，新增简洁说明文档，避免 crates.io 展示信息不足
5. 通过 `cargo check` 与 `cargo package` 验证
6. git 提交后推送到 `origin`
7. 使用 `cargo publish` 发布

## 不做的事
- 不修改运行时功能
- 不扩展 API
- 不新增与发布无关的文档和测试

## 风险与处理
- 若 `cargo package` 报少元数据或清单问题，按报错补齐
- 若本机未配置 crates.io 凭证，发布步骤会失败，需依赖当前环境已有登录态
