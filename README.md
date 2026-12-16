# NoMiss AI 管家 (NoMiss AI Butler)

**NoMiss AI 管家**是专为 [NoMiss API](https://nomissapi.top) 打造的原生 Windows 桌面配置与管理工具，免去手动修改 JSON / TOML 配置文件与环境变量的繁琐步骤，登录账号即可一键安装、配置、测速并管理 **11 款主流 AI 编程与对话工具** 及免 Python 生图 Skill。

> 本仓库为官方二进制发行版下载仓库，提供与官网一致的安装包及完整 SHA-256 校验值。

---

## 下载最新版本（v2.1.1 · Windows 10 / 11 x64）

| 版本 | 适用场景 | 体积 | GitHub 下载 | 国内高速直连 |
| :--- | :--- | :---: | :--- | :--- |
| **安装版 ZIP（推荐）** | 自动创建桌面图标、支持覆盖平滑升级 | `4.9 MB` | [NoMiss-AI-Butler-2.1.1-x64-setup.zip](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/download/v2.1.1/NoMiss-AI-Butler-2.1.1-x64-setup.zip) | [国内高速直连](https://dl.nomissapi.top:2087/butler/NoMiss-AI-Butler-Setup-x64.zip) |
| **免安装便携版 ZIP** | 解压到任意文件夹即可直接运行 | `6.5 MB` | [NoMiss-AI-Butler-2.1.1-portable.zip](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/download/v2.1.1/NoMiss-AI-Butler-2.1.1-portable.zip) | [国内高速直连](https://dl.nomissapi.top:2087/butler/NoMiss-AI-Butler-Portable-x64.zip) |
| **所有版本与原始 EXE** | 含历史版本、原始 `.exe` 与 `SHA256SUMS.txt` | — | [查看全部 Releases](https://github.com/nomissapi-coder/NoMiss-AI-Butler/releases/latest) | [官网展区](https://nomissapi.top/#butler) |

### 首次运行提示（Windows SmartScreen）

1. 下载 `.zip` 压缩包后，**右键解压**到任意文件夹，再双击其中的 `.exe` 运行。
2. 首次启动若 Windows 弹出「Windows 已保护你的电脑」蓝色提示框，点击 **「更多信息」→「仍要运行」** 即可（确认一次后日常使用不会再提示）。
3. 若直接下载 `.exe` 时 Microsoft Edge 提示「无法验证」，点击右下角 **「删除 ⌄」右侧小箭头 →「保留」→「显示详细信息」→「仍然保留」**。

---

## 核心特性

- **11 款主流 AI 工具一键安装与接入**：
  - **编程 Agent（9 款）**：`Codex`、`Claude Code`、`Antigravity`、`WorkBuddy`（支持多选模型批量合并写入）、`Gemini CLI`、`DeepSeek Harness`、`OpenCode`、`Hermes Agent`、`OpenClaw`
  - **对话客户端（2 款）**：`Chatbox`、`Cherry Studio`
- **基础环境自动补齐**：自动检测并从国内高速源静默补齐 `Node.js`、`npm`、`Git`、`Git Bash` 与 `WinGet`。
- **内置免 Python「生图与改图 Skill」**：按工具自由勾选部署，零环境依赖。
- **自动冲突清理与加密备份**：写入前自动执行本机加密备份并清理历史冲突变量，随时可无损切回官方账号。
- **四协议本机流式测速**：覆盖 `Responses`、`Messages`、`Gemini`、`Chat` 真实流式延迟与吞吐测试。

---

## v2.1.1 SHA-256 完整性校验值

```text
461775A808BE67FC0BA8D3657DDDC656F4FAB70BBBA30ECA5E2C39FC94FAE749  NoMiss-AI-Butler-2.1.1-x64-setup.zip
4B866E3D8DE342016654E915BB8BF0597BA7D312DCB4308639B023AD4C34E436  NoMiss-AI-Butler-2.1.1-portable.zip
9A002E894FDB9BBB5861AED0F119C832F327F7237F4A47997F6FAC87803F770F  NoMiss-AI-Butler-2.1.1-x64-setup.exe
8FAD0324DC69FFA7181375915F01EC3519BA5A27CF9D39B58DBCB9606F21BD37  NoMiss-AI-Butler-2.1.1-portable.exe
```

在 Windows PowerShell 中可执行以下命令核对文件哈希：

```powershell
Get-FileHash .\NoMiss-AI-Butler-2.1.1-x64-setup.zip -Algorithm SHA256
```

---

## 相关链接

- 官方网站：https://nomissapi.top
- 使用文档：https://doc.nomissapi.top/#butler
- 模型广场：https://nomissapi.top/pricing
