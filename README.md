# NoMiss AI 管家 (NoMiss AI Butler)

**NoMiss AI 管家**是专为 [NoMiss API](https://nomissapi.top) 打造的原生 **Windows 与 macOS 双平台**桌面配置与管理工具，免去手动修改 JSON / TOML 配置文件与环境变量的繁琐步骤，登录账号即可一键安装、配置、测速并管理 **12 款主流 AI 编程与对话工具** 及免 Python 生图 Skill。

> 本仓库为官方二进制发行版下载仓库，提供与官网完全一致的双平台安装包及完整 `SHA-256` 校验值。

## 下载最新版本（`v2.2.0` · Windows x64 & macOS Universal）

| 平台与版本 | 适用系统 / 架构 | 体积 | GitHub 下载 | 国内高速直连 |
|---|---|---|---|---|
| **Windows 安装版 ZIP（推荐）** | Windows 10 / 11 `x64`（自动创建桌面图标、平滑覆盖升级） | `4.9 MB` | [NoMiss-AI-Butler-2.2.0-x64-setup.zip](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/download/v2.2.0/NoMiss-AI-Butler-2.2.0-x64-setup.zip) | [国内高速直连](https://dl.nomissapi.top:2087/butler/NoMiss-AI-Butler-Setup-x64.zip) |
| **Windows 免安装便携版 ZIP** | Windows 10 / 11 `x64`（解压到任意目录双击即用） | `6.6 MB` | [NoMiss-AI-Butler-2.2.0-portable.zip](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/download/v2.2.0/NoMiss-AI-Butler-2.2.0-portable.zip) | [国内高速直连](https://dl.nomissapi.top:2087/butler/NoMiss-AI-Butler-Portable-x64.zip) |
| **macOS 通用安装包 DMG（推荐）** | macOS 11+（`Apple Silicon M1–M4` & `Intel` 双架构通用） | `14.5 MB` | [NoMiss-AI-Butler-2.2.0-universal.dmg](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/download/v2.2.0/NoMiss-AI-Butler-2.2.0-universal.dmg) | [国内高速直连](https://dl.nomissapi.top:2087/butler/NoMiss-AI-Butler-Mac-Universal.dmg) |
| **所有版本与原始 EXE** | 含历史版本、原始 `.exe` 与 `SHA256SUMS.txt` | — | [查看全部 Releases](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases) | [官网展区](https://nomissapi.top/#butler) |

## 首次运行放行提示

### Windows（Microsoft Defender SmartScreen）
1. 下载 `.zip` 压缩包后，右键解压到任意文件夹，再双击其中的 `.exe` 运行。
2. 首次启动若弹出「Windows 已保护你的电脑」蓝色提示框，点击 **「更多信息」→「仍要运行」** 即可（确认一次后日常使用不再提示）。
3. 若浏览器下载栏提示「无法验证」，点击右下角 **「删除 ⌄」小箭头 →「保留」→「显示详细信息」→「仍然保留」**。

### macOS（Gatekeeper）
1. 双击打开 `.dmg` 镜像，将 **NoMiss AI Butler** 拖入 **Applications（应用程序）** 文件夹。
2. 首次启动若提示「无法验证开发者」，打开 **「系统设置 → 隐私与安全性」**，在底部安全性区域点击 **「仍要打开」** 即可。
3. 本机登录态与备份采用硬件级本地密钥加密，**全程零 macOS 钥匙串授权弹窗**。

## 核心特性

- **12 款主流 AI 工具一键安装与接入**：
  - **编程 Agent（10 款）**：`Codex`、`Claude Code`、`Antigravity`、`WorkBuddy`（多选模型批量合并）、`Grok`（三协议自动适配多模型并存）、`Gemini CLI`、`DeepSeek Harness`、`OpenCode`、`Hermes Agent`、`OpenClaw`
  - **对话客户端（2 款）**：`Chatbox`、`Cherry Studio`
- **基础环境自动补齐**：自动检测并静默补齐 `Node.js`、`npm`、`Git`（Windows 同步支持 `Git Bash` 与 `WinGet`）。
- **内置免 Python「生图与改图 Skill」**：支持按工具独立勾选启用，零 Python 依赖。
- **自动冲突清理与加密备份**：写入前自动备份并清理历史环境变量或旧配置文件冲突，随时一键无损切回官方账号。
- **四协议本机流式测速**：覆盖 `Responses`、`Messages`、`Gemini`、`Chat` 真实首字延迟（TTFT）与流式吞吐测试。

## `v2.2.0` SHA-256 完整性校验值

```text
66C6492E716A415E1D414ED6DC285AAD7A3EC6A8C5B7FDC23DF002EDEBC15390  NoMiss-AI-Butler-2.2.0-x64-setup.zip
5A709C8A5B37FD2051DDA9BBB8FA9782AD481CF59254AE3F719C154349EA4BF3  NoMiss-AI-Butler-2.2.0-portable.zip
526254BA59C601C653018F46FA7795D23B3B52B876974F4D4E041C8E7AE925C0  NoMiss-AI-Butler-2.2.0-universal.dmg
3B18846C6146E20FBA7A0C90D5493495AA3A4A8C05F37B7E1E0209357B75CBA5  NoMiss-AI-Butler-2.2.0-x64-setup.exe
C1165B59EBB712D02CA8B9F9D63D39CD4A998CAED14B7BBF32DE476820BC4D3F  NoMiss-AI-Butler-2.2.0-portable.exe
```

核对命令示例：

```powershell
# Windows PowerShell
Get-FileHash .\NoMiss-AI-Butler-2.2.0-x64-setup.zip -Algorithm SHA256
```

```bash
# macOS Terminal
shasum -a 256 ~/Downloads/NoMiss-AI-Butler-2.2.0-universal.dmg
```

## 相关链接

- 官方网站：<https://nomissapi.top>
- 使用文档：<https://doc.nomissapi.top/#butler>
- 模型广场：<https://nomissapi.top/pricing>
