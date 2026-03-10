# gpui_xterm crates.io 发布执行计划

1. 检查现有清单、仓库地址与文档现状。
2. 修改 `Cargo.toml`：将 `license` 改为 `MIT`，补齐发布元数据。
3. 新增 `LICENSE`，内容使用标准 MIT 文本。
4. 如缺少 `README.md`，新增精简说明、安装方式与仓库链接。
5. 运行 `cargo check` 验证编译通过。
6. 运行 `cargo package` 验证发布包可构建。
7. 检查 `git diff`，确认仅包含本次发布所需变更。
8. 使用中文 Conventional Commits 提交。
9. 推送到 `origin`。
10. 执行 `cargo publish` 发布。
