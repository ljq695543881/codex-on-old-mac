# 让旧款 Intel Mac 使用 Codex 和账号支持的新模型

这是一份面向普通用户的操作指南。目标是在**不升级 macOS、不修改原 Codex App、不关闭 SIP** 的前提下，先检查旧 Mac 的兼容性，再尝试让旧版 Codex 图形界面使用官方新版 CLI 后端。

本仓库记录的实测机器是 **2015 款 Intel Mac、macOS Monterey 12.7.6**。不同机器、App 版本、CLI 版本和账号权限可能得到不同结果，不能直接照搬版本号或文件路径。

> 最重要的原则：先检查，看到报告后再决定是否安装；CLI 在终端里能用新模型，不等于旧版图形界面已经成功。

## Intel Mac 无法安装最新版？先下载官方回退版本

很多 Intel 芯片的老 Mac 仍能正常使用，但由于 macOS 版本较旧，已经无法安装或启动当前最新版 Codex/ChatGPT 桌面 App。对于这类机器，可以先使用 OpenAI 提供的 Intel x86_64 回退包：

### [点击下载 OpenAI 官方 Intel 回退包：26.715.72359](https://persistent.oaistatic.com/codex-app-prod/ChatGPT-darwin-x64-26.715.72359.zip)

这个版本在本仓库的 **2015 款 Intel Mac、macOS Monterey 12.7.6** 案例中已经成功启动，并作为后续接入新版 CLI 后端的图形界面。下载地址使用 OpenAI 官方静态资源域名 `persistent.oaistatic.com`，不是第三方重打包或网盘文件。

下载前请先确认：

- 在终端运行 `uname -m`，结果应为 `x86_64`。
- 你的机器是 Intel Mac，而不是显示 `arm64` 的 Apple Silicon Mac。
- 无法安装最新版的原因确实与 macOS/硬件兼容性有关。
- 不要用它直接覆盖仍在正常工作的 App；先保留原 App 和数据，准备好回滚方式。

下载 ZIP 后解压，并按 macOS 正常的应用安装与签名检查流程打开。不要关闭 SIP，不要绕过 Gatekeeper，也不要使用第三方修改包。如果这个版本仍无法启动，应停止并根据实际 macOS、机型和报错重新检查，而不是继续尝试不明来源的旧版本。

> 重要：安装这个回退版本只解决“旧 Mac 没有可运行的图形界面”问题。它内置的 CLI 可能仍然较旧。若要在旧图形界面中实际调用账号支持的新模型，还需要继续执行下面的环境检查、官方新版 CLI 接入和端到端验证步骤。

## 按下面的步骤操作

### 第 1 步：确认你的目标和基本条件

这套方法适合以下情况：

- Mac 因系统版本较旧，无法直接运行当前最新版 Codex/ChatGPT 桌面 App。
- 现有旧版 Codex App 还能正常启动。
- 希望继续使用图形界面，而不是只在终端使用 Codex CLI。
- 接受先做临时隔离测试，成功后再制作双击启动器。

如果你的 Mac 可以正常安装官方最新版 App，应优先使用官方最新版，不必采用本方案。

### 第 2 步：准备设备信息

打开 macOS 的“关于本机”，记录或截图：

- Mac 型号和年份
- macOS 完整版本
- 处理器型号
- Codex App 版本和 Build
- 当前遇到的报错
- 想使用的模型名称

也可以在“终端”依次运行下面三条只读命令：

```sh
sw_vers
uname -m
echo "$SHELL"
```

截图前遮住序列号、Apple ID、用户名、个人路径、API key、认证令牌和会话内容。

### 第 3 步：把检查任务交给 ChatGPT 或 Codex

最简单的方式：打开 [`PROMPT.md`](PROMPT.md)，复制其中的完整提示词，连同第 2 步准备的信息一起发给网页版 ChatGPT 或另一台可用的 Codex。

第一次只允许它进行环境检查。可以补充一句：

> 先完成第一阶段只读检查并输出报告，不要安装、升级、退出 App 或修改任何配置；等我确认后再继续。

熟悉 Codex Skill 的用户，也可以使用本仓库的 [`macos-codex-gui-model`](macos-codex-gui-model) Skill。它包含同样的检查、隔离、验证和回滚要求。

### 第 4 步：检查报告，暂时不要安装

报告至少应该回答：

1. macOS 版本、CPU 架构和 Shell 环境是什么。
2. Homebrew、Node.js、npm 和独立 Codex CLI 是否已经安装。
3. 当前找到的是独立 CLI，还是 App 内置 CLI。
4. 哪个**官方** CLI 版本同时支持目标模型、Intel 架构和当前 macOS。
5. 旧版 App 是否实际读取 `CODEX_CLI_PATH`。
6. 旧 GUI 与新版 CLI 的 `app-server` 协议是否可能兼容。
7. 如何使用全新目录隔离配置、认证、SQLite、会话和 Electron 数据。
8. 测试失败后如何恢复原来的 App。

如果报告没有给出官方来源、真实二进制路径、隔离方案或回滚方案，不要继续安装。

### 第 5 步：确认后，安装官方兼容 CLI

只有在报告确认版本和来源后，再明确回复：

> 允许安装报告中选定的官方 Codex CLI。不要修改或删除现有 Codex App，不要覆盖内置 CLI，不要修改全局 PATH 和原来的 `~/.codex/config.toml`。

安装完成后，要求它验证 CLI 的真实路径、版本、CPU 架构、签名及 `app-server` 能力。不要从第三方网盘、镜像或重新打包的安装包下载。

### 第 6 步：授权一次临时隔离测试

确认备份和回滚方案可行后，再回复：

> 允许临时接入测试。只给本次 App 进程设置环境变量，使用全新的 `CODEX_HOME`、`CODEX_SQLITE_HOME` 和 Electron 数据目录；不要复制原认证、SQLite、会话或完整用户数据。

接下来通常需要：

1. 用 `⌘Q` 完全退出原 Codex App。
2. 让助手使用 `CODEX_CLI_PATH` 指向新版 CLI 的真实二进制。
3. 从全新隔离目录启动旧版 Codex 图形界面。
4. 如出现登录页面，由你本人在图形界面完成登录。

不要直接复制其他电脑的命令、用户名或路径。具体启动模板和隔离要求见 [`macos-launcher.md`](macos-codex-gui-model/references/macos-launcher.md)。

### 第 7 步：在图形界面验证是否真的成功

在启动后的旧版 Codex 图形界面中：

1. 新建一个任务。
2. 选择账号当前支持的目标模型。
3. 发送一条简单测试消息。
4. 再测试读取一个无敏感信息的文件。
5. 最后测试修改一个专门创建的一次性文件。

同时让助手核实：

- App 实际启动的是外部新版 CLI，而不是内置旧 CLI。
- GUI 与新版 `app-server` 没有协议错误。
- 新回合的完成记录确实使用目标模型和预期推理强度。
- 聊天、文件读取和文件修改均正常。

界面上仍显示旧模型名称不一定代表失败，但必须有实际完成记录证明后端用了目标模型。仅仅“CLI 能单独调用新模型”不算成功。

### 第 8 步：成功后制作双击启动器

临时测试全部通过后，可以继续要求：

> 请按照已经验证成功的路径和隔离目录，制作一个可以从 Finder 或“应用程序”双击打开的独立启动器。不要修改原 App bundle，不要覆盖内置 CLI，不要设置全局环境变量，并保留原 App 作为回滚入口。

制作完成后，再从 Finder 双击一次并重复第 7 步。验证通过后，可以把新启动器拖到 Dock。以后：

- 需要新版后端时，打开新制作的启动器。
- 需要恢复原状态时，退出测试 App，再从“应用程序”打开原 Codex App。

## 什么才算成功

以下条件必须同时满足：

- 使用的仍是旧版 Codex 图形界面。
- App 实际运行的是指定的官方新版 CLI。
- GUI 发出的新任务实际由目标模型完成。
- 基本聊天、代码读取和文件修改功能正常。
- 退出测试实例后，可以正常打开原 App，原配置和会话未被破坏。

如果模型调用成功但界面或文件功能异常，也只能算部分成功，必须如实记录。

## 本仓库的实测结果

已经验证过的组合：

- 2015 款 Intel Mac，macOS Monterey 12.7.6
- Codex App 26.715.72359，Build 5718
- App 内置 CLI 0.145.0-alpha.30
- [官方外部 CLI 0.167.0](https://github.com/openai/codex/releases/tag/rust-v0.167.0)（x86_64）
- GUI 实际完成模型：`gpt-6.1-sol`
- 实际推理强度：`high`

这个结果只证明上述组合曾经成功，不代表它永远是最新或适合其他电脑。模型可用性取决于当前账号、服务端开放范围和 `model/list` 返回结果。

## 为什么替换后端可能成功

旧 App 继续负责图形界面，新版 CLI 的 `app-server` 负责模型列表、会话、审批和模型请求。官方文档将 [App Server](https://learn.chatgpt.com/docs/app-server)定义为 Codex 客户端所使用的协议接口。

只要旧 GUI 与新版 `app-server` 仍能完成兼容的协议交互，就有可能保留旧界面，同时由新版后端识别和调用新模型。这只是“可能成功”的原理，不保证任意 App 与 CLI 版本都兼容，因此必须逐机验证进程路径、协议交互和实际完成回合。

## 重要风险

- `CODEX_CLI_PATH` 和 `CODEX_ELECTRON_USER_DATA_PATH` 属于与 App Build 相关的行为，必须在目标版本上实际验证。
- 不要复制原 SQLite、会话或完整用户数据。旧数据库可能保存原会话文件的绝对路径，导致隔离测试仍写回原目录。
- `CODEX_HOME` 和 `CODEX_SQLITE_HOME` 会影响配置、认证、日志、会话和状态位置，测试时必须使用全新私有目录。
- 不修改 App 安装包，不替换内置 CLI，不关闭 SIP，不绕过签名验证。
- 不把账号密码、验证码、API key、认证文件或完整日志上传到公开对话。
- App、CLI、模型权限和协议都会变化；长期使用前仍需重新验证。

## 官方核验入口

- [Codex/ChatGPT 桌面 App](https://learn.chatgpt.com/docs/app)
- [Codex CLI 命令参考](https://learn.chatgpt.com/docs/developer-commands?surface=cli)
- [Codex 环境变量](https://learn.chatgpt.com/docs/config-file/environment-variables)
- [Codex App Server](https://learn.chatgpt.com/docs/app-server)
- [Codex 模型](https://learn.chatgpt.com/docs/models?surface=app)
- [Codex 发行说明](https://learn.chatgpt.com/docs/changelog)
- [openai/codex 官方仓库](https://github.com/openai/codex)
- [Monterey 兼容性 issue #37070](https://github.com/openai/codex/issues/37070)
- [OpenAI 官方 Intel 回退包：26.715.72359](https://persistent.oaistatic.com/codex-app-prod/ChatGPT-darwin-x64-26.715.72359.zip)

Issue #37070 是 Monterey 兼容性和官方回退记录，不是完整历史版本目录。上面的回退包是特定 Intel 旧 Mac 案例使用的版本，不是通用最新版；下载前仍需核对 macOS、CPU 架构和实际需求。只使用 OpenAI 官方页面、`openai/codex` 官方仓库或 OpenAI 官方静态资源域名提供的文件。

## 仓库文件

- [`PROMPT.md`](PROMPT.md)：适合普通用户直接复制给 ChatGPT 的完整提示词。
- [`macos-codex-gui-model/SKILL.md`](macos-codex-gui-model/SKILL.md)：可复用的 Codex Skill。
- [`monterey-intel-case.md`](macos-codex-gui-model/references/monterey-intel-case.md)：本次案例和兼容性记录。
- [`macos-launcher.md`](macos-codex-gui-model/references/macos-launcher.md)：临时启动与 Finder 双击入口的设计要求。

## 相关小红书分享

1. [15款老Mac安装codex成功 - 西瓜6](https://www.xiaohongshu.com/discovery/item/6ae2bb52000000001f00405b)
2. [15年Intel老mac在老codex用最新6.1的模型 - 西瓜6](https://www.xiaohongshu.com/discovery/item/6af2ed92000000002501fbab)

> 小红书链接可能要求登录或在 App 中打开；页面内容与可用性由原作者和平台维护。

## 获取可使用 Codex 的订阅

Codex 的使用额度通常包含在相应的 ChatGPT 计划中，具体支持范围和价格请先查看 [OpenAI 官方计划与用量说明](https://learn.chatgpt.com/docs/pricing)。

如果想了解在国内订阅 ChatGPT Plus 等计划的社区经验，可以参考第三方项目 [farion1231/Way-to-ChatGPT-Plus](https://github.com/farion1231/Way-to-ChatGPT-Plus)。

> 该项目不是 OpenAI 官方购买渠道，与本仓库及 OpenAI 没有隶属关系。本仓库没有审计或担保其中的支付、地区切换、Apple ID 或 API 转发方案。请优先使用官方渠道，自行核对服务条款、价格和风险；不要向任何人提供账号密码、验证码、API key 或认证文件。
