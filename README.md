# Swarm It！ 使用说明

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Swarm It！ 是给 DeepSeek Harness（DSH）用的一项并行执行技能（skill）：它把一项任务拆成可并行的部分，在运行时允许的范围内组织多个 agent（智能体）协作，再由主 agent（lead）整合并验证结果。它不是独立程序，也不新增命令行工具。

GitHub 仓库：<https://github.com/Nicholas023/swarm-it>

## 名称与标识符

- **展示名**：`Swarm It！`，用于标题、交流与推荐写法。
- **DSH skill 名 / 目录名**：`swarm-it`。DSH 要求 skill 的 `name` 为 kebab-case（只能由小写字母、数字和连字符组成，不能包含空格或感叹号）；因此 `SKILL.md` 的 frontmatter 使用 `name: swarm-it`，界面里的显式调用名也是 `/swarm-it`。

## 作用与触发

当你要以**最大并行度 / 蜂群式并行执行**一项任务，或直接调用、加载、引用 `swarm-it` 时使用。技能被触发后要求 agent **立即执行**：不先反问“要不要现在开始”，也不需要你先写一份并发计划、角色表或 worker 简报；只有遇到真实阻塞时才提问。

它仍然受 DSH 的权限、沙箱、审批与模型限制约束（见[关键设计约定](#关键设计约定)）。

## 包内容

```text
swarm-it/（本仓库根目录）
├── SKILL.md
├── README.md
├── LICENSE
├── .gitignore
└── references/
    ├── worker-brief.md
    ├── coordination.md
    └── verification.md
```

| 文件 | 作用 |
| --- | --- |
| `SKILL.md` | 技能入口与元数据：名称、触发条件，以及从立即开干、容量内派工到并行验证、修复与最终报告的执行规程。 |
| `README.md` | 本说明：面向人的安装、用法、设计边界与自检清单。 |
| `LICENSE` | MIT 开源许可证。 |
| `references/worker-brief.md` | 给 lead 的 worker 简报参考：必填字段、四类可复制模板（实现、只读调查、审查验证、缺陷修复）、`subagent` / `subagent_fork` 选型与写权边界。 |
| `references/coordination.md` | 供 lead 使用的并发协调参考：共享任务账本、实时容量调度与补位、消息与中断、防冲突和共享资源约定、异常恢复与收尾清单。 |
| `references/verification.md` | 验证与并发修复参考：冻结候选、并行验证与证据要求、按根因分簇的独占修复与独立复验。 |

## 安装

本仓库根目录就是可安装的 skill 包；仓库名与 `SKILL.md` 中的 `name` 都是 `swarm-it`。安装不需要运行脚本或改动其他文件，目标 skills 目录不存在时先创建它。安装后入口必须是技能根目录顶层的 `swarm-it/SKILL.md`。

### 项目级（推荐）

在项目根目录执行。Git Bash / shell：

```bash
mkdir -p .dsh/skills
git clone https://github.com/Nicholas023/swarm-it.git .dsh/skills/swarm-it
```

PowerShell：

```powershell
New-Item -ItemType Directory -Force .dsh\skills | Out-Null
git clone https://github.com/Nicholas023/swarm-it.git .dsh\skills\swarm-it
```

- **项目根**：最近的、包含 `.git` 的祖先目录；找不到 `.git` 时使用当前工作目录（cwd）。
- 安装后的入口应为 `<项目根>/.dsh/skills/swarm-it/SKILL.md`，**不要多套一层**（避免出现 `.../skills/swarm-it/swarm-it/SKILL.md`）。
- 更新时在 `.dsh/skills/swarm-it` 内执行 `git pull --ff-only`。

### 用户级

Git Bash / shell：

```bash
mkdir -p ~/.dsh/skills
git clone https://github.com/Nicholas023/swarm-it.git ~/.dsh/skills/swarm-it
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$HOME\.dsh\skills" | Out-Null
git clone https://github.com/Nicholas023/swarm-it.git "$HOME\.dsh\skills\swarm-it"
```

若部署设置了 `DSH_HOME`，用户级 skill 根目录对应该变量下的 `skills/`。

也可以在 GitHub 页面选择 **Code → Download ZIP**，解压后把仓库中的 `SKILL.md`、`README.md`、`LICENSE` 与 `references/` 放到 `<技能根>/swarm-it/`，并确认 `<技能根>/swarm-it/SKILL.md` 存在。

### 发现、优先级与刷新

- **同名优先级**：项目级 `project-dsh`（rank 100）优先于用户级 `user-dsh`（rank 400）——rank 数值越小优先级越高；同一名称同时存在时，项目级版本胜出。
- **不递归发现**：DSH 本地 skill 只识别 skills 根目录顶层的 `<name>/SKILL.md`（以及扁平的 `<name>.md`），不会递归搜索嵌套包。目录层级、目录名、`SKILL.md` 文件名和 frontmatter 都要正确。
- **刷新**：watcher 会在下一次目录刷新时使新增的 skill 可见。若当前会话还没看到 `swarm-it`，先核对上面的路径与文件名；仍未出现时，重新加载页面或开始新会话再试。不要把重启 DSH 当成必做步骤。

## 用法

直接说出任务，并显式调用技能。最直接的写法是 `/swarm-it 任务…`：

```text
/swarm-it 任务…
```

示例（一两句即可）：

```text
/swarm-it 把这个仓库的导出模块拆成 CSV 与 JSON 两条路径并行实现，保持现有接口兼容，补齐测试并给出验证结果。
```

```text
/swarm-it 以最大并行度调研这三个缓存方案，分别查证一致性、运维成本与适用场景，汇总依据后给出推荐。
```

你也可以用自然语言点名（例如“用 Swarm It！以最大并行度完成下面这件事”），或让模型按技能描述和你的点名加载 `swarm-it`。需要说明的是：

- **用户侧**可以直接输入 `/swarm-it` 调用技能；`Swarm It！` 只是展示名，不是调用名。
- **模型侧**的加载入口是 DSH 的 `skill` 工具，技能名为 `swarm-it`；是否在合适的任务上主动加载，取决于当前会话可见的技能目录与模型路由。
- 无论从哪一侧进入，你都不需要自己写并发计划或分配 worker；加载后由主 agent 负责拆分、派工、汇总、验证与交付。

### 四项原则

技能会按以下四项原则执行：

1. **立即开干，真实容量内一次发满**：加载后不问确认，先拆出尽可能多的独立、最小可验证单元；用 `list_agents({})` 读取实时 `running` / `limit`，把就绪且写域不冲突的单元在同一轮并行派出（`subagent` / `subagent_fork`，以当前会话实际提供的委派工具为准），名额满了就留在就绪队列，收到完成通知后立即补位。派工后 lead 继续做不冲突的有效工作，只剩等待时结束本轮，不靠 sleep 或轮询等结果。
2. **完整任务包，不省必要投入（“无限预算”）**：不省必要上下文、阅读与推理；`subagent` 不继承历史，简报必须自包含，`subagent_fork` 只继承已完成对话，仍需补本轮增量与关键事实。“无限预算”只是不省必要投入的通俗说法，必要上下文仍是有限资源；不绕过系统或用户的权限与指令，也不越过审批、沙箱或模型硬限制。
3. **一文件一写者，独占写边界**：文件或模块级互斥；锁文件、清单、注册表、最终报告等共享资源只由 lead 或唯一集成者独占；越界只报告不改；测试使用独立临时目录、端口等资源。
4. **冻结后并行验证，按簇修复，全量复验**：修改冻结后并行开展审查、测试与对抗性验证，覆盖全部改动分支；缺陷按互不重叠的文件簇分派，同一文件只由一个修复者修改；修复后重跑受影响检查与最终全量集成验证，lead 审阅完整 diff 后交付。

## 关键设计约定

- **并发上限由运行时决定。** 技能要求先通过 `list_agents({})` 观察当前子代理树的真实容量（`running` / `limit`），再在可用槽位内把全部彼此独立且已就绪的工作单元一次派满；容量满了就排队，收到完成通知后立即补位。`running` 是实时观测值而非预留名额，若因并发竞争或配置变化被拒绝，未启动任务留队等待。不同环境可能不同（例如当前环境常见上限为 8），技能不会把数字写死，也不会为了“看起来更并行”而虚增 agent、人为串行或凑数。如果当前没有委派工具、因权限或委派深度不能委派，或可用容量为 0，则由主 agent 自己执行可推进的工作，并尽可能并行调用自身工具；不假装已经派出 worker。
- **“无限预算”不是字面承诺。** 技能明确必要上下文是有限资源，不声称拥有无限上下文、token 或并发；它要求的是不因节省成本而省掉必要的背景、简报、阅读、推理与验证投入。它不创造更多并发槽位、窗口或权限，不绕过系统或用户的权限与指令，也不越过沙箱、审批、工具限制或模型硬限制（如上下文、并发与配额）。
- **文件写入按独占写域隔离。** 派工时明确每个 worker 可写与只读的范围；同一文件同一时间只有一个写者，共享文件只归主 agent（lead）或唯一集成者修改。对写域之外的内容，worker 只报告、不直接改；需要改时通过主 agent 转交，或等当前写者释放后再改。这是任务分工与写权交接的约定，**不是运行时自动加锁或自动 worktree 隔离**，集成者仍须审查最终 diff。需要运行的测试、临时代码和产物使用独立的临时目录或端口等资源。
- **验证与修复遵循单写者。** 修改冻结后，可以并行启动多个独立验证者做只读检查，或在隔离的临时目录与端口运行测试，覆盖全部改动、分支和边界。发现先由主 agent 去重，再按互不重叠的文件或根因分簇，每簇交给一个独占修复者；修复后独立复验，再由独立验证者（优先不是原修复者）在最终候选上重跑全量集成验证，lead 审阅完整 diff 并核对证据。未拿到通过证据的必需项必须如实报告为未验证、阻塞或残余风险，不能宣称完成。
- **实际能力取决于运行环境。** 技能本身是给 agent 的指令，不改变 DSH 的并发容量、权限或工具组合；能创建多少 worker、能调用哪些工具取决于当前会话已配置的能力。子任务可能失败、取消或达到模型与轮次上限，仍要按证据验收；技能不代替审批，也不承诺固定的提速倍数或必然全部通过。

## 验证是否可用

1. **加载测试**：在 DSH 会话中触发或让 agent 加载 `swarm-it`（用户侧可输入 `/swarm-it 任务…`；模型侧加载工具使用技能名 `swarm-it`）。预期技能目录中能看到 `swarm-it`，加载后返回 `SKILL.md` 的正文并开始执行，而不是未知或不可用的 skill。技能正文来自 `SKILL.md`（上面的四项原则归纳自其中的执行要求）；`README.md` 不会被当作技能正文加载。
2. **文件完整性**：确认五个技能文件齐全（仓库根还包含 `LICENSE` 与 `.gitignore`）：
   - [ ] `SKILL.md`
   - [ ] `README.md`
   - [ ] `references/worker-brief.md`
   - [ ] `references/coordination.md`
   - [ ] `references/verification.md`
3. **路径与元数据**：确认入口位于所配置技能根目录顶层的 `swarm-it/SKILL.md`，且 `SKILL.md` 的 frontmatter 中 `name` 为 `swarm-it`、`description` 非空且在 500 字符以内。
4. **小任务试跑**：给一个可并行的小任务（例如并行只读审查两个独立模块），观察主 agent 是否先查看 `list_agents` 的容量、按可写边界派工并汇总带证据的结果。容量已满或任务较小时串行推进属于正常。

## 适用任务与边界

**适合**

- **编码**：可拆成独立模块或文件集的实现、重构、补测试、多缺陷排查与修复。
- **审查**：按模块、文件集或风险维度（安全、并发、正确性、性能等）并行只读检查，再统一分级与复核。
- **调研**：按子问题、方案或来源分头查证，最后去重、核对依据并综合。

**不太适合**

- 单点小改、一句话问答，或步骤完全线性依赖的任务：拆分成本可能高于收益，直接做更快。
- 写入高度集中在同一文件、无法划出独占写域的任务：强行并行只会制造冲突。
- 当前会话没有可用的子代理工具或所需权限：技能会降级为单个 agent 自行执行，不能凭空创建 agent 或绕过授权；若需要真正的并行，应先补齐能力。

## 许可证

本项目采用 [MIT License](LICENSE) 开源。

Swarm It！ 追求的是在给定约束下把有效的并行度用足，而不是“agent 越多越好”或保证某个速度提升。
