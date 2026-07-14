---
name: project-memory-manager
description: Initialize and manage durable, repository-local memory and experiment evidence for long-running software and research projects. Use for one-time project-memory initialization, installing or refreshing a persistent repository-root AGENTS.md bootstrap, enabling automatic context recovery and in-session memory maintenance after meaningful verified work, recovering active milestones/workstreams after compaction or a new session, generating an exact handoff breakpoint, recording confirmed decisions, managing reproducible experiment-result directories, auditing documentation against code/Git/tests/artifacts, and compacting stale memory. Trigger for requests such as “初始化项目记忆”, “启用自动项目记忆”, “为仓库安装项目记忆协议”, “setup automatic project memory”, “initialize and enable project memory”, “更新本次任务的项目记忆”, “生成交接断点”, “拆分长期 milestone”, and “检查项目文档是否过时”. This protocol runs through Codex reading AGENTS.md during repository work; it is not a background or asynchronous process.
---

# Project Memory Manager

Maintain small, evidence-backed operational memory inside a repository. Store only reusable protocol in this Skill; never store a specific project's state here.

## Use four distinct layers

```text
Skill                         = complete reusable protocol and templates
root AGENTS.md managed block  = short startup and automatic maintenance pointer
docs/project-memory/          = concrete current project state
experiment_results/<id>/      = experiment facts, evidence, and artifacts
```

Codex applies the managed `AGENTS.md` instructions while working in the repository. This provides automatic context recovery and maintenance checks in later sessions without requiring the user to invoke the Skill every time. Do not describe this as a daemon, background process, scheduled job, or asynchronous service.

## Enter initialization mode

Use initialization mode when the user asks to initialize project memory, enable automatic project memory, install the repository memory protocol, set up automatic project memory, or initialize and enable project memory.

1. Read and protect the existing root `AGENTS.md`, `README.md`, `docs/`, project rules, roadmap/status documents, experiment/result directories, code, Git history/state, and test evidence.
2. Discover compatible existing project-memory documents and mappings before creating anything.
3. Non-destructively create or adapt only missing logical roles:

```text
docs/project-memory/CURRENT_STATUS.md
docs/project-memory/NEXT_SESSION.md
docs/project-memory/DECISIONS.md
docs/project-memory/milestones/
docs/project-memory/workstreams/
docs/project-memory/archive/
experiment_results/
```

4. Initialize current status, active milestone/workstream, handoff, decisions, and experiment relationships only from verified code, Git history/diff, tests, artifacts, and authoritative existing documents.
5. Mark unavailable facts `unknown`, `not recorded`, or `pending`; never guess.
6. Create or update exactly one managed bootstrap block in the repository-root `AGENTS.md` using [document-templates.md](references/document-templates.md).
7. Validate paths, cross-document references, block markers, and the absence of duplicate memory systems.
8. Report created, adapted, preserved, and unresolved items.

Make initialization idempotent. Repeating it must not create duplicate files, a second memory tree, a second result root, or another managed block.

## Manage the root AGENTS.md block

Use these exact markers:

```markdown
<!-- project-memory-manager:start -->
<!-- project-memory-manager:end -->
```

Apply this algorithm:

1. Inspect the entire root `AGENTS.md` before editing.
2. If the file does not exist, create it with only a minimal repository-instructions heading and the managed block.
3. If neither marker exists, preserve all existing content and insert one block at an appropriate top-level location, normally after introductory repository instructions or at the end.
4. If one well-formed marker pair exists, replace only the text between the markers. Preserve markers and every byte of user-authored content outside them as far as the editing mechanism allows.
5. Never append a second block when one exists.
6. If markers are unmatched, nested, or multiple conflicting blocks exist, do not guess. Preserve the file, report the conflict, and perform only a clearly safe repair within user authorization.
7. After editing, confirm exactly one start marker, one end marker, correct ordering, and a block of no more than 40 lines unless repository-specific needs justify more.

Keep the block pointer-like. Do not copy this Skill, reference documents, templates, project status, history, experiment results, or long explanations into `AGENTS.md`.

## Protect existing project structure

1. Read repository instructions before changing files.
2. Inspect `README.md`, `docs/`, `STATUS.md`, `ROADMAP.md`, `experiments/`, `results/`, `experiment_results/`, and overlapping structures.
3. Adapt compatible existing documents and result directories instead of creating a second source of truth.
4. Preserve important files when names or responsibilities conflict. Perform only a non-destructive mapping or authorized migration.
5. Use `docs/project-memory/` and `experiment_results/` only as defaults when the repository has no established convention.

Default logical layout:

```text
docs/project-memory/
├── CURRENT_STATUS.md
├── NEXT_SESSION.md
├── DECISIONS.md
├── milestones/
├── workstreams/
└── archive/

experiment_results/
└── E<unique-id>_<short-name>/
    └── README.md
```

Never create one document per conversation or session.

## Start later repository work automatically

When the managed block is present, follow it for substantial work even when the user does not explicitly mention this Skill:

1. Read `CURRENT_STATUS.md`.
2. Read the active workstream file or its `OVERVIEW.md`.
3. Read `NEXT_SESSION.md` when resuming unfinished work.
4. Read only experiment READMEs relevant to the active task.
5. Execute the requested task using code, Git diff, tests, and saved artifacts as evidence.
6. Before the final response, run the memory-maintenance check below.
7. Report what memory changed and why, or state that no memory update was warranted.

Do not load every milestone, workstream, decision, experiment, raw log, or archive by default. Scan the whole experiment-results root only for new-ID allocation, unknown-experiment discovery, orphan/duplicate audit, project-wide inventory, or an explicit full-experiment request.

Read [document-templates.md](references/document-templates.md) when initializing, installing the block, or restructuring documents. Read [maintenance-rules.md](references/maintenance-rules.md) before updating, auditing, compacting, or performing final maintenance. Read [experiment-protocol.md](references/experiment-protocol.md) when creating, running, resuming, linking, auditing, or storing an experiment.

## Separate responsibilities

- **`CURRENT_STATUS.md`**: project-level current snapshot and navigation.
- **Milestone**: phase outcome, composition, risks, acceptance evidence, and final result.
- **Active workstream**: current work package's detailed state, experimental meaning, verified progress, unresolved issues, and remaining work.
- **Workstream progress document**: optional independently useful verified progress summary inside a complex workstream; name by outcome, not conversation.
- **`NEXT_SESSION.md`**: single latest exact recovery breakpoint.
- **`DECISIONS.md`**: confirmed important design or research decisions.
- **`experiment_results/<id>/`**: sole source for experiment configuration, runs, data, logs, figures, findings, limitations, and reproducibility; its README is the authoritative entry point.

## Decide whether to update

**A conversation boundary is not a project-state boundary.** A conversation ending does not require any memory document to change.

1. Inspect code, `git status`, relevant diff, tests, and experiment artifacts.
2. Identify meaningful verified fact changes.
3. Update the active workstream for substantive local progress or changed experimental meaning.
4. Create a progress document only for independently useful verified progress in a complex workstream.
5. Rewrite `NEXT_SESSION.md` only when the actual recovery breakpoint changed.
6. Update `CURRENT_STATUS.md` only for project-level changes: main objective, active milestone/workstream, major blocker, next project action, major completion, or overall runnable/testable/deliverable state.
7. Update the owning milestone only for material stage-level composition, risk, state, or acceptance changes.
8. Update `DECISIONS.md` only after an important decision is confirmed.
9. Update an experiment directory and README when actual experiment facts, artifacts, status, findings, inferences, limitations, or run state changed.
10. Change no memory file when there is no meaningful verified state change.

Never record plans, discussion, guesses, unsaved terminal observations, preliminary inferences, or unverified implementation as completed facts.

## Perform the final maintenance check

For tasks that changed code, tests, experiments, or project state, complete this before the final response:

1. Inspect `git status` and the relevant staged/unstaged diff when Git is available.
2. Inspect the exact tests, builds, checks, and experiment evidence relevant to the claims.
3. Determine which meaningful verified facts changed.
4. Update only the responsible project-memory records.
5. Check referenced paths, experiment back-links, active state, and cross-document consistency.
6. If no update is needed, leave memory files unchanged and report that decision.
7. Then provide the user-facing final result, including memory files changed and why.

For read-only inspection, explanation, brainstorming, or work with no actual state change, read only necessary context and do not mechanically maintain memory.

## Choose workstream form

Default to one Markdown file such as `workstreams/M02/T03_GAIN_UPDATE.md`. Upgrade only a genuinely complex workstream to `OVERVIEW.md`, outcome-based `progress/`, and optional `evaluation/`. Do not create one progress document per conversation or one workstream document per experiment.

## Record experimental meaning

Treat an Experiment as one research question and a Run as one execution. Keep complete evidence in one experiment directory. In the workstream record only the experiment path, verified findings, qualified preliminary inferences, follow-up hypotheses, impact, and next validation. One experiment may support multiple workstreams without duplication.

## Audit and compact safely

During relevant audits, check experiment READMEs, unique IDs, workstream links/back-links, orphan purpose, stale findings, active document agreement, marker integrity, and duplicate bootstrap blocks. Do not delete an orphan experiment or overwrite user documents as the default repair.

Keep `CURRENT_STATUS.md` as a rewritten snapshot and `NEXT_SESSION.md` as one rewritten breakpoint. Move completed detail to milestone records, completed workstreams, meaningful progress documents, experiment directories, or `archive/`.

After any memory operation, re-read changed files, confirm evidence and paths, confirm exactly one valid managed block, and report changed and intentionally unchanged records.
