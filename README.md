# Project Memory Manager

`project-memory-manager` 是一个 Codex Skill，用于在长期软件项目或研究项目中维护可持久化、可验证的项目记忆。

它可以帮助 Codex：

- 初始化仓库级项目记忆；
- 在新对话或上下文压缩后恢复当前进度；
- 记录里程碑、工作流和重要决策；
- 生成准确的下一次会话交接断点；
- 管理可复现的实验记录与证据；
- 检查项目文档是否与代码、Git、测试和产物一致。

## 安装位置

Skill 需要安装到 Codex 的全局 skills 目录：

```text
$CODEX_HOME/skills/project-memory-manager
```

如果没有设置 `CODEX_HOME`，默认位置通常是：

- Windows：`%USERPROFILE%\.codex\skills\project-memory-manager`
- macOS / Linux：`~/.codex/skills/project-memory-manager`

安装完成后，应能在该目录中直接看到 `SKILL.md`：

```text
project-memory-manager/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── document-templates.md
    ├── experiment-protocol.md
    └── maintenance-rules.md
```

## 安装方法

### 方法一：使用 Git 克隆

Windows PowerShell：

```powershell
git clone https://github.com/dingshx22/project-memory-manager.git "$HOME\.codex\skills\project-memory-manager"
```

macOS / Linux：

```bash
git clone https://github.com/dingshx22/project-memory-manager.git ~/.codex/skills/project-memory-manager
```

如果设置了自定义 `CODEX_HOME`，请将目标路径改为：

```text
$CODEX_HOME/skills/project-memory-manager
```

### 方法二：手动安装

1. 在 GitHub 仓库页面选择 **Code → Download ZIP**。
2. 解压下载的文件。
3. 将完整的 `project-memory-manager` 文件夹复制到 Codex 全局 `skills` 目录。
4. 确认最终路径是 `.../skills/project-memory-manager/SKILL.md`。

不要留下双层目录，例如：

```text
.../skills/project-memory-manager/project-memory-manager/SKILL.md
```

安装后，该 Skill 通常会从下一轮 Codex 对话开始可用。如果没有出现，可以重新打开 Codex。

## 使用方法

在需要启用项目记忆的目标仓库中打开 Codex，然后显式调用：

```text
使用 $project-memory-manager 初始化并启用这个仓库的项目记忆。
```

首次初始化时，Skill 会检查现有仓库结构、文档、Git 状态、测试和实验结果，并在不破坏已有内容的前提下创建或适配项目记忆文件。

### 常用提示词

初始化项目记忆：

```text
使用 $project-memory-manager 初始化并启用这个仓库的项目记忆。
```

恢复项目上下文：

```text
使用 $project-memory-manager 恢复当前里程碑、活动工作流、已验证进度和下一步任务。
```

生成交接断点：

```text
使用 $project-memory-manager 为当前未完成的工作生成精确的下一次会话交接断点。
```

审计项目文档：

```text
使用 $project-memory-manager 检查项目文档是否与代码、Git、测试结果和产物一致，并报告过时内容。
```

管理实验记录：

```text
使用 $project-memory-manager 为这次实验创建可复现的记录，保存配置、运行证据、结果、限制和结论。
```

## 初始化后会创建什么

在没有兼容现有结构的情况下，默认会使用以下布局：

```text
目标项目/
├── AGENTS.md
├── docs/
│   └── project-memory/
│       ├── CURRENT_STATUS.md
│       ├── NEXT_SESSION.md
│       ├── DECISIONS.md
│       ├── milestones/
│       ├── workstreams/
│       └── archive/
└── experiment_results/
```

各部分的职责：

- `AGENTS.md`：保存简短的启动与维护指令，使 Codex 在以后处理该仓库时知道如何恢复和维护项目记忆。
- `CURRENT_STATUS.md`：项目级当前状态和导航入口。
- `NEXT_SESSION.md`：最新、唯一的精确恢复断点。
- `DECISIONS.md`：已经确认的重要设计或研究决策。
- `milestones/`：阶段目标、风险、验收证据和最终结果。
- `workstreams/`：当前工作包的详细进度、问题和剩余工作。
- `experiment_results/`：实验配置、运行、数据、日志、图表、发现和复现说明。

如果仓库已经存在兼容的状态文档或实验目录，Skill 会优先适配现有结构，避免创建第二套事实来源。重复初始化也不会创建重复的记忆树或 `AGENTS.md` 托管块。

## 工作原理

这个 Skill 不是守护进程、后台服务、定时任务或异步系统。

初始化后，Codex 会在实际处理目标仓库任务时读取 `AGENTS.md` 和相关项目记忆文件，并在代码、测试、实验或项目状态发生有意义且已经验证的变化后执行维护检查。没有可验证的状态变化时，不会为了记录一次对话而机械更新文档。

## 更新

如果通过 Git 安装，可以拉取最新版本。

Windows PowerShell：

```powershell
git -C "$HOME\.codex\skills\project-memory-manager" pull
```

macOS / Linux：

```bash
git -C ~/.codex/skills/project-memory-manager pull
```

## 卸载

删除全局 skills 目录中的 `project-memory-manager` 文件夹即可。卸载全局 Skill 不会自动删除已经写入各个项目仓库的 `AGENTS.md` 托管块或 `docs/project-memory/`，这些项目数据应由你根据需要单独保留或清理。

## 注意事项

- 项目状态只应来自代码、Git、测试、实验产物和权威文档等可验证证据。
- 未知或没有记录的信息会标记为 `unknown`、`not recorded` 或 `pending`，不会被猜测补全。
- Skill 会保护已有项目结构，并优先复用兼容的文档和结果目录。
- 不会为每次对话或每个会话创建一份新文档。

完整协议和维护规则请参阅 [SKILL.md](SKILL.md) 及 [references](references/)。
