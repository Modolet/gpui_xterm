# Terminal Scroll And Banner Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 修复输入后视图未跟随最新光标的问题，并改善默认 banner 的显示效果，随后完成验证与发布。

**Architecture:** 在 `TerminalView` 输入路径中统一调用滚动到底部逻辑，并在状态/渲染层修正布局数据与默认参数，使 banner 在通用终端渲染路径下更稳定。优先使用可验证的状态与布局测试，避免脆弱截图测试。

**Tech Stack:** Rust, gpui, alacritty_terminal, cargo test, cargo check

---

### Task 1: 为输入滚动补失败测试

**Files:**
- Modify: `src/view.rs`
- Modify: `src/state.rs`

**Step 1: 写失败测试**

- 在现有测试模块中增加一个覆盖“输入后应滚动到最新位置”的测试。

**Step 2: 运行测试确认失败**

Run: `cargo test scroll -- --nocapture`
Expected: 至少一个新增测试失败。

**Step 3: 最小实现**

- 在输入路径后调用统一的滚动到底部辅助方法。
- 如缺失状态接口，则在 `TerminalState` 中补最小必要方法。

**Step 4: 运行测试确认通过**

Run: `cargo test scroll -- --nocapture`
Expected: 新增滚动测试通过。

**Step 5: 提交**

Run: `git commit -am "fix: 修复输入后视图未跟随最新位置"`

### Task 2: 为 banner 布局补失败测试并修复

**Files:**
- Modify: `src/render.rs`
- Modify: `src/view.rs`
- Modify: `src/state.rs`
- Modify: `README.md`
- Modify: `Cargo.toml`

**Step 1: 写失败测试**

- 为布局计算或默认配置增加回归测试，覆盖当前 banner 压缩/错位对应的数据层行为。

**Step 2: 运行测试确认失败**

Run: `cargo test render -- --nocapture`
Expected: 新增布局回归测试失败。

**Step 3: 最小实现**

- 修正字符单元定位或描边偏移算法。
- 如有必要，调整默认 `line_height_multiplier` / `padding` / 其他相关参数。
- 若存在用户可见行为更新，则同步更新 `README.md`。
- 如准备发布新版本，则更新 `Cargo.toml` 版本号。

**Step 4: 运行测试确认通过**

Run: `cargo test render -- --nocapture`
Expected: 布局相关测试通过。

**Step 5: 提交**

Run: `git commit -am "fix: 改进终端横幅渲染效果"`

### Task 3: 完整验证与发布

**Files:**
- Modify: `Cargo.lock`（如版本变化导致）

**Step 1: 完整验证**

Run: `cargo test`
Expected: 全部测试通过。

**Step 2: 构建检查**

Run: `cargo check`
Expected: 成功退出。

**Step 3: 推送代码**

Run: `git push origin HEAD`
Expected: 远端分支更新成功。

**Step 4: 发布 crate**

Run: `cargo publish`
Expected: crates.io 发布成功。

**Step 5: 记录结果**

- 记录发布版本、提交哈希以及验证命令结果。
