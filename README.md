# BetterGI Automation Workflow

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)
[![Tests](https://github.com/bianwuqiong/BetterGI-Automation-Workflow/actions/workflows/tests.yml/badge.svg)](https://github.com/bianwuqiong/BetterGI-Automation-Workflow/actions/workflows/tests.yml)

中文 | [English](#english)

一个面向 Windows 的原神日常自动化编排与核验项目。BetterGI 继续负责画面识别、路径、战斗和模拟输入；本项目负责一次运行的任务选择、互斥、时间预算、资源/VPN 保护、画质切换、日志隔离以及完成证据。

当前固定为 **2026-10-08 基线**（包含 0.2.2 之后的改动），见[基线说明](docs/BASELINE_2026-10-08.md)。核心日常已完成实机全流程闭环验证（支持 Windows RDP 桌面分身后台免打扰与前台录屏双入口）；启动前支持联动 HoYoLAB 官方网页签到；邮件领取、浓缩合成、秘境结算与委托派遣均已支持精准机器事件核验；仓库不提供 BetterGI 或原神二进制文件。

## 与 BetterGI 的关系

本项目建立在 [BetterGI](https://github.com/babalae/better-genshin-impact) 之上，并维护一个用于工作流的[非官方 BetterGI 修改分支](https://github.com/bianwuqiong/better-genshin-impact/tree/automation-workflow)。修改分支改善了启动焦点、合成证据、秘境阶段边界、古树/领奖识别、邮件防吞与弹窗安全关闭、后台无窗口根实例直接激活以及桌面子会话（Child Session）凭据安全管理。

本项目不是 BetterGI 官方版本，也未获得 BetterGI、米哈游或 HoYoverse 的隶属、赞助或认可。上游代码和版权归 BetterGI 原作者及贡献者；修改版问题请先在本仓库反馈。完整声明见 [NOTICE.md](./NOTICE.md) 和 [许可证说明](./docs/UPSTREAM_AND_LICENSE.md)。

BetterGI 上游及独立维护的修改版 fork 使用 GNU GPL v3，允许修改和再发布，但需要保留声明、显著标记修改并继续按 GPL v3 提供修改版；分发二进制时还要提供对应源码。本工作流仓库本身（仅包含 `bianwuqiong` 原创的编排与核验代码，不包含 BetterGI 源码或二进制）采用 [MIT + NO CLAUDE License (MITNC-1.0)](./LICENSE)（SPDX：`LicenseRef-MITNC-1.0`），即面向除 Anthropic, PBC 以外所有人的类 MIT 源码可见（source-available）许可证，并非 OSI 批准的开源许可证。

## 主要能力

- `core` 核心日常：HoYoLAB 网页签到（启动前）➜ 领取邮件（收取签到等奖励）➜ 合成浓缩树脂 ➜ 自动秘境清理可用树脂 ➜ 领取每日委托奖励及重新派遣。
- `extras` 扩展日常：地脉花和尘歌壶等额外奖励节点，与核心耗时分开衡量。
- 双启动模式：Windows 本地桌面分身（Child Session，后台免打扰静默执行）与前台可见模式（支持 FFmpeg HWND 窗口级高清录屏与覆盖率校验）。
- 每次生成唯一 OneDragon 配置与 `runId`，避免跨次日志和奖励混算。
- 依据库存差、树脂使用、奖励识别和明确结束事件核验结果，不把“点击过”视为成功。
- VPN 进程、可用内存、任务阶段和总时长保护；保护触发时停止本次拥有的进程。
- 自动化前保存手动画质，应用自动化低画质，游戏退出后恢复；异常中断可恢复。
- 正常执行不需要 AI；失败时可以把精简的 `agent-context.json` 交给低成本模型分析。

## 隐私设计

公开仓库只包含源码和匿名示例。以下内容由 `.gitignore` 排除：

- BetterGI 安装目录、构建产物和模型文件；
- `logs/`、`state/`、截图、进程转储和远程控制记录；
- 本机路径、账号/UID、注册表完整导出、培养目标和库存；
- `.env`、密钥、令牌、支付信息和二进制文件。

每次公开提交前运行：

```powershell
python scripts/audit_public_tree.py --tracked
```

## 环境要求

- Windows 10/11 x64；
- Python 3.10 或更高版本；
- .NET 8 SDK（自行构建修改版 BetterGI 时）；
- 原神简体中文界面；
- 16:9 分辨率。BetterGI 上游推荐 `1920x1080` 窗口化、默认亮度，并要求关闭 HDR/滤镜。

## 安装

1. 克隆本仓库：

   ```powershell
   git clone https://github.com/bianwuqiong/BetterGI-Automation-Workflow.git
   cd BetterGI-Automation-Workflow
   ```

2. 获取带完整 GPL 源码的 BetterGI 修改分支：

   ```powershell
   git clone --recurse-submodules --branch automation-baseline-2026-10-08 --single-branch `
     https://github.com/bianwuqiong/better-genshin-impact.git better-genshin-impact
   dotnet build better-genshin-impact\BetterGenshinImpact.sln -c Release
   ```

   固定基线的源码标签为 [`automation-baseline-2026-10-08`](https://github.com/bianwuqiong/better-genshin-impact/tree/automation-baseline-2026-10-08)，提交 `d8c0aa238a949d7d74bfe5087f3a48e39771575a`。使用前应核对对应提交并阅读 `MODIFICATIONS.md`。

3. 初始化不会进入 Git 的本地配置：

   ```powershell
   powershell -NoProfile -ExecutionPolicy Bypass -File scripts/initialize_config.ps1
   ```

4. 编辑 `config/settings.json`，填写 `bettergiExe`、`bettergiLogDir` 和 `gameExe`。可选 VPN 保护与前台进程清理默认关闭，避免在其他电脑上结束未知程序。

5. 首次打开 BetterGI，让它生成 `User/config.json`。确认自动秘境与地脉配置不允许使用脆弱树脂，再把 `config/one-dragon.example.json` 复制为 BetterGI 的 `User/OneDragon/DailyOneDragon.json`，或在界面中建立同名配置。

6. 至少填写并核实 `goals.json`。纯圣遗物目标只需要 `artifactDomain`，不需要天赋日历或书本库存；如果配置天赋升级目标，再运行 `scripts/initialize_config.ps1 -IncludeTalentPlanning` 并核实 `domain-calendar.json` 与 `book-progress.json`。缺少必要数据会阻止自动秘境计划。

## 验证与运行

运行离线测试：

```powershell
python -B -m unittest discover -s tests -v
```

先预览，不启动游戏：

```powershell
powershell -NoProfile -File scripts/run_task.ps1 -Task '合成树脂' -DryRun
```

保持 `checkpointOnly=true`，逐项实机验证：

```powershell
powershell -NoProfile -File scripts/run_task.ps1 -Task '合成树脂'
powershell -NoProfile -File scripts/run_task.ps1 -Task '自动秘境'
powershell -NoProfile -File scripts/run_task.ps1 -Task '领取每日奖励'
```

确认所有节点在目标电脑上通过后，才把 `checkpointOnly` 改为 `false` 并运行完整核心流程：

```powershell
powershell -NoProfile -File scripts/run_daily.ps1 -NoDelay -Profile core
```

安装按需、无定时触发器的桌面入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/install_one_click_launcher.ps1
```

## 结果与 AI

每次运行的权威结果位于 `logs/runs/<runId>/result.json` 和同目录 `bettergi.log`。`results.json` 只指向最近一次真实运行，必须结合 `runId` 与游戏日使用。

AI 不是正常流程依赖。失败、部分完成或证据不足时，优先读取 `agent-context.json`；模型只能报告、要求更多证据或建议一个单项重试，不能自动执行建议。参见 [AI_WORKFLOW.md](./docs/AI_WORKFLOW.md)。

## 使用风险

本项目不读写游戏内存，也不修改游戏文件，但使用第三方自动化和模拟输入仍可能违反游戏服务条款或带来账号风险。软件许可证不代表游戏运营方授权。请阅读 BetterGI 上游 FAQ，并自行决定是否使用。

## 支持项目

本项目始终免费且源码可见（source-available，采用 MITNC-1.0，非 OSI 批准的开源许可证）。如果它帮助到了你，可以通过[支付宝、微信支付或 PayPal 自愿赞助后续维护](./SUPPORT.md)。赞助不影响软件功能、授权或问题处理。

## 许可证

本工作流仓库本身（`bianwuqiong` 原创的编排与核验代码，不包含 BetterGI 源码或二进制）按 [MIT + NO CLAUDE License (MITNC-1.0)](./LICENSE)（SPDX：`LicenseRef-MITNC-1.0`）发布，是一种面向除 Anthropic, PBC 以外所有人的类 MIT 源码可见（source-available）许可证，并非 OSI 批准的开源许可证。BetterGI 上游（`babalae/better-genshin-impact`）及独立修改 fork（`bianwuqiong/better-genshin-impact`）仍按 GNU GPL v3 发布，其原始版权和许可证声明保持不变。详见 [NOTICE.md](./NOTICE.md) 和 [UPSTREAM_AND_LICENSE.md](./docs/UPSTREAM_AND_LICENSE.md)。

---

## English

BetterGI Automation Workflow is a Windows orchestration and evidence layer for Genshin Impact daily tasks. BetterGI remains responsible for computer vision, navigation, combat, and simulated input; this repository adds per-run configuration, locking, budgets, resource guards, graphics-profile leasing, log isolation, and completion verification.

The current version is the **2026-10-08 baseline**, including changes after 0.2.2; see [baseline notes](docs/BASELINE_2026-10-08.md). Continuous full `core` execution has been validated end-to-end under Windows RDP Child Session (non-intrusive background mode) and foreground recording mode, with preflight HoYoLAB web check-in integration and structured machine event verification. No BetterGI or game binaries are distributed here.

### Relationship to BetterGI

The project depends on [BetterGI](https://github.com/babalae/better-genshin-impact) and maintains an [unofficial modified fork](https://github.com/bianwuqiong/better-genshin-impact/tree/automation-workflow). It is not affiliated with, sponsored by, or endorsed by BetterGI, miHoYo, or HoYoverse. Upstream code and copyrights remain with the BetterGI authors and contributors. Report fork-specific problems here first.

BetterGI upstream and the separate modified fork (`bianwuqiong/better-genshin-impact`) remain licensed under GNU GPL v3. Modified BetterGI source may be redistributed when notices are preserved, changes and dates are identified, and the derivative remains under GPL v3. Distributing a modified binary also requires corresponding source access. This workflow repository itself (original orchestration and verification code by `bianwuqiong`, containing no BetterGI source or binaries) is licensed under the [MIT + NO CLAUDE License (MITNC-1.0)](./LICENSE) (SPDX: `LicenseRef-MITNC-1.0`), a source-available MIT-style license for everyone except Anthropic, PBC (not OSI-approved open source). See [NOTICE.md](./NOTICE.md) and [UPSTREAM_AND_LICENSE.md](./docs/UPSTREAM_AND_LICENSE.md).

### Quick start

1. Clone this repository and the pinned `automation-workflow` branch of the modified BetterGI fork.
2. Build BetterGI with the .NET 8 SDK.
3. Run `scripts/initialize_config.ps1` and fill the local configuration. Artifact-only goals do not require the talent calendar or book inventory; add `-IncludeTalentPlanning` when configuring talent upgrades.
4. Keep `checkpointOnly=true` while validating each live task.
5. Run the unit tests and a dry preview before any live task.
6. Enable the full `core` only after every checkpoint succeeds on the target machine.

Normal execution has no AI or API dependency. AI is an optional post-failure diagnostic layer that reads the minimized `agent-context.json`; it never performs automatic replay or upgrades an unknown outcome to success.

Third-party automation and simulated input may violate game terms or create account risk even when no game files or process memory are modified. Users are responsible for deciding whether and how to use the software.

### Support the project

This project will remain free and source-available (under MITNC-1.0, not OSI-approved open source). If it helped you, you may [voluntarily support continued maintenance through Alipay, WeChat Pay, or PayPal](./SUPPORT.md). Sponsorship does not affect software functionality, licensing, or issue handling.

### License

This workflow repository itself (original orchestration and verification code by `bianwuqiong`, containing no BetterGI source or binaries) is licensed under the [MIT + NO CLAUDE License (MITNC-1.0)](./LICENSE) (SPDX: `LicenseRef-MITNC-1.0`), a source-available MIT-style license for everyone except Anthropic, PBC (not OSI-approved open source). BetterGI upstream (`babalae/better-genshin-impact`) and the separate modified fork (`bianwuqiong/better-genshin-impact`) remain licensed under GNU GPL v3. See [NOTICE.md](./NOTICE.md) and [UPSTREAM_AND_LICENSE.md](./docs/UPSTREAM_AND_LICENSE.md).
