# RD Workflow Agent · 免环境本地研发智能体工作台（体验分发版）

一个基于 **单一 DeepSeek 模型 + 分级思考强度 + 动态 Orchestrator 子角色调度** 的本地研发工作流 Agent 控制台。无需安装 Node.js、无需配置开发环境，解压后双击即可在本地浏览器体验完整的多轮对话探索、隔离开发、独立盲审与 Playwright 端到端页面验收。

## 演示录屏

> 下图展示了从「只读探索方案 → 人工确认规划 → Git Worktree 隔离编码 → 独立只读盲审 PASS → Playwright 交互验收与 Diff/截图查看」的完整交互流程演示（为加快演示节奏，录屏中模型流式响应由本地模拟接口驱动，其余 Worktree、文件改动、Diff 与 Playwright 均为真实执行；实际使用填入 DeepSeek 或中转站 API Key 即可真模型运行）：

![RD Workflow Agent 演示录屏](./assets/demo.gif)

- 📹 [查看 / 下载高清 MP4 演示录屏（1200×740，569 KB）](./assets/demo.mp4)

## 便携版下载（v0.2.0）

内置官方便携版 Node.js 24 与精简离线运行时，支持 Windows / macOS 双击启动：

| 平台 | 文件名 | 大小 | 下载链接 |
| --- | --- | --- | --- |
| **Windows (x64)** | `rd-workflow-agent-windows-x64.zip` | 39.1 MB | [点击下载 Windows 便携版](https://github.com/niniliwei/rd-workflow-agent-releases/releases/download/v0.2.0/rd-workflow-agent-windows-x64.zip) |
| **macOS (Apple Silicon)** | `rd-workflow-agent-macos-arm64.zip` | 43.5 MB | [点击下载 macOS 便携版](https://github.com/niniliwei/rd-workflow-agent-releases/releases/download/v0.2.0/rd-workflow-agent-macos-arm64.zip) |

- 全部发布文件与 SHA-256 校验值见：[Releases · v0.2.0](https://github.com/niniliwei/rd-workflow-agent-releases/releases/tag/v0.2.0) / [`SHA256SUMS.txt`](./SHA256SUMS.txt)

## 核心特性

1. **动态 Orchestrator 按需编排（非写死流水线）**：
   - 主会话本身即总控协调器，简单聊天、方案讨论、代码只读探索直接答复，不启动多余流程；
   - 需要动手时按需派发独立子角色：`Worker`（编码/运维）、`Blind Reviewer`（独立只读盲审）、`E2E Tester`（测试与 Playwright 浏览器验收）与 `Ask User`（缺信息时暂停弹窗向人确认，不扣返修次数）。
2. **单一模型分级推理**：
   - 默认支持 `deepseek-flash`（也兼容任意 OpenAI 格式的企业内部中转站），可按角色独立调节思考强度（如总控 `high` / 编码 `high` / 盲审 `high` / 测试 `low`）。
3. **工程级隔离与安全护栏**：
   - **Git Worktree 懒隔离**：Git 仓库仅在真正修改源码时自动创建独立分支和 worktree，不动主工作区，完成后支持下载 `.patch` 或一键清理；同时支持普通非 Git 目录；
   - **盲审真隔离**：独立盲审角色在全新只读会话中运行，只看需求、验收清单与真实 `diff`，不接触开发者聊天与自评，只拦 P0/P1 阻塞缺陷；
   - **独立浏览器预览与有头开关**：Playwright 测试仅访问本轮临时启动的独立本地端口（绝不干扰用户既有服务），输入框上方提供常驻 **「显示测试浏览器」** 开关，支持无头回归与有头弹窗实况观看，并在环境缺失或页面失败时明确区分提示；
   - **密钥仅存内存**：页面配置的 API Key 仅驻留当前浏览器内存，绝不写入 `localStorage` 或磁盘。

## 三步快速上手

1. **下载并解压**上方对应系统的便携压缩包到本地任意目录；
2. **双击启动**：
   - Windows：双击 `启动控制台-Windows.bat`
   - macOS：双击 `启动控制台-macOS.command`（首次若遇系统安全拦截，请右键「打开」或在终端执行 `xattr -dr com.apple.quarantine .`）
3. **打开浏览器** `http://127.0.0.1:3000`：
   - 点击右上角模型配置，填入 DeepSeek 官方（默认 `https://api.deepseek.com`）或兼容中转地址与 API Key；
   - 在输入框上方选择任意本地项目目录（普通目录或 Git 仓库均可），即可开始对话、测试或开发。

📖 **完整图文操作与常见问题排查请阅读：[使用说明文档（USAGE.md）](./USAGE.md)**
