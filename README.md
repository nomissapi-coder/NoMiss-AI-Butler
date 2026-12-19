# NoMiss AI 管家（NoMiss AI Butler / nomis AI管家）

> **Windows x64 & macOS Universal（Apple Silicon M1–M4 + Intel）原生轻量桌面工作台 · 最新版 `v2.4.3`**  
> 官方完整图文文档：[https://doc.nomissapi.top/guides/nomiss-ai-butler.html](https://doc.nomissapi.top/guides/nomiss-ai-butler.html) ｜ 官网入口：[https://nomissapi.top](https://nomissapi.top) ｜ 发行包下载：[GitHub Releases (Latest)](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/latest)

**NoMiss AI 管家**（英文名 **NoMiss AI Butler**，用户常检索为 **nomis AI管家** / **nomis.AI 管家** / **nomiss管家**）基于 `Tauri 2 + Rust + React` 原生构建，专为同时使用多款本地 AI 编程 CLI 与桌面客户端的开发者打造——告别手改 `JSON / TOML` 报错与环境变量冲突，一键统一安装、配置、测速、测智与无损备份还原。

---

## 核心特性（v2.4.3）

1. **一键自动扫描并统一管理 `12` 款主流 AI 编程与桌面工具**
   - **编程 Agent / CLI（10 款）**：`Codex`、`Claude Code`、`Antigravity`、`WorkBuddy`（下拉多选一次写入多模型）、`Grok CLI`（三协议自动映射）、`Gemini CLI`、`DeepSeek Harness`、`OpenCode`、`Hermes Agent`、`OpenClaw`
   - **桌面客户端（2 款）**：`Chatbox`、`Cherry Studio`
   - 写入前自动执行本机加密备份并清理历史环境变量冲突，保留个人 MCP 与扩展配置；点击「重启生效」精准重启运行中的桌面客户端；随时支持「切回账号」一键无损恢复原订阅配置。
2. **内置「模型测智」动态沙箱与四协议真实流式测速**
   - **模型测智**：同步定时盲测快照（纯 SVG 矢量代码生成的骑单车青蛙/鹈鹕逆运动学踩踏动画、古典星盘轨道与彩绘蝴蝶），支持零白闪双缓冲动态播放与放大预览，零额外额度消耗。
   - **四协议真实流式测速**：覆盖 `Responses`、`Chat Completions`、`Anthropic Messages` 与 `Gemini` 真实首字延迟（TTFT）与输出吞吐测试。
3. **跨平台轻量原生 + 应用内零重登一键自更新**
   - **Windows x64**：安装版 ZIP 仅 `5.1 MB`、免安装便携版 `6.8 MB`；
   - **macOS Universal（`.dmg`）**：单包原生兼容 `Apple Silicon (M1–M4)` 与 `Intel`（`14.9 MB`，macOS 11.0+，硬件盐值本地加密，零钥匙串弹窗）；
   - **客户端自更新**：支持版本检测、SHA-256 完整性校验与一键更新并自动重启。
4. **免 Python 一键部署「生图与改图 Skill」**
   - 一键为多款本地 CLI/Agent 挂载图像生成与编辑扩展技能，无需本地折腾 Python 运行时。

---

## 最新发行包与 SHA-256 校验（`v2.4.3`）

请前往 [Releases v2.4.3](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/tag/v2.4.3) 或 [官方接入文档](https://doc.nomissapi.top/guides/nomiss-ai-butler.html) 获取国内直连高速下载：

| 平台与形态 | 文件名 | 体积 | SHA-256 |
|---|---|---|---|
| **macOS 通用版（Apple Silicon + Intel）** | `NoMiss-AI-Butler-2.4.3-universal.dmg` | `14.9 MB` | `4C2B7ED05A58D148D40354399AD627B8EC4923503B840B67B2A2681EE7BAF8D2` |
| **Windows x64 安装版（推荐 ZIP）** | `NoMiss-AI-Butler-2.4.3-x64-setup.zip` | `5.1 MB` | `C63E1A9E920C64C23F8DCF043904982E99794FD4B7E9A88234BB68252C6C23E4` |
| **Windows x64 便携版（ZIP）** | `NoMiss-AI-Butler-2.4.3-portable.zip` | `6.8 MB` | `C869ACFC3B03DD8C13D3C7097D570CB2445C86A2344A4CA4F9DAD51F56AE3C41` |
| Windows x64 安装程序（EXE） | `NoMiss-AI-Butler-2.4.3-x64-setup.exe` | `5.1 MB` | `C6D9F2787C786BA14398428E79E1003EEB596A2CB418F3FAFB6911BE7DFD3A6B` |
| Windows x64 便携单文件（EXE） | `NoMiss-AI-Butler-2.4.3-portable.exe` | `20.0 MB` | `BA09AE1CC4360583CE29BD4763BBAF7FFC9A6D16F7EAE3E72EEF3B385D4E140B` |

---

## 首次运行放行提示

- **Windows**：先解压 `.zip` 再运行 `.exe`；首次启动若弹出 Microsoft Defender SmartScreen 提示，点击 **「更多信息」→「仍要运行」** 即可。
- **macOS**：打开 `.dmg` 将应用拖入 `Applications（应用程序）`，首次在访达中右键选择 **「打开」**（或在「系统设置 → 隐私与安全性」点「仍要打开」），后续即可直接启动或在应用内一键自更新。
