<div align="center">

<img src="assets/banner.svg" width="100%" alt="coding-skills: 让编程 agent 守住工程的基本功 · Engineering basics for coding agents.">

[![Skills](https://img.shields.io/badge/skills-7-16161D)](#skills) [![License: MIT](https://img.shields.io/badge/license-MIT-16161D)](LICENSE) [![Claude Code](https://img.shields.io/badge/Claude_Code-skills-E4533A)](#install) [![Codex](https://img.shields.io/badge/Codex-skills-E4533A)](#install)

</div>

按任务选择需要的工程方法。保留产品决定，用实际场景验证测试、修复和架构取舍，方便下一次会话接手。

<sub>Choose engineering methods by task. Preserve product decisions and verify changes against real behavior so the next session can pick up the work.</sub>

<a id="skills"></a>

## 技能 · Skills

<table>
<tr><td colspan="2"><b>规划</b> · <sub>Plan</sub></td></tr>
<tr>
<td width="96" align="center"><img src="assets/frames/spec-grill.svg" width="84" alt=""></td>
<td><a href="skills/spec-grill/SKILL.md"><b>spec-grill</b></a> · 追问<br>
澄清影响结果的取舍，必要时深入追问，交付时核对漏做、多做和做错。<br>
<sub>Clarifies consequential choices and checks for missing, extra or incorrect behavior.</sub></td>
</tr>
<tr><td colspan="2"><b>实现</b> · <sub>Build</sub></td></tr>
<tr>
<td width="96" align="center"><img src="assets/frames/test-first.svg" width="84" alt=""></td>
<td><a href="skills/test-first/SKILL.md"><b>test-first</b></a> · 测试<br>
从契约或已知失败设计测试，独立推导期望值，核实失败原因，按场景采用测试先行。<br>
<sub>Tests observable contracts with independent expectations and checks why a failing test fails.</sub></td>
</tr>
<tr>
<td width="96" align="center"><img src="assets/frames/bug-diagnosis.svg" width="84" alt=""></td>
<td><a href="skills/bug-diagnosis/SKILL.md"><b>bug-diagnosis</b></a> · 调试<br>
用失败样本、日志或可重复的操作定位问题，在原始场景下验证修复。<br>
<sub>Uses failing samples, logs or reproducible checks to diagnose faults and retest the original scenario.</sub></td>
</tr>
<tr><td colspan="2"><b>检查</b> · <sub>Review</sub></td></tr>
<tr>
<td width="96" align="center"><img src="assets/frames/arch-review.svg" width="84" alt=""></td>
<td><a href="skills/arch-review/SKILL.md"><b>arch-review</b></a> · 架构<br>
从改动证据、耦合和恢复成本判断是否拆分，给出验证办法。<br>
<sub>Compares the cost of keeping or changing module boundaries and proposes verifiable fixes.</sub></td>
</tr>
<tr><td colspan="2"><b>沉淀</b> · <sub>Keep</sub></td></tr>
<tr>
<td width="96" align="center"><img src="assets/frames/session-retro.svg" width="84" alt=""></td>
<td><a href="skills/session-retro/SKILL.md"><b>session-retro</b></a> · 复盘<br>
按适用范围记录反馈，区分同一处返修与独立复现，有依据时再提议修改规则。<br>
<sub>Records feedback in context, distinguishes repeated edits from independent recurrences and proposes changes when the evidence supports them.</sub></td>
</tr>
<tr>
<td width="96" align="center"><img src="assets/frames/agent-doc-writing.svg" width="84" alt=""></td>
<td><a href="skills/agent-doc-writing/SKILL.md"><b>agent-doc-writing</b></a> · 写法<br>
让 skill、CLAUDE.md 和 AGENTS.md 保留能改善结果的约束、经验和验收依据。<br>
<sub>Writes focused skill and project guidance and checks its effects against realistic tasks.</sub></td>
</tr>
<tr><td colspan="2"><b>全程</b> · <sub>Workflow</sub></td></tr>
<tr>
<td width="96" align="center"><img src="assets/frames/engineering-autonomy.svg" width="84" alt=""></td>
<td><a href="skills/engineering-autonomy/SKILL.md"><b>engineering-autonomy</b></a> · 自治<br>
接手跨模块改造、迁移或效果评测。先明确要保留的行为，反复失败时独立排查，最后用实际交付版本验收。<br>
<sub>Coordinates complex changes, migrations and evaluations. Identifies what must keep working, seeks independent evidence when fixes fail and checks the delivered version.</sub></td>
</tr>
</table>

<a id="install"></a>

## 安装 · Install

**让 AI 帮你装**：把这句话发给 Claude Code 或 Codex，默认装上这里的全部技能；只想装其中几个，就在后面写上名字。

```text
帮我安装这个仓库里的技能：https://github.com/chipfighter/coding-skills
```

<sub>Or in English: “Install the skills from https://github.com/chipfighter/coding-skills”. Add names to install only some.</sub>

在 Antigravity 中也可以使用 engineering-autonomy。将整个技能目录放在 `~/.gemini/config/skills/` 下。 <sub>For Antigravity, place the entire `engineering-autonomy` folder under `~/.gemini/config/skills/`.</sub>

**手动装**：把 `skills/` 里要用的文件夹整个复制过去，然后重开一个会话。

| 客户端 · Client | 复制到 · Copy into |
|---|---|
| Claude Code | `~/.claude/skills/<名字>/` |
| Codex | `~/.agents/skills/<名字>/` |

<details>
<summary>给安装它的 AI · For the installing agent</summary>

只装 `skills/` 下的文件夹，每个都整个复制，里面的文件一个不落；仓库里其他东西不用装。用户没说装哪个就全部装上。目标位置已有同名文件夹时，先问用户是覆盖还是保留。装完提醒用户重开会话。

<sub>Install only the folders under `skills/`, each copied whole with every file inside; nothing else in the repo is needed. Install all of them unless the user named some. Ask before replacing a folder of the same name, and remind the user to start a new session.</sub>

</details>

## 需要什么 · Requirements

- 使用 Git 和项目已有的构建、检查与测试工具。<sub>Uses Git and the project's existing build and verification tools.</sub>

## 同系列 · Series

- `01` [aigc-skills](https://github.com/chipfighter/aigc-skills) — 把 AI 生图生视频，变成可以导演的事 · 7 个技能
- `02` [video-skills](https://github.com/chipfighter/video-skills) — 用代码做有风格的短视频 · 2 个技能
- `03` [design-skills](https://github.com/chipfighter/design-skills) — 界面和标志，先定方向再动手 · 2 个技能
- `04` **coding-skills**（这里）— 让编程 agent 守住工程的基本功 · 7 个技能

## 许可 · License

MIT，见 [LICENSE](LICENSE)。

收进来的第三方代码保留各自的许可证 · Third-party code keeps its own license:

- [skills/agent-doc-writing/THIRD_PARTY.md](skills/agent-doc-writing/THIRD_PARTY.md)
- [skills/arch-review/THIRD_PARTY.md](skills/arch-review/THIRD_PARTY.md)
- [skills/bug-diagnosis/THIRD_PARTY.md](skills/bug-diagnosis/THIRD_PARTY.md)
- [skills/spec-grill/THIRD_PARTY.md](skills/spec-grill/THIRD_PARTY.md)
- [skills/test-first/THIRD_PARTY.md](skills/test-first/THIRD_PARTY.md)
