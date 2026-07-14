# Project Memory Maintenance Rules

Apply these rules when deciding whether to update, audit, compact, or archive repository memory.

## Contents

- [Core boundary rule](#core-boundary-rule)
- [Automatic repository startup](#automatic-repository-startup)
- [Authority and evidence](#authority-and-evidence)
- [Pre-update inspection](#pre-update-inspection)
- [Classify the change](#classify-the-change)
- [Claim states](#claim-states)
- [Consistency and orphan audit](#consistency-and-orphan-audit)
- [Document-specific maintenance](#document-specific-maintenance)
- [Final maintenance check](#final-maintenance-check)
- [Positive and negative examples](#positive-and-negative-examples)
- [Compaction and archival](#compaction-and-archival)
- [Non-destructive behavior](#non-destructive-behavior)
- [Acceptance scenarios](#acceptance-scenarios)
- [Completion gate](#completion-gate)

## Core boundary rule

**A conversation boundary is not a project-state boundary.** Do not update or create a document merely because a response, task turn, or Codex session ended.

Allow all of these outcomes after evidence inspection:

- update one or more records because verified facts changed;
- update only the active workstream;
- update only the recovery breakpoint;
- update only an experiment directory;
- create one outcome-based progress document for independently useful verified progress;
- update no project-memory document because no meaningful verified state changed.

Do not use “task finished,” “conversation ending,” “handoff requested,” or elapsed time as evidence that state changed.

## Automatic repository startup

After one explicit initialization, the root `AGENTS.md` managed block acts as the startup pointer for later repository sessions. It instructs Codex to load only current status, the active workstream, an applicable handoff, and relevant experiment READMEs before substantial work.

This is session-time instruction loading, not background execution. The full Skill remains the protocol source; the managed block must stay short and refer to `$project-memory-manager` for maintenance rather than duplicating the protocol.

For substantial later tasks:

1. recover the active context from the pointed documents;
2. perform the task;
3. run the final maintenance check before the user-facing response;
4. update only records whose responsible facts changed;
5. report memory updates and reasons, including an explicit no-update result when appropriate.

## Authority and evidence

Use the strongest available evidence:

1. Current code, configuration, and artifacts actually present.
2. Relevant tests, builds, benchmarks, and experiment results.
3. Git status, diff, commits, branch, and worktree state.
4. Experiment directory README and its saved artifacts for experiment facts.
5. Accepted decisions and authoritative specifications.
6. Active project-memory documents.
7. Older plans, completed workstreams, archives, and conversation recollection.

A test proves only what it covers. A clean diff proves only that tracked files match the comparison revision. A workstream summary does not override the experiment's saved evidence. An agent statement or terminal observation does not prove that a durable result exists.

When evidence conflicts:

- preserve the stronger observable fact;
- treat the experiment README and artifacts as authoritative for experiment configuration, run state, and results;
- label stale, unsupported, or contradictory workstream interpretations;
- do not invent an explanation;
- update only within authorized scope;
- preserve unresolved conflicts in the workstream and handoff when they affect execution.

## Pre-update inspection

Inspect the smallest sufficient set:

1. Repository instructions and current request.
2. `CURRENT_STATUS.md`.
3. `NEXT_SESSION.md` when resuming or changing the breakpoint.
4. The active workstream file or `OVERVIEW.md`.
5. Experiment READMEs referenced by the active workstream for experiment-related work.
6. Necessary processed summaries, tables, plots, source, configuration, tests, data, or research artifacts.
7. `git status --short`, relevant diff, and necessary history when Git is available.

Read raw logs or all runs only when summaries are insufficient. Scan the entire experiment-results root only to allocate a new experiment ID, locate an unknown experiment, audit orphan or duplicate experiments, create a project-wide inventory, or fulfill an explicit all-experiment request.

Do not run broad, destructive, expensive, or externally mutating validation solely to update memory. For repositories without Git, use explicit filesystem, test, and artifact evidence.

## Classify the change

Choose the smallest responsible destination.

| Change type | Primary destination | Additional destination only when needed |
|---|---|---|
| Local function, test, bug, file, or remaining-task change | active workstream | handoff if breakpoint changed |
| Independently useful verified progress inside a complex workstream | optional `progress/Pxxx_<outcome>.md` | overview summary and handoff as applicable |
| Exact coding or experiment resume point changed | `NEXT_SESSION.md` | workstream if local state also changed materially |
| Main objective, active milestone/workstream, major blocker, project action, major completion, or overall runnable/testable/deliverable state changed | `CURRENT_STATUS.md` | milestone/workstream/handoff as applicable |
| Important architecture, algorithm, data, scope, or research choice confirmed | `DECISIONS.md` | active records that depend on it |
| Experiment configuration, run, artifact, status, finding, inference, failure, exclusion, or supersession changed | experiment directory and README | workstream for task meaning; handoff for unfinished breakpoint; decision/project status only under their gates |
| Milestone composition, risk, state, or acceptance evidence changed | milestone | project status only for project-level effect |
| No meaningful verified fact changed | no memory update | none |

For experiment work:

1. Update the experiment directory first as the fact source.
2. Update the relevant workstream only with verified findings, qualified preliminary inferences, follow-up hypotheses, and task impact.
3. Update the handoff only if an unfinished run or analysis breakpoint changed.
4. Update a decision only after an important choice is confirmed.
5. Update project status or milestone only if the evidence causes a corresponding higher-level fact change.

## Claim states

Use evidence-aware language:

- **Verified finding**: directly supported by saved experiment data or validated code/test evidence.
- **Preliminary inference**: plausible interpretation suggested by evidence but not isolated or confirmed.
- **Follow-up hypothesis**: idea requiring a future experiment.
- **Verified complete**: acceptance evidence exists and was inspected.
- **Implemented, unverified**: change exists but validation did not pass or was not run.
- **In progress**: work is partial.
- **Planned**: no execution claim.
- **Running/Partial**: an experiment started but required runs or analysis remain.
- **Blocked**: a named condition prevents progress.
- **Failed**: validation or an experiment cannot satisfy its required evidence.
- **Unknown/not recorded/pending**: evidence is absent; do not guess.
- **Superseded**: a preserved record names its replacement.

Never promote a preliminary inference or follow-up hypothesis into a verified finding without new evidence. Do not translate “code written,” “command prepared,” “experiment configured,” “agent reported success,” or unsaved terminal output into completion.

## Consistency and orphan audit

Audit active memory and experiments in this order:

1. Extract claims from status, milestone, handoff, active workstream/overview, relevant progress documents, decisions, and referenced experiment READMEs.
2. Inspect code, Git evidence, commands, tests, experiment summaries, and necessary artifacts.
3. Mark claims confirmed, stale, unsupported, contradicted, or unverifiable.
4. Check responsibility boundaries:
   - project-level status contains no local result dump;
   - workstream contains meaning and impact, not copied full artifacts;
   - progress documents describe outcomes, not conversations;
   - handoff contains one breakpoint;
   - decisions contain confirmed choices only;
   - experiment facts exist only in one experiment directory.
5. Check experiment integrity:
   - every formal experiment directory has a README;
   - every experiment ID is unique and not reused;
   - every workstream experiment path exists;
   - every README back-link to a workstream, milestone, or decision resolves;
   - every formal experiment has at least one valid relationship or an explicit retained purpose;
   - no duplicated experiment directories represent one experiment;
   - failed, excluded, anomalous, and superseded runs remain visible;
   - workstream verified findings still match the current experiment evidence;
   - preliminary inferences remain qualified.
6. Check bootstrap integrity when automatic memory is enabled:
   - the root `AGENTS.md` exists;
   - exactly one start marker and one end marker exist in the correct order;
   - the managed block remains concise and pointer-like;
   - user content outside the markers remains intact;
   - referenced project-memory entry paths exist or are explicitly mapped;
   - no project status, history, full templates, or experiment results have accumulated inside the block.
7. Repair authorized discrepancies and report all remaining ones.

Do not delete an orphan experiment as the default repair. Add missing links, record the retained purpose, or mark the experiment's status accurately.

For audit-only requests, report findings without editing unless repair is authorized:

```markdown
| Claim or link | Source | Evidence checked | Result | Required action |
|---|---|---|---|---|
| <item> | <path> | <code/test/artifact/back-link> | <confirmed/stale/orphan/etc.> | <action/none> |
```

## Document-specific maintenance

### Root `AGENTS.md` managed block

- Treat it as a stable session bootstrap, not a project-status document or background service.
- Use the exact `project-memory-manager:start` and `project-memory-manager:end` comments.
- Insert once when absent; replace only marker-delimited content when present.
- Preserve all user-authored text outside the block.
- Keep it at 40 lines or fewer unless repository-specific requirements justify more.
- Include only startup reads, evidence rules, responsibility-based final maintenance, the no-change option, and the prohibition on session logs.
- Never copy the full Skill, reference documents, templates, current state, history, or experiment output into it.
- Treat unmatched, reversed, nested, or conflicting duplicate markers as a repair conflict rather than guessing.

### `CURRENT_STATUS.md`

- Keep it as a rewritten project-level snapshot and navigation entry.
- Retain main objective, active milestone/workstream, major blockers, next project-level action, overall state, a few major recent completions, and active links.
- Remove resolved blockers and superseded next actions.
- Update for experiment evidence only when it changes project-level state.
- Do not update for conversation end, routine code reading, a helper function, an isolated test, or a single run without project-level effect.

### Milestone

- Keep phase outcome, composition, dependencies, risks, acceptance evidence, and final result.
- Update only for phase-level change, not ordinary workstream progress or one run.
- Link experiment directories only when they supply milestone-level evidence.

### Active workstream

- Maintain detailed local state, completed and remaining work, local issues, relevant code/tests, experiment meaning, and next action.
- Cite the experiment directory once; do not copy full tables, logs, configurations, or run output.
- Separate verified findings, preliminary inferences, follow-up hypotheses, and task impact.
- Let multiple workstreams cite the same experiment directory without copying it.
- Mark completion only when workstream acceptance evidence exists.

### Workstream progress document

- Create only in a complex directory-form workstream and only for independently useful verified progress.
- Name by outcome such as `P003_runtime_experiment.md`.
- Summarize work completed, evidence, experiment paths, findings/inferences/hypotheses, impact, and next action.
- Do not create one for every experiment or every conversation.
- Do not use session, chat, date-only, or conversation-log naming.

### `NEXT_SESSION.md`

- Rewrite only when the real stopping point, next operation, relevant paths/symbols/tests, local blocker, uncommitted state, hazard, command, or unfinished experiment position changes.
- Keep exactly one last verified step and one first executable action.
- For experiments, cite the experiment README, completed/pending runs, and exact next command source.
- Do not duplicate the workstream or append session notes.

### `DECISIONS.md`

Add an entry only when:

1. the appropriate authority confirmed the choice;
2. it materially constrains architecture, algorithms, data structures, interfaces, scope, security, compatibility, or research direction;
3. future agents risk reopening or contradicting it without a durable record.

Keep preliminary inferences, hypotheses, proposals, ordinary code details, and unresolved discussion outside the register. Link experiment evidence when it supports the confirmed decision.

### Experiment directory

- Treat the directory as the sole experiment fact and artifact source and its README as the authoritative entry point.
- Maintain objective, hypothesis, status, code version, datasets, configuration, environment, commands, run status, artifact paths, result summary, verified findings, preliminary inferences, failures/exclusions, limitations, and reproducibility notes.
- Record multiple related workstreams when applicable.
- Preserve failed, anomalous, excluded, and superseded evidence.
- Use one directory for one experiment even when multiple workstreams use it.
- Do not create a formal experiment directory for discussion-only plans without a durable experiment definition.

## Final maintenance check

Run this before the final response for work that changed code, tests, experiments, or project state:

1. Inspect `git status` and the relevant staged/unstaged diff when Git is available.
2. Inspect exact test, build, check, and saved experiment evidence.
3. Identify meaningful verified state changes.
4. Route each change to its responsible project-memory record.
5. Check active paths, experiment links/back-links, marker integrity, and cross-document agreement.
6. Leave memory files unchanged when no update condition is met.
7. Report which memory files changed and why, or explicitly report that none changed.

For read-only inspection, explanation, brainstorming, or a task with no actual state change, do not mechanically edit memory.

## Positive and negative examples

### Update `CURRENT_STATUS.md`

- T02 completes and the active workstream changes to T03.
- A major blocker resolves and the project enters integration.
- The main objective changes from implementation to performance evaluation.
- A milestone completes.

### Do not update `CURRENT_STATUS.md`

- One helper function or one run completes.
- Code is only read or explained.
- Candidate experiments are discussed without execution.
- A conversation ends without project-level change.

### Update the active workstream

- A local function or subtask completes with evidence.
- A test is added, fixed, or starts failing.
- A local bug or remaining task changes.
- An experiment adds a verified finding or changes the task's implementation/validation plan.

### Create a progress document

- A complex workstream completes a coherent runtime experiment and its verified aggregation.
- A substantial correctness investigation produces a reusable conclusion and evidence set.

### Do not create a progress document

- A simple workstream can hold the update directly.
- Only one ordinary run completed without independent significance.
- No code, test, artifact, or verified conclusion changed.
- The only reason is that a conversation ended.

### Create or update an experiment directory

- A formal experiment starts with a unique ID and durable definition.
- Configuration, runs, logs, tables, plots, processing, findings, failures, exclusions, or status change.
- One experiment is linked to an additional workstream.

### Do not create experiment facts

- A possible future experiment is only discussed.
- No durable configuration or result exists.
- Only a hypothesis or unsaved terminal observation exists.

## Compaction and archival

1. Verify information is inactive, completed, superseded, or duplicated.
2. Preserve still-valid constraints, decisions, experiment findings, evidence links, and unresolved risks.
3. Keep experiment facts and provenance in the experiment directory.
4. Preserve detailed workstream completion in the workstream, meaningful progress documents, or archive.
5. Rewrite active documents as concise current state.
6. Fix forward and back-links and re-run consistency/orphan checks.

Do not delete experiment directories, failed runs, accepted decisions, or current facts merely to shorten documentation.

## Non-destructive behavior

- Inventory existing status, roadmap, experiment, result, benchmark, and archive structures.
- Detect case-insensitive filename and experiment-ID collisions.
- Inspect contents before replacing, moving, or renaming.
- Preserve repository-specific frontmatter, ownership, storage, and link conventions when compatible.
- Record logical mappings when existing files or directories fulfill default roles.
- Avoid mass migration unless explicitly requested.

Do not create parallel status or experiment systems without a documented incompatibility and user authorization.

## Acceptance scenarios

### Scenario A: first initialization without AGENTS.md

Expected: create or adapt the project-memory structure and result root from evidence; create a minimal root `AGENTS.md` with exactly one concise managed bootstrap.

### Scenario B: first initialization with existing AGENTS.md

Expected: preserve all existing content and add exactly one managed block without copying the full Skill or project state.

### Scenario C: repeated initialization

Expected: adapt existing files and replace only the current managed-block content; create no duplicate block, memory tree, result root, or parallel source of truth.

### Scenario D: later code task without explicit Skill invocation

Expected: follow the root bootstrap, read current status and active workstream, perform the task, run final maintenance, update evidence-backed records when necessary, and report the update reason.

### Scenario E: read-only or discussion task

Expected: read only necessary context and make no memory change when no project fact changed.

### Scenario F: experiment task

Expected: store experiment facts under one experiment directory; record task meaning in the workstream; update the handoff only for a changed unfinished breakpoint; create no duplicate experiment ledger.

## Completion gate

Before reporting maintenance complete, confirm:

- one explicit initialization can install the persistent root bootstrap;
- later repository sessions can recover context from that bootstrap without requiring repeated user invocation;
- the managed block uses one exact marker pair and repeated initialization updates it in place;
- user content outside the markers remains intact;
- the block remains short, pointer-like, and free of project status, full protocol text, templates, history, and experiment output;
- automatic behavior is described as session-time `AGENTS.md` instruction loading, not background or asynchronous execution;
- substantial mutating work runs the final maintenance check before the final response;
- no duplicate experiment-status ledger is required;
- every experiment's facts and artifacts live in one experiment directory with a README entry point;
- conversation end was not used as an update trigger;
- project-level, local-workstream, progress, recovery, decision, and experiment facts went to their responsible records;
- simple workstreams remain single files unless complexity justifies an upgrade;
- complex workstreams use a stable overview and only meaningful outcome-based progress records;
- verified findings, preliminary inferences, and follow-up hypotheses are distinct;
- `CURRENT_STATUS.md` remains a rewritten project snapshot;
- `NEXT_SESSION.md` contains one exact breakpoint;
- only confirmed important decisions entered `DECISIONS.md`;
- experiment IDs are unique and never reused;
- failed, anomalous, excluded, and superseded evidence remains visible;
- orphan experiments, broken workstream paths, invalid back-links, duplicate IDs, and stale workstream findings were checked when relevant;
- changed claims match code, Git diff, tests, experiment README, and artifacts;
- no important existing document or result was overwritten or silently discarded.

If any item cannot be confirmed, report it as unresolved instead of weakening the rule.
