# MIT 许可证与 crates.io 发布信息 Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 为 `gpui_xterm` 补充 MIT 许可证、完善 crates.io 发布所需元数据，并完成推送与发布。

**Architecture:** 以最小改动完善 `Cargo.toml` 包元数据，新增 `LICENSE` 与 `README.md` 作为发布必需配套文件，再通过 `cargo check` 与 `cargo package` 验证包可构建、可打包。最后提交、推送并执行 `cargo publish`。

**Tech Stack:** Rust、Cargo、git、crates.io

---

### Task 1: 检查仓库与发布配置

**Files:**
- Modify: `Cargo.toml`
- Create: `docs/plans/2026-03-10-mit-and-crates-release.md`

**Step 1: 检查 git 与远端**

Run: `git status --short --branch && git remote -v`
Expected: 能看到当前分支状态和 `origin` 配置。

**Step 2: 检查当前包元数据**

Run: `sed -n '1,240p' Cargo.toml`
Expected: 确认 `license`、`readme`、`repository`、`homepage`、`documentation`、`keywords`、`categories` 是否缺失。

### Task 2: 补充 MIT 与 crates.io 元数据

**Files:**
- Modify: `Cargo.toml`
- Create: `LICENSE`
- Create: `README.md`

**Step 1: 先写最小必要文件**

为仓库增加 MIT 许可证文本和可用于 crates.io 首页展示的 README。

**Step 2: 更新 Cargo 元数据**

在 `Cargo.toml` 中补充：`license = "MIT"`、`readme`、`repository`、`homepage`、`documentation`、`keywords`、`categories`、`include`。

**Step 3: 保持发布内容最小化**

仅包含源码、许可证、README 与 Cargo 清单，避免无关文件进入 crate 包。

### Task 3: 校验并提交

**Files:**
- Modify: `Cargo.toml`
- Create: `LICENSE`
- Create: `README.md`

**Step 1: 运行构建检查**

Run: `cargo check`
Expected: 退出码 0。

**Step 2: 运行打包检查**

Run: `cargo package --allow-dirty`
Expected: 成功打包并通过本地校验。

**Step 3: 提交改动**

Run: `git add Cargo.toml README.md LICENSE docs/plans/2026-03-10-mit-and-crates-release.md && git commit -m "chore: 补充许可证与发布元数据"`
Expected: 生成中文 Conventional Commits 提交。

### Task 4: 推送并发布

**Files:**
- No file changes

**Step 1: 推送远端**

Run: `git push -u origin master`
Expected: 成功推送。

**Step 2: 发布 crates.io**

Run: `cargo publish`
Expected: 上传成功，crate 在 crates.io 可见。
