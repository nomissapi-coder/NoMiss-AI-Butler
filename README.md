# NoMiss AI 管家（NoMiss AI Butler / nomis AI管家）

> **Windows 10/11（x64 & ARM64 兼容）& macOS Universal（Apple Silicon M1–M4 + Intel）原生轻量桌面工作台 · 最新版 `v2.6.1`**  
> 官方完整图文文档：[https://doc.nomissapi.top/guides/nomiss-ai-butler.html](https://doc.nomissapi.top/guides/nomiss-ai-butler.html) ｜ 官网入口：[https://nomissapi.top](https://nomissapi.top) ｜ 发行包下载：[GitHub Releases (Latest)](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/latest)

**NoMiss AI 管家**（英文名 **NoMiss AI Butler**，用户常检索为 **nomis AI管家** / **nomis.AI 管家** / **nomiss管家**）基于 `Tauri 2 + Rust + React` 原生构建，专为同时使用多款本地 AI 编程 CLI 与桌面客户端的开发者打造——告别手改 `JSON / TOML` 报错与环境变量冲突，一键统一安装、配置、测速、测智与无损备份还原。

---

## 核心特性（`v2.6.1`）

1. **一键自动扫描并统一部署管理 `12` 款主流 AI 编程与桌面工具**
   - **编程 Agent / CLI（10 款）**：`Codex`、`Claude Code`、`Antigravity`、`WorkBuddy`（下拉多选一次写入多模型）、`Grok CLI`（三协议自动映射）、`Gemini CLI`、`DeepSeek Harness`、`OpenCode`、`Hermes Agent`、`OpenClaw`
   - **桌面客户端（2 款）**：`Chatbox`、`Cherry Studio`
   - 实时比对本机已生效配置与界面选项：一致时以置灰 **`配置已生效`** 稳定占位，仅在修改选项后激活 **`更新配置`**，避免重复写入与排版跳动；写入前自动执行本机加密备份并清理历史环境变量冲突，保留个人 MCP 与扩展配置；点击 **`重启 <工具名>`**（如 `重启 Codex`）精准重启对应运行中的桌面客户端；随时支持「切回账号」一键无损恢复原订阅配置。
2. **全局「任务中心」后台异步队列 + 「一键报错 AI 诊断与安全自愈」**
   - 工具安装、升级与修复全程后台队列执行，切换页面不中断，支持按任务分片回溯历史日志与一键 **`复制日志`**；
   - 遇到安装或环境报错时，可在本地完成严格隐私脱敏预览（自动抹除 API Key、Token、密码、邮箱与含空格/中文系统用户名）后一键发起 AI 诊断，并执行预设安全白名单修复动作。
3. **Windows 10 / 11 全系深度适配 & macOS Universal 原生轻量**
   - **Windows 10 / 11（64 位 2004+ / LTSC 2021 / ARM64）**：便携版启动前自动引导补齐 `WebView2` 运行时，按需静默预装 `Visual C++ 2015-2022` 运行库，全面兼容中文与含空格用户名路径；安装版 ZIP 仅 `5.4 MB`、免安装便携版 `7.2 MB`；
   - **macOS Universal（`.dmg`）**：单包原生兼容 `Apple Silicon (M1–M4)` 与 `Intel`（`15.6 MB`，macOS 11.0+，硬件盐值本地加密，零钥匙串弹窗）；
   - **应用内免重登一键自更新**：支持版本检测、SHA-256 完整性校验与 **`一键更新并重启管家`**。
4. **内置「模型测智」动态沙箱、四协议真实流式测速与免 Python 生图 Skill**
   - 支持纯 SVG 矢量动态盲测快照对比、四协议（`Responses` / `Chat Completions` / `Anthropic Messages` / `Gemini`）真实首字延迟（TTFT）与吞吐测试、点击模型自动滚动定位高亮对应工具卡片，以及免 Python 一键挂载图像生成与改图 Skill。

---

## 最新发行包与 SHA-256 校验（`v2.6.1`）

请前往 [Releases v2.6.1](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/tag/v2.6.1) 或 [官方接入文档](https://doc.nomissapi.top/guides/nomiss-ai-butler.html) 获取国内直连高速下载：

| 平台与形态 | 文件名 | 体积 | SHA-256 |
|---|---|---|---|
| **macOS 通用版（Apple Silicon + Intel）** | `NoMiss-AI-Butler-2.6.1-universal.dmg` | `15.6 MB` | `8BC4C795391A7CAD61BB5B2296DCF669B91B9C3AFF9DD39F3EDEB79A0E1AC9D7` |
| **Windows x64 安装版（推荐 ZIP）** | `NoMiss-AI-Butler-2.6.1-x64-setup.zip` | `5.4 MB` | `A294567F3199BEA79226388FE1AE9BF966887D76E9B5628CF566B2761AE14979` |
| **Windows x64 便携版（ZIP）** | `NoMiss-AI-Butler-2.6.1-portable.zip` | `7.2 MB` | `636AE7F8827ECE2812AAC2FFD6FFCA381BBAE379F45074DB8F1B25CB41A992C5` |
| Windows x64 安装程序（EXE） | `NoMiss-AI-Butler-2.6.1-x64-setup.exe` | `5.4 MB` | `0826E466F20B2045A7C62B94C96005688519B758E20F728910B8260712D04006` |
| Windows x64 便携单文件（EXE） | `NoMiss-AI-Butler-2.6.1-portable.exe` | `21.4 MB` | `167B35C17B41AE1C2B9ED15C499DDFC04FFDD4CBE10E4C855448E5B9A9C70990` |

---

## 系统要求与首次运行放行提示

- **Windows**：要求 64 位 Windows 10（推荐 2004 / Build 19041 及以上）或 Windows 11（不支持 Windows 7 / 8 / 8.1）。请先右键解压 `.zip` 再运行 `.exe`；首次启动若弹出 Microsoft Defender SmartScreen 提示，点击 **「更多信息」→「仍要运行」** 即可。
- **macOS**：要求 macOS 11.0 及以上。打开 `.dmg` 将应用拖入 `Applications（应用程序）`，首次在访达中右键选择 **「打开」**（或在「系统设置 → 隐私与安全性」点「仍要打开」），后续即可直接启动或在应用内一键自更新。
