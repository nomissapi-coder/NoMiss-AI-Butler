# NoMiss AI 管家（NoMiss AI Butler / nomis AI管家）

> **Windows 10/11（x64 & ARM64 兼容）& macOS Universal（Apple Silicon M1–M4 + Intel）原生轻量桌面工作台 · 最新版 `v2.7.3`**  
> 官方完整图文文档：[https://doc.nomissapi.top/guides/nomiss-ai-butler.html](https://doc.nomissapi.top/guides/nomiss-ai-butler.html) ｜ 官网入口：[https://nomissapi.top](https://nomissapi.top) ｜ 发行包下载：[GitHub Releases (Latest)](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/latest)

**NoMiss AI 管家**（英文名 **NoMiss AI Butler**，用户常检索为 **nomis AI管家** / **nomis.AI 管家** / **nomiss管家**）基于 `Tauri 2 + Rust + React` 原生构建，专为同时使用多款本地 AI 编程 CLI 与桌面客户端的开发者打造——告别手改 `JSON / TOML` 报错与环境变量冲突，一键统一安装、升级、卸载、切换界面语言、配置、测速、测智与无损备份还原。

---

## 核心特性（`v2.7.3`）

1. **一键统一部署与管理 `15` 款主流 AI 编程与对话工具（CLI + 桌面端全量覆盖）**
   - **编程 Agent（13 款）**：`Codex`、`Claude Code`、`Antigravity`、`WorkBuddy`（多模型即时编辑 + 原子同步）、`Grok`、`Gemini CLI`、`DeepSeek Harness`、`OpenCode`、`Hermes Agent`、`OpenClaw`、`Qwen Code`、`Kimi Code`、`Cline`
   - **对话客户端（2 款）**：`Chatbox`、`Cherry Studio`
   - 全量 `15` 款工具均支持桌面客户端与 CLI 命令行独立安装、升级及**安全一键卸载**（可选同步清理 API 配置并自动加密备份）；「国内源」模式下全面覆盖桌面端与 CLI 国内高速加速镜像、实时显示镜像体积与下载速率，并提供 `>= 300 MB` 大安装包磁盘空间预检与下载前确认；「快速接入」与「工具中心」双工作台职责清晰分离，配置切换毫秒级生效并随时支持「切回账号」无损恢复原订阅配置。
2. **Windows & macOS 全平台 `9` 款主流 AI 工具界面语言一键切换与管家双语即时生效**
   - 支持 `Codex`、`Claude Code`、`WorkBuddy`、`DeepSeek Harness`、`Hermes Agent`、`OpenClaw`、`Qwen Code`、`Chatbox`、`Cherry Studio` 界面菜单语言检测与两步安全切换（仅修改工具菜单语言，不触碰提示词与 AI 回复语言），支持全新安装自动预置简体中文及批量切中文；
   - **`v2.7.3` 深度修复 macOS 语言切换**：完善 macOS 管家原生中英文资源声明，在全局设置切换管家界面语言/主题后立即生效；全面适配 `Cherry Studio 2.2+` 的 SQLite 持久化、`OpenClaw` macOS 系统语言首选项、`Codex` 桌面版辅助进程退出等待、`Claude Code` 新旧目录结构与 `Qwen Code` 语言值。
3. **「任务与诊断中心」单任务随时停止与删除，误点下载不再卡死等待**
   - 全局任务队列支持对任意运行中或排队中的下载、安装、升级、卸载与批量切中文任务**单独点击「停止」**，或直接点击**「删除」（停止并移除）**；
   - 停止任务会立即中断多线程分片下载与子进程树，自动清理 `.part` / `.meta` 等临时半成品文件，不阻塞队列中的其他任务；同时保留 1 秒级实时读秒、百分比进度与实时下载速度、3 次断流自动断点续传及本地隐私脱敏后的 AI 诊断自愈。
4. **左下角统一「全局设置」中心、多线程原地自更新与多站点免重登切站**
   - 左侧栏左下角提供「全局设置」入口（快捷键 `Ctrl+,` / `⌘,`），集中管理管家自身中英双语界面、浅色 / 深色 / 跟随系统外观、自定义安装包缓存目录（支持一键迁移或清理旧缓存）、网络代理与工具偏好设置，并内置客服 QQ 与官方售后群二维码及 7 分类问题反馈表单；
   - **多线程极速原地自更新**：支持多节点竞速、4 并发分片下载、强 ETag 与 `SHA-256` 校验及实时速率展示，Windows 安装版优先原地覆盖更新免先卸载再重装；顶栏 `.com` / `.cn` / `.top` 多站点实时测速与免重登切站，一键同步本机已接入工具的 API 地址。
5. **Windows 10 / 11 全系深度适配、macOS Universal 原生轻量与模型测智 / 测速 / 生图 Skill**
   - **Windows 10 / 11（64 位 2004+ / LTSC 2021 / ARM64）**：便携版启动前自动引导补齐 `WebView2` 运行时，按需静默预装 `Visual C++ 2015-2022` 运行库；安装版 ZIP 仅 `6.7 MB`、免安装便携版 `8.9 MB`；
   - **macOS Universal（`.dmg`）**：单包原生兼容 `Apple Silicon (M1–M4)` 与 `Intel`（`19.1 MB`，macOS 11.0+，硬件盐值本地加密，零钥匙串弹窗）；
   - 内置纯 SVG 矢量动态「模型测智」沙箱对比、四协议（`Responses` / `Chat Completions` / `Anthropic Messages` / `Gemini`）真实首字延迟（`TTFT`）与吞吐测试，以及覆盖 `14` 款工具的免 Python 一键生图与改图 Skill。

---

## 最新发行包与 SHA-256 校验（`v2.7.3`）

请前往 [Releases v2.7.3](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/tag/v2.7.3) 或 [官方接入文档](https://doc.nomissapi.top/guides/nomiss-ai-butler.html) 获取国内直连高速下载：

| 平台与形态 | 文件名 | 体积 | SHA-256 |
|---|---|---|---|
| **macOS 通用版（Apple Silicon + Intel）** | `NoMiss-AI-Butler-2.7.3-universal.dmg` | `19.1 MB` | `B4E1E0763328697534BE50B023AF24C0010B3848E6C94F3CB4ABB46F27A1B440` |
| **Windows x64 安装版（推荐 ZIP）** | `NoMiss-AI-Butler-2.7.3-x64-setup.zip` | `6.7 MB` | `301E87FA9D9E46E38CB24B7873D9F687EBAA9DD4A2FB573C0359D86172B8D335` |
| **Windows x64 便携版（ZIP）** | `NoMiss-AI-Butler-2.7.3-portable.zip` | `8.9 MB` | `02FC55923144AA8972E91C467625D43F97D11B43122A12D58F6DE1EDF55FE4CF` |
| Windows x64 安装程序（EXE） | `NoMiss-AI-Butler-2.7.3-x64-setup.exe` | `6.7 MB` | `CE9AD142306C6A176F909299F3ED2685920359F10D696C2D10431CB33A2C38DC` |
| Windows x64 便携单文件（EXE） | `NoMiss-AI-Butler-2.7.3-portable.exe` | `25.2 MB` | `404ACA8EDECEAC4BEF5B248507773C2C6B5D777D6A29ABA097BDE08C5677FEAD` |

---

## 系统要求与首次运行放行提示

- **Windows**：要求 64 位 Windows 10（推荐 2004 / Build 19041 及以上）或 Windows 11（不支持 Windows 7 / 8 / 8.1）。请先右键解压 `.zip` 再运行 `.exe`；首次启动若弹出 Microsoft Defender SmartScreen 提示，点击 **「更多信息」→「仍要运行」** 即可。
- **macOS**：要求 macOS 11.0 及以上。打开 `.dmg` 将应用拖入 `Applications（应用程序）`，首次在访达中右键选择 **「打开」**（或在「系统设置 → 隐私与安全性」点「仍要打开」），后续即可直接启动或在应用内一键自更新。
