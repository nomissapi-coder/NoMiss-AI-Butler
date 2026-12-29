# NoMiss AI 管家（NoMiss AI Butler / nomis AI管家）

> **Windows 10/11（x64 & ARM64 兼容）& macOS Universal（Apple Silicon M1–M4 + Intel）原生轻量桌面工作台 · 最新版 `v2.7.2`**  
> 官方完整图文文档：[https://doc.nomissapi.top/guides/nomiss-ai-butler.html](https://doc.nomissapi.top/guides/nomiss-ai-butler.html) ｜ 官网入口：[https://nomissapi.top](https://nomissapi.top) ｜ 发行包下载：[GitHub Releases (Latest)](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/latest)

**NoMiss AI 管家**（英文名 **NoMiss AI Butler**，用户常检索为 **nomis AI管家** / **nomis.AI 管家** / **nomiss管家**）基于 `Tauri 2 + Rust + React` 原生构建，专为同时使用多款本地 AI 编程 CLI 与桌面客户端的开发者打造——告别手改 `JSON / TOML` 报错与环境变量冲突，一键统一安装、升级、卸载、切换界面语言、配置、测速、测智与无损备份还原。

---

## 核心特性（`v2.7.2`）

1. **一键统一部署与管理 `15` 款主流 AI 编程与对话工具（CLI + 桌面端全量覆盖）**
   - **编程 Agent（13 款）**：`Codex`、`Claude Code`、`Antigravity`、`WorkBuddy`（多模型即时编辑 + 原子同步）、`Grok`、`Gemini CLI`、`DeepSeek Harness`、`OpenCode`、`Hermes Agent`、`OpenClaw`、`Qwen Code`、`Kimi Code`、`Cline`
   - **对话客户端（2 款）**：`Chatbox`、`Cherry Studio`
   - 全量 `15` 款工具均支持桌面客户端与 CLI 命令行独立安装、升级及**安全一键卸载**（可选同步清理 API 配置并自动加密备份）；「国内源」模式下全面覆盖桌面端与 CLI 国内高速加速镜像、实时显示镜像体积与下载速率，并提供 `>= 300 MB` 大安装包磁盘空间预检与下载前确认；「快速接入」与「工具中心」双工作台职责清晰分离，配置切换毫秒级生效并随时支持「切回账号」无损恢复原订阅配置。
2. **`9` 款主流 AI 工具界面语言一键切换与新装预置**
   - 支持 `Codex`、`Claude Code`、`WorkBuddy`、`DeepSeek Harness`、`Hermes Agent`、`OpenClaw`、`Qwen Code`、`Chatbox`、`Cherry Studio` 界面菜单语言检测与两步安全切换（仅修改工具菜单语言，不触碰提示词与 AI 回复语言），支持全新安装自动预置简体中文及批量切中文；
   - `Claude Code` 按官方客户端内置语言清单精准切换（兼容 Windows 官网 MSIX 与传统安装包），并在弹窗内提供可一键复制的社区中文汉化 / 还原官方原版 AI 提示词助手。
3. **左下角统一「全局设置」中心、双语界面、缓存目录迁移与客服支持**
   - 左侧栏左下角提供「全局设置」入口（快捷键 `Ctrl+,`），集中管理管家自身中英双语界面、浅色 / 深色 / 跟随系统外观、自定义安装包缓存目录（支持一键迁移或清理旧缓存）、网络代理与工具偏好设置；
   - 内置客服 QQ 与官方售后群二维码及 7 分类问题反馈表单，支持一键复制联系方式与 API 密钥防误填拦截。
4. **多线程原地自更新、顶栏多站点免重登切站与「任务与诊断中心」**
   - **多线程极速原地自更新**：支持多节点竞速、4 并发分片下载、强 ETag 与 `SHA-256` 校验及实时速率展示，Windows 安装版优先原地覆盖更新免先卸载再重装；
   - **顶栏 `.com` / `.cn` / `.top` 多站点实时测速与免重登切站**：一键同步本机已接入工具的 API 地址（完整保留跨分组密钥）；
   - **全局「任务与诊断中心」**：后台队列执行，提供 **1 秒级实时读秒**、**百分比进度与实时下载速度**、**3 次断流自动断点续传**与本地隐私脱敏预览后的 AI 诊断安全自愈。
5. **Windows 10 / 11 全系深度适配、macOS Universal 原生轻量与模型测智 / 测速 / 生图 Skill**
   - **Windows 10 / 11（64 位 2004+ / LTSC 2021 / ARM64）**：便携版启动前自动引导补齐 `WebView2` 运行时，按需静默预装 `Visual C++ 2015-2022` 运行库；安装版 ZIP 仅 `6.0 MB`、免安装便携版 `8.1 MB`；
   - **macOS Universal（`.dmg`）**：单包原生兼容 `Apple Silicon (M1–M4)` 与 `Intel`（`17.2 MB`，macOS 11.0+，硬件盐值本地加密，零钥匙串弹窗）；
   - 内置纯 SVG 矢量动态「模型测智」沙箱对比、四协议（`Responses` / `Chat Completions` / `Anthropic Messages` / `Gemini`）真实首字延迟（`TTFT`）与吞吐测试，以及覆盖 `14` 款工具的免 Python 一键生图与改图 Skill。

---

## 最新发行包与 SHA-256 校验（`v2.7.2`）

请前往 [Releases v2.7.2](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/tag/v2.7.2) 或 [官方接入文档](https://doc.nomissapi.top/guides/nomiss-ai-butler.html) 获取国内直连高速下载：

| 平台与形态 | 文件名 | 体积 | SHA-256 |
|---|---|---|---|
| **macOS 通用版（Apple Silicon + Intel）** | `NoMiss-AI-Butler-2.7.2-universal.dmg` | `17.2 MB` | `A4B43306E0D2B9910090708AE9DFE579D64C1E08163B701AB326C25DE8E82C2C` |
| **Windows x64 安装版（推荐 ZIP）** | `NoMiss-AI-Butler-2.7.2-x64-setup.zip` | `6.0 MB` | `7B2304F958F5C78D0F953F1596CBEA87C4714D3C8083F0C13B3ECC489E7C52B8` |
| **Windows x64 便携版（ZIP）** | `NoMiss-AI-Butler-2.7.2-portable.zip` | `8.1 MB` | `F89C3AF5D10DBFE7C9CDAB1B6CDC78B9D9AE1F328ED91D37C4A3E27F77A932A0` |
| Windows x64 安装程序（EXE） | `NoMiss-AI-Butler-2.7.2-x64-setup.exe` | `6.1 MB` | `33C56B416DA83EB432332A566637A2F649D3517EB40118E9CA47FA77A75EBEBB` |
| Windows x64 便携单文件（EXE） | `NoMiss-AI-Butler-2.7.2-portable.exe` | `23.8 MB` | `28792074625A818069034C6797EF713112C1C555FA8CAD6C0C2F885DE02EB61C` |

---

## 系统要求与首次运行放行提示

- **Windows**：要求 64 位 Windows 10（推荐 2004 / Build 19041 及以上）或 Windows 11（不支持 Windows 7 / 8 / 8.1）。请先右键解压 `.zip` 再运行 `.exe`；首次启动若弹出 Microsoft Defender SmartScreen 提示，点击 **「更多信息」→「仍要运行」** 即可。
- **macOS**：要求 macOS 11.0 及以上。打开 `.dmg` 将应用拖入 `Applications（应用程序）`，首次在访达中右键选择 **「打开」**（或在「系统设置 → 隐私与安全性」点「仍要打开」），后续即可直接启动或在应用内一键自更新。
