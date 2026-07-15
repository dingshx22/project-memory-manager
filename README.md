# Project Memory Manager

`project-memory-manager` 是一个轻量的 Codex Skill，用于在软件或科研仓库中初始化一套可持续的文件式项目记忆系统。

它的主要职责是：

- 检查并适配仓库现有的文档与结果目录；
- 建立项目状态、阶段、工作记录和决策文件；
- 为正式实验提供独立、灵活的结果目录；
- 在根目录 `AGENTS.md` 中安装后续 Agent 可以直接遵循的记忆规则。

初始化完成后，日常维护由仓库中的 `AGENTS.md` 驱动，不需要在每次任务中重新调用这个 Skill。它不是守护进程、后台服务、定时任务或异步系统。

## 设计原则

### 轻量初始化

Skill 主要承担初始化、刷新或非破坏修复工作。完整的日常行为直接写入目标仓库的 `AGENTS.md`，避免后续 Agent 反复加载复杂协议。

### 分清项目目标和阶段

项目最终目标记录在 `CURRENT_STATUS.md`。每个 milestone 只表示一个边界清晰、可以验收的项目阶段，例如：

- M01：算法优化；
- M02：完整实验验证；
- M03：论文整理与交付。

不应把算法设计、全面评估和论文撰写全部塞进第一个 milestone。

### 详细记录有意义的工作

`workstreams/<milestone-id>/` 用于保存有项目价值的详细工作记录。一次计划、实现、调查、实验或分析形成独立成果时，可以新增一个文档。

对话结束是常见的记录时机，但不是记录理由。以下内容通常值得记录：

- 项目计划或技术方案；
- 重要实现和验证；
- 实验设计、执行和分析；
- 系统调查及其结论；
- 失败结果、未验证假设和研究方向变化。

普通概念解释、指标定义、通用算法问答、简单文件查看以及没有项目影响的讨论通常不需要记录。

### 实验目录保持灵活

每个正式实验使用唯一目录，例如：

```text
experiment_results/E005_topology_aware_local_fm/
```

Skill 不规定实验目录必须包含固定 README、字段或子目录。Agent 根据实验实际情况决定是否保存说明、配置、脚本、数据、日志、表格、图片、失败信息或复现材料。

相关 workstream 负责概括实验目标、方法、主要结果和项目影响，并链接到实验目录中的具体材料。

## 默认项目结构

当目标仓库不存在兼容结构时，Skill 使用以下轻量布局：

```text
目标项目/
├── AGENTS.md
├── docs/
│   └── project-memory/
│       ├── CURRENT_STATUS.md
│       ├── DECISIONS.md
│       ├── milestones/
│       │   ├── M01_<stage-name>.md
│       │   └── M02_<stage-name>.md
│       └── workstreams/
│           ├── M01/
│           │   ├── T001_<work-name>.md
│           │   └── T002_<work-name>.md
│           └── M02/
└── experiment_results/
    ├── E001_<experiment-name>/
    └── E002_<experiment-name>/
```

默认不创建：

- `NEXT_SESSION.md`；
- `archive/`；
- 空的未来 workstream；
- 固定的实验子目录结构。

工作恢复路径为：

```text
AGENTS.md
  → CURRENT_STATUS.md
  → 当前 milestone
  → 相关 workstream
  → 相关 experiment_results
```

活跃 workstream 应明确当前状态、剩余工作和下一步，因此不需要单独维护会话交接文件。

## 各文件和目录的职责

- `AGENTS.md`：后续 Agent 的启动读取、记忆写入和收尾检查规则。
- `CURRENT_STATUS.md`：简洁的项目级状态、当前阶段、活跃工作和导航入口。
- `DECISIONS.md`：经过确认、会约束后续工作的关键决定。
- `milestones/`：各个项目阶段的主要任务、范围、状态和完成条件。
- `workstreams/<milestone-id>/`：对应阶段下的详细计划、实现、实验、分析、结果和后续工作。
- `experiment_results/`：由实验需要决定具体内容的实验材料目录。

## 安装

Skill 应安装到 Codex 的全局 skills 目录：

```text
$CODEX_HOME/skills/project-memory-manager
```

如果没有设置 `CODEX_HOME`，通常使用：

- Windows：`%USERPROFILE%\.codex\skills\project-memory-manager`
- macOS / Linux：`~/.codex/skills/project-memory-manager`

### 使用 Git 安装

Windows PowerShell：

```powershell
git clone https://github.com/dingshx22/project-memory-manager.git "$HOME\.codex\skills\project-memory-manager"
```

macOS / Linux：

```bash
git clone https://github.com/dingshx22/project-memory-manager.git ~/.codex/skills/project-memory-manager
```

如果目标目录中已经存在旧版本，请先确认其中没有未保存的个人修改，再进行更新或重新安装。

### 手动安装

1. 在 GitHub 仓库页面选择 **Code → Download ZIP**。
2. 解压下载内容。
3. 将完整目录复制到 Codex 全局 `skills` 目录。
4. 确认最终路径为 `.../skills/project-memory-manager/SKILL.md`，不要留下双层同名目录。

仓库内的 Skill 文件结构为：

```text
project-memory-manager/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── templates.md
```

## 使用方法

在需要启用项目记忆的目标仓库中调用：

```text
使用 $project-memory-manager 初始化这个仓库的轻量项目记忆系统，并将后续维护规则安装到 AGENTS.md。
```

Skill 会读取现有仓库结构和项目材料，优先适配已有文档，避免创建第二套状态或实验系统。无法确认的事实不会被猜测成已完成状态。

重复初始化会刷新同一个 `AGENTS.md` 托管区块，而不会创建重复区块或第二套记忆目录。

## 从旧版本迁移

新版不再默认创建 `NEXT_SESSION.md`，也不再要求固定实验 README 或子目录。

对已经启用旧版记忆系统的项目：

- 现有 milestone、workstream 和实验材料应当保留；
- 现有 `NEXT_SESSION.md` 不会被自动删除；
- 其中仍有价值的信息可以在确认后合并到当前 workstream；
- 现有兼容目录优先继续使用，不会为了匹配默认结构而自动移动或重命名。

## 更新

如果通过 Git 安装，可以拉取最新版：

Windows PowerShell：

```powershell
git -C "$HOME\.codex\skills\project-memory-manager" pull
```

macOS / Linux：

```bash
git -C ~/.codex/skills/project-memory-manager pull
```

## 卸载

删除全局 skills 目录中的 `project-memory-manager` 文件夹即可。

卸载 Skill 不会自动删除它已经安装到其他项目中的 `AGENTS.md` 托管区块或 `docs/project-memory/`。这些项目记忆应根据实际需要单独保留或清理。

完整初始化流程和模板见 [SKILL.md](SKILL.md) 与 [references/templates.md](references/templates.md)。
