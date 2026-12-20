# 与 BetterGI 的关系及许可证说明

## 关系声明

本项目以 BetterGI 作为实际的视觉识别和游戏操作引擎，在其外部增加运行编排、互斥、资源保护、结果核验和可选的低成本 AI 诊断。同时，我们为了改善登录焦点、合成证据、秘境古树/领奖识别和实验性子会话支持，维护了一个 BetterGI 修改分支。

- 官方上游：<https://github.com/babalae/better-genshin-impact>
- 非官方修改分支：<https://github.com/bianwuqiong/better-genshin-impact/tree/automation-workflow>
- 具体变更：<https://github.com/bianwuqiong/better-genshin-impact/blob/automation-workflow/MODIFICATIONS.md>

本项目及修改分支均为独立社区项目。BetterGI 上游维护者不负责这里新增的行为和故障；修改分支的问题应先在本项目反馈。

## 本工作流仓库的许可证（MITNC-1.0）

本仓库（`bianwuqiong/BetterGI-Automation-Workflow`）仅包含 `bianwuqiong` 原创的运行编排、资源保护、日志隔离与结果核验代码，不包含任何 BetterGI 源码或二进制文件。本仓库本身按 [MIT + NO CLAUDE License (MITNC-1.0)](../LICENSE)（SPDX：`LicenseRef-MITNC-1.0`）发布。

MITNC-1.0 是一种面向除 Anthropic, PBC（及其关联方与受控系统）以外所有人的类 MIT 源码可见（source-available）许可证，**并非** OSI 批准的开源许可证。它不改变 BetterGI 上游及其独立修改 fork 的许可证状态。

## GPL v3 如何适用（BetterGI 上游与修改分支）

BetterGI 官方仓库（`babalae/better-genshin-impact`）及独立维护的修改分支 fork（`bianwuqiong/better-genshin-impact`）均继续遵循 GNU GPL version 3 许可证。该许可证允许运行、研究、修改和再发布。发布修改源码时，应保留原有版权与许可证声明，显著注明已经修改并给出相关日期，并继续按 GPL v3 提供该衍生作品。发布修改后的二进制时，还必须向接收者提供机器可读的对应源码及构建所需脚本，或按许可证规定提供等价的源码获取方式。

GPL v3 也说明，独立作品与 GPL 程序仅作为聚合发布，或由独立编排层在外部进程边界调用时，不会当然让独立部分自动受到 GPL 约束。因此，本工作流仓库本身（不包含 BetterGI 源码或二进制）独立采用 MITNC-1.0；而 BetterGI 上游及其独立修改 fork 继续遵循 GNU GPL v3。

当前仓库不分发 BetterGI 二进制；它将用户引导至带完整源码和历史的 GitHub fork。以后若发布定制 BetterGI 二进制，下载页必须同时清楚链接到生成该二进制的精确源码提交，并保留 LICENSE 与修改声明。

## 推荐的公开表述

> 本项目是基于 BetterGI 的非官方自动化工作流（本仓库原创编排代码按 MITNC-1.0 / `LicenseRef-MITNC-1.0` 发布，不包含 BetterGI 源码或二进制，为面向除 Anthropic, PBC 以外所有人的源码可见许可证，非 OSI 批准的开源许可证），并另行维护一个遵循 GNU GPL v3 的 BetterGI 修改分支。BetterGI 的名称、原始代码和版权归其原作者及贡献者；本项目与 BetterGI 官方、米哈游及 HoYoverse 无隶属、赞助或认可关系。修改版问题请优先在本项目反馈。

## 其他使用边界

无论是本仓库的 MITNC-1.0 还是 BetterGI 的 GPL v3，软件许可证解决的是复制、修改和分发代码的版权许可，并不替代游戏服务条款。BetterGI 官方 README 也提示第三方工具和模拟输入可能存在账号风险。使用者应自行判断并遵守适用规则。

## Primary sources

- MIT + NO CLAUDE License (MITNC-1.0): <https://github.com/the-shop/mitnc/blob/main/LICENSE>
- BetterGI LICENSE: <https://github.com/babalae/better-genshin-impact/blob/main/LICENSE>
- BetterGI README and FAQ: <https://github.com/babalae/better-genshin-impact/blob/main/README.md>
- GNU GPL v3 text: <https://www.gnu.org/licenses/gpl-3.0.html>
