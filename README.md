# NoMiss AI 管家（NoMiss AI Butler / nomis AI管家）

> **Windows 10/11（x64 & ARM64 兼容）& macOS Universal（Apple Silicon M1–M4 + Intel）原生轻量桌面工作台 · 最新版 `v2.7.1`**  
> 官方完整图文文档：[https://doc.nomissapi.top/guides/nomiss-ai-butler.html](https://doc.nomissapi.top/guides/nomiss-ai-butler.html) ｜ 官网入口：[https://nomissapi.top](https://nomissapi.top) ｜ 发行包下载：[GitHub Releases (Latest)](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/latest)

**NoMiss AI 管家**（英文名 **NoMiss AI Butler**，用户常检索为 **nomis AI管家** / **nomis.AI 管家** / **nomiss管家**）基于 `Tauri 2 + Rust + React` 原生构建，专为同时使用多款本地 AI 编程 CLI 与桌面客户端的开发者打造——告别手改 `JSON / TOML` 报错与环境变量冲突，一键统一安装、升级、卸载、配置、测速、测智与无损备份还原。

---

## 核心特性（`v2.7.1`）

1. **一键统一部署与管理 `15` 款主流 AI 编程与对话工具（CLI + 桌面端全量覆盖）**
   - **编程 Agent（13 款）**：`Codex`、`Claude Code`、`Antigravity`、`WorkBuddy`（多模型即时编辑 + 原子同步）、`Grok`、`Gemini CLI`、`DeepSeek Harness`、`OpenCode`、`Hermes Agent`、`OpenClaw`、`Qwen Code`、`Kimi Code`、`Cline`
   - **对话客户端（2 款）**：`Chatbox`、`Cherry Studio`
   - 全量 `15` 款工具均支持桌面客户端与 CLI 命令行独立安装、升级及**安全一键卸载**（可选同步清理 API 配置并自动加密备份）；适配新版 `Claude Desktop 19.x` 独立配置目录并提供「同步写入 Claude Desktop」开关（可按需切换「仅 CLI」模式）；「国内源」模式下自动走国内高速镜像并支持 `>= 300 MB` 大安装包下载前确认；「快速接入」与「工具中心」双工作台职责清晰分离，配置切换毫秒级生效并随时支持「切回账号」无损恢复原订阅配置。
2. **顶栏 `.com` / `.cn` / `.top` 多站点实时测速与免重登一键切站**
   - 点击顶栏延迟胶囊即可实时查看官方各站点及生图专用网关延迟；切换站点后免重新登录同步管家默认通道，并支持单行或一键批量更新本机已接入工具的 API 地址（完整保留跨分组密钥）。
3. **全局「任务与诊断中心」：实时读秒、百分比进度、自动断点续传与 AI 报错自愈**
   - 工具安装、升级与卸载全程后台队列执行，内置 **1 秒级实时读秒**、**全流程百分比进度**、**3 次断流自动断点续传**与**单条历史日志删除**；
   - 遇到报错时支持选择具体失败工具日志、本地完成严格隐私脱敏预览（自动隐藏 API Key、Token、密码、邮箱与含空格/中文系统用户名）后一键发起 AI 诊断并执行安全白名单自愈。
4. **Windows 10 / 11 全系深度适配 & macOS Universal 原生轻量**
   - **Windows 10 / 11（64 位 2004+ / LTSC 2021 / ARM64）**：便携版启动前自动引导补齐 `WebView2` 运行时，按需静默预装 `Visual C++ 2015-2022` 运行库，全面兼容中文与含空格用户名路径；安装版 ZIP 仅 `5.6 MB`、免安装便携版 `7.5 MB`；
   - **macOS Universal（`.dmg`）**：单包原生兼容 `Apple Silicon (M1–M4)` 与 `Intel`（`16.0 MB`，macOS 11.0+，硬件盐值本地加密，零钥匙串弹窗，全面优化终端环境变量同步与无损备份还原）；
   - **应用内免重登一键自更新**：支持版本检测、`SHA-256` 完整性校验与 **`一键更新并重启管家`**。
5. **内置「模型测智」动态沙箱、四协议真实流式测速与免 Python 生图 Skill**
   - 支持纯 SVG 矢量动态盲测快照对比、四协议（`Responses` / `Chat Completions` / `Anthropic Messages` / `Gemini`）真实首字延迟（`TTFT`）与吞吐测试，以及覆盖 `14` 款工具的免 Python 一键生图与改图 Skill。

---

## 最新发行包与 SHA-256 校验（`v2.7.1`）

请前往 [Releases v2.7.1](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/tag/v2.7.1) 或 [官方接入文档](https://doc.nomissapi.top/guides/nomiss-ai-butler.html) 获取国内直连高速下载：

| 平台与形态 | 文件名 | 体积 | SHA-256 |
|---|---|---|---|
| **macOS 通用版（Apple Silicon + Intel）** | `NoMiss-AI-Butler-2.7.1-universal.dmg` | `16.0 MB` | `129218C2895AE13E951CEBEEB66EECA4E55DDAC8D45CBEBB0ACEFD4A8D487291` |
| **Windows x64 安装版（推荐 ZIP）** | `NoMiss-AI-Butler-2.7.1-x64-setup.zip` | `5.6 MB` | `0D51092FFAED798593468BBCABDBA508EDB997DE1F242E88EC730A75F7EF21A2` |
| **Windows x64 便携版（ZIP）** | `NoMiss-AI-Butler-2.7.1-portable.zip` | `7.5 MB` | `6C980366CD8A34F0130B799F8C3BF8FE640543145AE74822EFABEC260DFF7F22` |
| Windows x64 安装程序（EXE） | `NoMiss-AI-Butler-2.7.1-x64-setup.exe` | `5.6 MB` | `38FD6CBFE0459A402BE92A35EDBDC1DA0709405C732DB61918BD5EBE0B43E318` |
| Windows x64 便携单文件（EXE） | `NoMiss-AI-Butler-2.7.1-portable.exe` | `22.2 MB` | `348A373F8826E7AA472D8D29373430DC0781F4D85C1505AA9896A8D9E4C3AA06` |

---

## 系统要求与首次运行放行提示

- **Windows**：要求 64 位 Windows 10（推荐 2004 / Build 19041 及以上）或 Windows 11（不支持 Windows 7 / 8 / 8.1）。请先右键解压 `.zip` 再运行 `.exe`；首次启动若弹出 Microsoft Defender SmartScreen 提示，点击 **「更多信息」→「仍要运行」** 即可。
- **macOS**：要求 macOS 11.0 及以上。打开 `.dmg` 将应用拖入 `Applications（应用程序）`，首次在访达中右键选择 **「打开」**（或在「系统设置 → 隐私与安全性」点「仍要打开」），后续即可直接启动或在应用内一键自更新。
