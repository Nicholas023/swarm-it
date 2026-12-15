# Swarm It！🐝🔥

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Vibe](https://img.shields.io/badge/Vibe-xQc_Swarm_Mode-ff4500.svg)](#)
[![Token Budget](https://img.shields.io/badge/Token_Budget-WHAT_IS_THAT%3F-brightgreen.svg)](#)

<img width="500" height="500" alt="0e3aecb503a8426ce92dec5ff2f8fb67" src="https://github.com/user-attachments/assets/35e4b8b4-2bc1-4f09-8fe3-63a8229de696" />


> 致敬人类历史上最伟大的第一性原理 Vibe Coding：**别问，给我 fucking swarm it。**

**Swarm It！** 是一个给 **DeepSeek Harness（DSH）** 用的“赛博包工头”技能。
它的核心哲学只有六个字：**别排队，直接干。**

别跟老子扯什么“实施计划 1.0”，也别心疼那几个破 Token。把能拆的活全拆碎，把能摇的人全摇来，一拥而上，干完拿真家伙验货——**行就是行，不行继续摇人按在地上摩擦到行为止。**

GitHub：<https://github.com/Nicholas023/swarm-it>

---

## 📜 圣经出处：xQc 的“发兵”名场面

2026 年 12 月，顶流主播 xQc 在直播里用 Claude Code 和 OpenAI Codex 写 Roblox 游戏。写着写着遇到满屏 Bug，正常人开始看报错日志，而我们的天选指挥官直接对着麦克风开启了**“虫群模式（Swarm）”**：无视数千美元的 API 账单，无视快被几十个 Roblox 窗口卡冒烟的顶配 PC，只管对着 AI 狂喊“摇人！全给我上！”

以下是传世圣经语录（建议朗读并背诵）：

> **“Swarm it!”**
> —— 翻译：**给我上蜂群！**（一切罪恶与爽感的万恶之源）

> **“At this point, I've been living long enough, I don't give a crap if it crashes my PC, swarm everything to the maximum capacity! Fix the goddamn game!”**
> —— 翻译：**老子这辈子活够本了，管它会不会把电脑干死机，所有东西给我按最大容量铺满！把这该死的游戏给老子修好！**

> **“If it's expensive, so be it. I'm rich. Spawn the swarms until they break.”**
> —— 翻译：**贵就贵吧，老子有钱。无限给老子生小弟，生到系统当场罢工为止！**

> **“Swarm until there's no water left in the pond.”**
> —— 翻译：**往死里 Swarm，直到把池塘里的水彻底抽干！**

> **“EVERY 'SWARM' FEELS LIKE IM SENDING PEOPLE TO WAR. WHY DOES IT FEEL SO GOOD?”**
> —— 翻译：**每次喊出“SWARM”都像在派千军万马上战场。为什么这种感觉这么他妈爽？！**

从那一刻起，**Swarm** 不再是一个单词，而是一种精神状态：**拒绝单线程磨洋工，拒绝省钱式降智，只要还有并发名额，就往死里摇人。**

---

## ⚔️ 我们的四条“军规”（人话版）

为了防止真像 xQc 那样把自家代码库炸成一锅粥，我们把疯癫留给了口号，把严谨留给了后台（`SKILL.md`）：

1. **见怪就开团，名额直接拉满**
   只要你喊一声 `/swarm-it`，主 AI（Lead）绝不跟你废话问“请问是否确认开始？”。它会第一时间看一眼 DSH 池子里还能塞几个小弟（`list_agents`），然后把活拆成最小块，**一秒钟全踢出去干活**。空出一个位置补一个，绝不让算力闲着。
2. **穷家富路，小弟必须吃饱**
   绝不为了省那点上下文 Token 就给小弟发个“太长不看版摘要”。源码、需求、验收标准整份往小弟脸上拍，让它们自己深度思考、独立推理——**要的就是全盛状态，不要残血凑数。**
3. **画好地盘，不许抢同一把铲子**
   xQc 翻车是因为十几个 AI 同时改同一个文件，改完互相覆盖当场去世。在这里，**一文件一写者**，每个人划好自己的责任田，谁也不许越界顺手牵羊；公共配置和最终汇总由大队长统一收口。
4. **打完不许吹牛，拿测试结果说话**
   活干完了？代码冻结！立刻摇一帮冷血无情的“质检员”（测试、Code Review、边界找茬）同时进场挑刺。抓出 Bug 就按地盘并发修，修完再找**另一个**质检员复验（绝不许自己给自己盖“合格章”）。**拿不出终端跑通的证据，谁也别想下班。**

---

## 📦 把军团领回家（安装）

没依赖，没脚本，纯绿色文件夹，直接往 DSH 的 `skills` 目录里一扔就行（**注意：别套娃，保证 `<技能根>/swarm-it/SKILL.md` 这层路径是对的**）。

### 扔进当前项目（推荐，随用随走）

Git Bash / Linux / macOS：

```bash
mkdir -p .dsh/skills
git clone https://github.com/Nicholas023/swarm-it.git .dsh/skills/swarm-it
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force .dsh/skills | Out-Null
git clone https://github.com/Nicholas023/swarm-it.git .dsh/skills/swarm-it
```

- 项目根 = 最近的、包含 `.git` 的祖先目录；没有 `.git` 就按当前 cwd。
- 装好后入口应该是 `<项目根>/.dsh/skills/swarm-it/SKILL.md`，不是 `.../swarm-it/swarm-it/SKILL.md`。
- 想更新：进入 `.dsh/skills/swarm-it` 跑 `git pull --ff-only`。

### 装到用户级（所有项目都能喊）

Git Bash / Linux / macOS：

```bash
mkdir -p ~/.dsh/skills
git clone https://github.com/Nicholas023/swarm-it.git ~/.dsh/skills/swarm-it
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$HOME/.dsh/skills" | Out-Null
git clone https://github.com/Nicholas023/swarm-it.git "$HOME/.dsh/skills/swarm-it"
```

如果设置了 `DSH_HOME`，用户级根目录就是该变量下的 `skills/`。不想 clone 也可以去 GitHub 点 **Code → Download ZIP**，解压后把整个包放进 `<技能根>/swarm-it/`。

### 装完确认 DSH 有没有看见

- **谁优先**：项目级 `project-dsh`（rank 100）压过用户级 `user-dsh`（rank 400），数字越小越优先。
- **只认一层**：DSH 只认 skills 根目录顶层的 `<name>/SKILL.md` 或扁平 `<name>.md`，不会递归翻包；套娃目录直接隐身。
- **刷新**：watcher 通常会在下一次目录刷新时让新 skill 现身。还没看见？先检查路径和文件名，再重新加载页面或开新会话，别急着重启献祭进程。

---

## 🚀 开团指南：怎么喊、怎么验

最直接的开团口令：

```text
/swarm-it 任务…
```

嘴替示例：

```text
/swarm-it 把这个满屏 Bug 的游戏修好：按模块拆到最细，能并行的全部铺开，测试和审查同时上，修到有证据地通过。
```

```text
/swarm-it 把这仓库的导出模块拆成 CSV 和 JSON 两条路径并行实现，接口不许炸，测试补齐，拿验证结果说话。
```

```text
/swarm-it 以最大并行度调研这三个缓存方案，分别查证一致性、运维成本和适用场景，最后给推荐和依据。
```

用户侧直接输入 `/swarm-it`，模型侧通过 DSH 的 `skill` 工具加载 `swarm-it`。`Swarm It！` 是展示名，`/swarm-it` 是调用名——喊口号和按开关是两回事。

加载后，主 AI（Lead）会直接开始找活、拆活、派活；它不会先问“要不要开始”（除非真的缺关键信息，或者权限、审批、沙箱把它拦住了）。你也不用先写并发计划或 worker 名单。

## 🧾 技术边界：梗很疯，账要清

- **名额看实时，不看嗓门。** 发批前用 `list_agents({})` 看 `running` / `limit`；不同环境可能不同，别把 8 当宇宙常数。名额满了就留就绪队列，完成通知一来就补位；没工具、没权限、深度到顶或名额为 0，就 lead 自己上、尽量并行自己的工具调用——不假装已经派了千军万马。
- **“无限预算”是态度，不是物理量。** 不因成本主动砍上下文、推理、反例或验证；但不会凭空生成上下文窗口、Token、API 配额。截断了就分段读、续读、保存原文定位并登记未覆盖；配额或权限卡住了就如实记录，不编。
- **写域隔离是协议，不是魔法。** DSH 委派工具不接受 `cwd`，子级默认共享调用者工作区，也没有跨 agent 自动文件锁。隔离靠写者—路径映射、单写者纪律；环境允许时可提前准备独立目录/worktree 并写进简报，由集成者合并。
- **验证不是走过场。** 修改冻结后，功能测试、回归、独立 diff 审查、对抗性边界验证一起上；缺陷按不重叠文件簇并发修，独立复验，最后在最终候选上全量回归，lead 亲自审完整 diff。未运行、被环境卡住或未覆盖的验收项，不许写成通过。
- **它是技能，不是许愿机。** 技能只是给 agent 的指令，不改变 DSH 的并发容量、工具组合或权限。固定提速倍数和“必然全绿”这里都不卖。

## ✅ 验收：技能醒没醒

1. 在 DSH 里输入 `/swarm-it ...`，或用 `skill` 工具加载 `swarm-it`：技能目录应该出现它，并返回 `SKILL.md` 正文；README 这个话痨不会被当成技能正文。
2. 五个技能文件要在：`SKILL.md`、`README.md`、`references/worker-brief.md`、`references/coordination.md`、`references/verification.md`；仓库里另有 `LICENSE` 和 `.gitignore`。
3. 入口必须在 `<技能根>/swarm-it/SKILL.md`，frontmatter 的 `name` 是 `swarm-it`，`description` 非空且不超过 500 字符。
4. 扔一个能并行的只读审查任务试跑：看它是否先看 `list_agents` 容量、按写域分工、最后带证据回来，而不是开会开到一半说“看起来没问题”。

## 🛑 什么时候别 Swarm

- **单点小改、一句话问答、完全线性依赖**：拆开的成本比收益高，直接干。
- **所有活都挤在同一个文件里**：画不出互不重叠的写域，强行并发只会互相踩脸。
- **当前会话没子代理工具或权限**：技能会老实降级为 lead 自己上；真想看百团大战，先把能力和授权补齐。

## 📄 License

[MIT License](LICENSE)。拿去用、拿去改、拿去喊 “Swarm it!”。记得别把锅甩给 README。

> 典故和语录来自社区流传版本，README 负责有梗，`SKILL.md` 负责真的有活；DSH 的硬限制不会因为多喊两声就消失。

---

**Swarm It！** 的“暴力效率”止于真实边界：在给定约束内把有效的并行度用足、把验证做全。Swarm until there's no water left in the pond——只不过池塘有边界，证据要留在岸上。
