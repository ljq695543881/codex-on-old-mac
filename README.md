<div align="center">

# 🖥️ Codex on Old Mac

**让旧款 Intel Mac 安装可运行的官方 Codex/ChatGPT 桌面 App，并在兼容条件下使用账号支持的新模型。**

![Tested Mac](https://img.shields.io/badge/Tested-2015_Intel_Mac-2563eb?style=flat-square)
![Tested macOS](https://img.shields.io/badge/macOS-Monterey_12.7.6-334155?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-x86__64-7c3aed?style=flat-square)
![Source](https://img.shields.io/badge/Packages-OpenAI_Official-16a34a?style=flat-square)
![Safety](https://img.shields.io/badge/Safety-No_SIP_Bypass-d97706?style=flat-square)

**把仓库发给 AI，它先检查电脑；你确认后，它再安装、接入、验证和制作双击启动器。**

📦 官方回退 App → 🔍 AI 只读检查 → 🔌 官方新版 CLI → ✅ GUI 真实验证 → 🖱️ 双击启动

[快速开始](#-快速开始) · [官方 Intel 下载](#-intel-mac-官方回退版本) · [给 AI 的执行约定](#-给-ai-agent-的执行约定) · [实测结果](#-已验证的实测组合) · [常见问题](#-常见问题) · [官方来源](#-官方来源)

</div>

> [!IMPORTANT]
> 这个项目不是破解版，也不修改 Codex App。它只使用 OpenAI 官方 App、官方 CLI 和独立数据目录。CLI 在终端里能调用新模型，不代表旧版图形界面已经成功；必须完成端到端验证。

## 🎯 先选择你的目标

| 目标 | 你需要做什么 | 最终结果 |
|---|---|---|
| **A. 只安装能运行的 Codex App** | 下载并安装官方 Intel 回退版本 | 老 Mac 获得可启动的官方图形界面；不保证内置 CLI 能使用新模型 |
| **B. 在旧 GUI 中使用新模型** | 安装回退 App，再让 AI 检查并接入兼容的官方新版 CLI | 旧图形界面可能使用账号支持的新模型；必须逐机验证 |

如果你的 Mac 能正常安装官方最新版桌面 App，优先使用最新版，不必采用本项目的兼容方案。

## 🚀 快速开始

### Step 1：把这一段发给 AI

推荐使用能读取文件和运行终端命令的 AI 工具，例如 Codex。复制下面的内容发给它：

```text
请帮我按照这个仓库，让旧款 Intel Mac 安装可运行的官方 Codex App，
并在兼容条件下让旧版图形界面使用我的账号支持的新模型：
https://github.com/ljq695543881/codex-on-old-mac

请先阅读 README.md、PROMPT.md 和 macos-codex-gui-model/SKILL.md。
第一阶段只做环境检查和可行性报告，不要安装、升级、退出 App 或修改配置。
报告必须包含官方来源、真实二进制路径、配置隔离方案、成功标准和回滚方案。
等我明确确认后，再执行安装或临时接入。
```

如果当前电脑没有可运行的 Codex，也可以把这段话发给网页版 ChatGPT，并提供“关于本机”的截图。

### Step 2：提供设备信息

向 AI 提供以下信息：

- Mac 型号和年份
- macOS 完整版本
- Intel 处理器型号
- 已安装的 Codex/ChatGPT App 版本和 Build（如果有）
- 当前报错或无法安装的现象
- 希望使用的模型

也可以把下面三条只读命令的输出发给 AI：

```sh
sw_vers
uname -m
echo "$SHELL"
```

截图或粘贴输出前，遮住序列号、Apple ID、用户名、个人路径、API key、认证令牌和会话内容。

### Step 3：先看报告，再决定是否继续

AI 应先回答：

1. 这台电脑是不是 `x86_64` Intel Mac。
2. 当前 macOS 能运行哪个官方 App 和 CLI 版本。
3. 找到的是独立 CLI，还是 App 内置 CLI。
4. 旧 App 是否实际支持 `CODEX_CLI_PATH`。
5. 新旧 `app-server` 协议是否可能兼容。
6. 如何隔离配置、认证、SQLite、会话和 Electron 数据。
7. 失败后如何恢复原 App。

报告缺少官方来源、真实路径、隔离方案或回滚方案时，不要继续。

### Step 4：按阶段授权

检查报告没有问题后，按顺序回复 AI：

```text
允许安装报告中选定的官方兼容版本。不要修改或删除原 App，
不要覆盖内置 CLI，不要修改全局 PATH 和原 ~/.codex/config.toml。
```

安装和路径验证完成后，再回复：

```text
允许临时接入测试。只给本次 App 进程设置环境变量，
使用全新的 CODEX_HOME、CODEX_SQLITE_HOME 和 Electron 数据目录，
不要复制原认证、SQLite、会话或完整用户数据。
```

### Step 5：在旧版 GUI 中验证

临时 App 启动后：

1. 由你本人在图形界面登录。
2. 新建任务并选择账号支持的目标模型。
3. 发送一条简单消息。
4. 测试读取一个无敏感信息的文件。
5. 测试修改一个专门创建的一次性文件。
6. 让 AI 核实实际 CLI 路径、完成模型、推理强度和状态目录。

全部通过后，再让 AI 制作一个 Finder 可双击的独立启动器。以后打开新启动器使用新版后端；需要恢复时，退出测试实例并正常打开原 App。

## 📥 Intel Mac 官方回退版本

许多 Intel 老 Mac 的硬件仍然可用，但受 macOS 最低版本限制，无法安装或启动当前最新版 Codex/ChatGPT 桌面 App。可以先使用 OpenAI 提供的 Intel x86_64 回退包：

### [⬇️ 下载 OpenAI 官方 Intel 回退包 26.715.72359](https://persistent.oaistatic.com/codex-app-prod/ChatGPT-darwin-x64-26.715.72359.zip)

| 项目 | 说明 |
|---|---|
| App 版本 | `26.715.72359`（Build 5718） |
| 架构 | Intel `x86_64` |
| 本仓库实测系统 | macOS Monterey `12.7.6` |
| 下载域名 | OpenAI 官方静态资源 `persistent.oaistatic.com` |
| 适用场景 | Intel Mac 因系统兼容性无法使用当前最新版桌面 App |

安装前先运行：

```sh
uname -m
```

- 输出 `x86_64`：可以继续核对 macOS 和 App 兼容性。
- 输出 `arm64`：这是 Apple Silicon Mac，不要安装这个 Intel 回退包。

下载 ZIP 后解压，按 macOS 正常安装流程打开。已有能正常工作的 App 时，不要直接覆盖；先保留原 App 和数据。不要关闭 SIP、绕过 Gatekeeper 或使用第三方修改包。

> [!NOTE]
> 这个回退包解决的是“老 Mac 没有可运行的官方图形界面”。它内置的 CLI 较旧，可能无法识别当前模型。若要在旧 GUI 中使用新模型，请继续完成新版 CLI 接入和验证。

## 🤖 给 AI Agent 的执行约定

AI 读取本仓库后，应严格按以下阶段执行。**前一阶段未完成或未获用户授权，不得进入下一阶段。**

| 阶段 | AI 可以做什么 | 必须停下等待确认的节点 |
|---|---|---|
| 1. 只读检查 | 检查系统、架构、Shell、App、Homebrew、Node、npm、CLI、官方版本和协议线索 | 输出完整报告后停止 |
| 2. 官方安装 | 安装用户批准的官方兼容 CLI，验证路径、版本、架构、签名和 `app-server` | 安装验证完成后停止 |
| 3. 临时接入 | 使用进程级 `CODEX_CLI_PATH` 和全新隔离目录启动旧 GUI | 启动后交给用户登录和发测试消息 |
| 4. 端到端验证 | 核实父子进程、CLI 路径、实际模型、推理强度、聊天和文件操作 | 报告成功、部分成功或失败分类 |
| 5. 双击入口 | 仅在测试成功后制作独立 Finder 启动器 | 再次双击验证后交付 |

### AI 的硬性限制

- 不升级 macOS。
- 不修改原 App bundle，不覆盖内置 CLI。
- 不修改全局 PATH 和原 `~/.codex/config.toml`。
- 不复制原认证、SQLite、会话或完整 Electron 数据。
- 不关闭 SIP，不绕过签名或 Gatekeeper。
- 不使用第三方重打包、网盘包或来源不明的历史版本。
- 不输出密码、API key、认证文件、令牌或完整进程环境。
- 发现状态目录串用、协议异常或功能损坏时立即停止并回滚。

完整工作流见 [`PROMPT.md`](PROMPT.md)；可复用 Skill 见 [`macos-codex-gui-model/SKILL.md`](macos-codex-gui-model/SKILL.md)。

## ✅ 什么才算成功

以下条件必须**同时满足**：

- 使用的仍是旧版 Codex 图形界面。
- App 实际运行的是指定的官方新版 CLI，而不是内置旧 CLI。
- GUI 发出的新任务实际由目标模型完成。
- 能核实实际模型和推理强度，而不只是看到界面标签。
- 基本聊天、代码读取和一次性文件修改正常。
- 退出测试实例后，可以正常打开原 App，原配置和会话未被破坏。

下列情况都不算成功：

- CLI 在终端能调用新模型，但 GUI 没有使用它。
- 模型出现在选择器里，但没有成功完成回合。
- 配置文件写了模型名，但实际请求被拒绝或重路由。
- 模型调用成功，但界面、会话或文件功能异常。

## 🧪 已验证的实测组合

| 项目 | 实测值 |
|---|---|
| 设备 | 2015 款 Intel Mac |
| 系统 | macOS Monterey 12.7.6 |
| 桌面 App | 26.715.72359（Build 5718） |
| App 内置 CLI | 0.145.0-alpha.30 |
| 外部 CLI | [官方 0.167.0 x86_64](https://github.com/openai/codex/releases/tag/rust-v0.167.0) |
| GUI 实际完成模型 | `gpt-6.1-sol` |
| 实际推理强度 | `high` |
| 结果 | 旧 GUI + 外部新版 CLI + 新模型调用成功 |

这是一个已完成的案例，不是永久兼容承诺。App、CLI、服务端协议、模型名称和账号权限都会变化；其他电脑必须重新检查和验证。不要把 `0.167.0` 或 `gpt-6.1-sol` 硬编码成“当前最新版”。

## 🔌 为什么替换后端可能成功

可以把桌面 App 理解成两层：

```text
旧版 Codex GUI
       │  app-server 协议
       ▼
官方新版 Codex CLI ──► 当前账号支持的模型
```

旧 App 负责窗口和交互，新版 CLI 的 `app-server` 负责模型列表、会话、审批和请求。如果旧 GUI 仍能与新版 `app-server` 完成兼容的协议交互，就有机会保留旧界面，同时由新版后端调用新模型。

这只解释“为什么可能成功”，不保证任意 App/CLI 组合都兼容。必须逐机核实进程路径、协议交互和实际完成回合。

## ❓ 常见问题

### 为什么不直接安装最新版 App？

部分 Intel Mac 停留在 Monterey 等旧系统，而当前 App 的系统要求可能已经提高。官方回退包用于先获得一个能启动的 Intel 图形界面。

### 安装回退 App 后就能使用新模型吗？

不一定。回退 App 的内置 CLI 可能太旧，需要接入兼容的官方新版 CLI，并以实际完成回合验证。

### 界面仍显示旧模型名称，是不是失败了？

不一定。旧界面的标签可能滞后；但必须从新回合的完成记录核实实际模型和推理强度。只看标签或配置不够。

### 为什么必须使用全新数据目录？

旧 SQLite 可能保存原会话文件的绝对路径。直接复制数据库或会话，可能让所谓的隔离测试继续写回原目录。

### 如何恢复原来的 Codex？

完全退出测试实例，再从“应用程序”正常打开原 App。这个方案不替换原 App、不修改全局 PATH，也不要求删除原数据。

### 所有 Intel Mac 都适用吗？

不保证。至少需要核对 CPU 架构、macOS 版本、App Build、可用 CLI、账号模型权限和协议兼容性。

## 📂 仓库内容

```text
.
├── README.md
├── PROMPT.md
└── macos-codex-gui-model/
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/
        ├── macos-launcher.md
        └── monterey-intel-case.md
```

- [`PROMPT.md`](PROMPT.md)：直接复制给网页版 ChatGPT 或其他 AI 的完整提示词。
- [`SKILL.md`](macos-codex-gui-model/SKILL.md)：Codex 可复用工作流。
- [`macos-launcher.md`](macos-codex-gui-model/references/macos-launcher.md)：临时启动与 Finder 双击入口设计。
- [`monterey-intel-case.md`](macos-codex-gui-model/references/monterey-intel-case.md)：本次案例、兼容性记录和隔离经验。

## 🔗 官方来源

- [Codex/ChatGPT 桌面 App](https://learn.chatgpt.com/docs/app)
- [Codex CLI 命令参考](https://learn.chatgpt.com/docs/developer-commands?surface=cli)
- [Codex 环境变量](https://learn.chatgpt.com/docs/config-file/environment-variables)
- [Codex App Server](https://learn.chatgpt.com/docs/app-server)
- [Codex 模型](https://learn.chatgpt.com/docs/models?surface=app)
- [Codex 发行说明](https://learn.chatgpt.com/docs/changelog)
- [openai/codex 官方仓库](https://github.com/openai/codex)
- [Monterey 兼容性 issue #37070](https://github.com/openai/codex/issues/37070)
- [OpenAI 官方 Intel 回退包 26.715.72359](https://persistent.oaistatic.com/codex-app-prod/ChatGPT-darwin-x64-26.715.72359.zip)

Issue #37070 是 Monterey 兼容性和官方回退记录，不是完整历史版本目录。只使用 OpenAI 官方页面、`openai/codex` 官方仓库或 OpenAI 官方静态资源域名提供的文件。

## 📱 相关分享

- [15款老Mac安装codex成功 - 西瓜6](https://www.xiaohongshu.com/discovery/item/6ae2bb52000000001f00405b)
- [15年Intel老mac在老codex用最新6.1的模型 - 西瓜6](https://www.xiaohongshu.com/discovery/item/6af2ed92000000002501fbab)

小红书链接可能要求登录或在 App 中打开；页面内容与可用性由原作者和平台维护。

## 💳 获取可使用 Codex 的订阅

Codex 的使用额度通常包含在相应的 ChatGPT 计划中，具体范围和价格请查看 [OpenAI 官方计划与用量说明](https://learn.chatgpt.com/docs/pricing)。

如果想了解在国内订阅 ChatGPT Plus 等计划的社区经验，可以参考第三方项目 [farion1231/Way-to-ChatGPT-Plus](https://github.com/farion1231/Way-to-ChatGPT-Plus)。

> [!WARNING]
> 该项目不是 OpenAI 官方购买渠道，与本仓库及 OpenAI 没有隶属关系。本仓库没有审计或担保其中的支付、地区切换、Apple ID 或 API 转发方案。请优先使用官方渠道，自行核对服务条款、价格和风险；不要向任何人提供账号密码、验证码、API key 或认证文件。

## 🙏 致谢与说明

README 的信息架构参考了 [kaomei/stickman-video-director](https://github.com/kaomei/stickman-video-director)：用清晰的首屏价值说明、可复制给 AI 的入口和分步骤流程降低使用门槛。本仓库内容、兼容性结论和安全约束均基于自己的实测案例整理。

本项目是社区经验整理，不是 OpenAI 官方教程，也不隶属于 OpenAI。使用前请重新核对当前官方文档、软件签名、系统要求和账号权限。
