# Project Memory Document Templates

Use these as adaptable schemas. Preserve compatible repository conventions, omit irrelevant sections, and never overwrite an important existing document merely to match a filename.

## Contents

- [Default layout](#default-layout)
- [AGENTS.md managed bootstrap](#agentsmd-managed-bootstrap)
- [Current status snapshot](#current-status-snapshot)
- [Simple active workstream](#simple-active-workstream)
- [Complex workstream](#complex-workstream)
- [Workstream progress document](#workstream-progress-document)
- [Next-session breakpoint](#next-session-breakpoint)
- [Decision register](#decision-register)
- [Milestone record](#milestone-record)
- [Archive record](#archive-record)
- [Cross-document experiment references](#cross-document-experiment-references)
- [Initialization checklist](#initialization-checklist)

## Default layout

```text
docs/project-memory/
├── CURRENT_STATUS.md
├── NEXT_SESSION.md
├── DECISIONS.md
├── milestones/
├── workstreams/
└── archive/

experiment_results/
└── E<unique-number>_<short-name>/
    └── README.md
```

Map these logical roles to compatible existing structures when present. The project-memory root and experiment-results root need not be adjacent.

Use stable identifiers such as `M02`, `T03`, `D008`, `E012`, and `P003`. Never encode conversation numbers into identifiers or filenames. Never reuse an experiment ID.

## AGENTS.md managed bootstrap

Install this short block in the repository-root `AGENTS.md`. Keep the markers exact so repeated initialization can update the block in place.

```markdown
<!-- project-memory-manager:start -->
## Project memory bootstrap

Codex follows this block during repository work; it is a session bootstrap, not a background service.

### Before substantial work

- Read `docs/project-memory/CURRENT_STATUS.md`.
- Read the active workstream referenced there.
- Read `docs/project-memory/NEXT_SESSION.md` when resuming unfinished work.
- Read only experiment READMEs relevant to the active task.
- Do not load all history, experiments, or archive files by default.

### During work

- Base claims on code, Git diff, tests, and saved experiment evidence.
- Store complete experiment facts under `experiment_results/<experiment-id>/`.
- Distinguish verified findings, preliminary inferences, and hypotheses.

### Before finishing substantial work

- Apply the `$project-memory-manager` protocol when memory may need maintenance.
- Update the active workstream for substantive local verified progress.
- Rewrite `NEXT_SESSION.md` only when the recovery breakpoint changed.
- Update `CURRENT_STATUS.md` only when project-level facts changed.
- Update the owning milestone only for material stage-level changes.
- Update `DECISIONS.md` only after confirming an important decision.
- If there is no meaningful verified state change, do not change memory files.
- Never create session, conversation, or chat logs.
- Report which memory files changed and why, or that none changed.
<!-- project-memory-manager:end -->
```

Installation rules:

1. If root `AGENTS.md` does not exist, create a minimal file containing a short repository-instructions heading and this block.
2. If it exists without either marker, preserve all content and insert one block at an appropriate top-level location.
3. If exactly one well-formed pair exists, replace only the content between the markers.
4. Never append a second block.
5. Preserve everything outside the block. Do not copy Skill instructions, templates, project status, history, or experiment results into it.
6. Keep the managed region at 40 lines or fewer unless repository-specific requirements make a longer pointer necessary.
7. Treat unmatched, nested, reversed, or conflicting duplicate markers as a repair conflict; do not guess or silently discard user content.
8. Validate that exactly one start marker occurs before exactly one end marker after every update.

Idempotency means repeating initialization produces the same logical repository structure and updates this one managed region instead of adding parallel files or instructions.

## Current status snapshot

`CURRENT_STATUS.md` is the project-level navigation snapshot. Rewrite it only when project-level current facts change.

```markdown
# Current Project Status

Last verified: <ISO date or timestamp>
Verified against: <branch/commit or “Git unavailable”>; <tests/checks/artifacts inspected>

## Main objective

<Current project-level outcome in one or two sentences.>

## Active milestone

- ID: <M-nn>
- Outcome: <milestone outcome>
- State: <planned | active | blocked | validating>
- Record: <relative path>

## Active workstream

- ID: <T-nn or repository convention>
- Outcome: <bounded work-package outcome>
- State: <planned | active | blocked | validating>
- Entry point: <single workstream file or OVERVIEW.md>

## Overall project state

- Runnable: <verified state or unknown>
- Testable: <verified state or unknown>
- Deliverable: <verified state or unknown>

## Major blockers

- <Only current project-level blockers and resolution conditions.>

## Next project-level action

<The next action that advances or selects project-level work.>

## Recent major completions

- <A small number of recent milestone/workstream completions that still orient current work.>

## Navigation

- Active milestone: <path>
- Active workstream: <path>
- Recovery breakpoint: <path to NEXT_SESSION.md>
- Relevant decisions: <IDs or anchors>
- Relevant experiments: <experiment directory paths only when project-level navigation needs them>
```

Update when the active milestone/workstream, main objective, major blocker, next project-level action, important completion, or overall runnable/testable/deliverable state changes. Do not update merely for conversation end, one helper function, one experiment run, or local progress without project-level effect.

Do not store conversation summaries, large diffs, full experiment results, old blockers, old next actions, append-only dates, or every historical state.

## Simple active workstream

Default to one Markdown file such as `workstreams/M02/T03_GAIN_UPDATE.md`.

```markdown
# T03: Gain update

- Parent milestone: <M02 and path>
- State: <planned | active | blocked | validating | completed | archived>
- Created: <ISO date>
- Last verified: <ISO date>

## Outcome

<One independently verifiable result.>

## Scope

### In scope

- <included behavior or artifact>

### Out of scope

- <explicit boundary>

## Completion criteria

- <specific behavior, test, benchmark, artifact, or review evidence>

## Completed work

- [x] <Only verified completed work, with evidence or link when useful.>

## Remaining work

- [ ] <Necessary local task or follow-up hypothesis, clearly labeled.>

## Local technical issues

- <Current bug, question, failure, or constraint and its evidence.>

## Relevant code and tests

- Files/symbols: <paths, classes, functions>
- Validation commands: `<exact commands>`
- Latest results: <pass/fail/not run, timestamp, and scope>
- Uncommitted changes: <verified summary or none>

## Experimental evidence

### E<nnn>: <experiment title>

- Status: <Planned | Running | Partial | Completed | Failed | Superseded>
- Artifacts: `experiment_results/E<nnn>_<short-name>/`

#### Verified findings

- <Facts directly supported by saved experimental evidence.>

#### Preliminary inferences

- <Plausible interpretation suggested but not established by the current evidence.>

#### Follow-up hypotheses

- <Ideas requiring a future experiment; never state as findings.>

#### Impact on this workstream

- <Implementation, risk, scope, remaining-task, or validation consequence.>

#### Next validation

- <What evidence is still needed.>

## Related decisions

- <D-nnn links and why they constrain this work>

## Next local action

<One bounded implementation, validation, or experiment step.>

## Completion summary

<Fill only after all completion criteria are supported by evidence.>
```

Update the workstream when a subtask completes, a local feature changes, a test is added or fixed, a bug is found, remaining work changes, an implementation approach is confirmed, relevant paths/commands change, or experiment evidence changes the task's understanding.

Do not create a new workstream file for every experiment. Add or update `Experimental evidence` in the existing simple workstream.

## Complex workstream

Upgrade a workstream only when the single file has become too large, contains multiple independently useful sub-results, or needs progressive loading.

```text
workstreams/M02/T03_GAIN_UPDATE/
├── OVERVIEW.md
├── progress/
│   ├── P001_insertion_update.md
│   ├── P002_deletion_correctness.md
│   └── P003_runtime_experiment.md
└── evaluation/
```

Do not create empty directories mechanically. Use `OVERVIEW.md` as the stable entry point. Keep current overall state and important experiment meaning there; move only independently useful detail to outcome-based progress files.

Suggested `OVERVIEW.md`:

```markdown
# T03: Gain update

- Parent milestone: <M02 and path>
- State: <state>
- Last verified: <ISO date>

## Outcome and scope

<Stable workstream definition and boundaries.>

## Current state

- Verified complete: <summary with progress links>
- In progress: <unfinished current state>
- Remaining: <ordered tasks>
- Blockers: <current local blockers>

## Completion criteria

- <evidence required>

## Experimental evidence

### E<nnn>: <title>

- Artifacts: `<experiment directory>`
- Verified findings: <concise summary>
- Preliminary inference: <clearly qualified interpretation>
- Impact: <what changes for this workstream>
- Next validation: <remaining evidence>
- Detailed progress: <Pxxx path when applicable>

## Progress records

- <Pxxx path — outcome summary>

## Relevant code and validation

- <paths, commands, latest results>

## Next local action

<one action>
```

## Workstream progress document

Create `progress/Pxxx_<short-name>.md` only for a meaningful, independently retrievable, verified body of progress. It records work outcomes, not conversation text.

```markdown
# P003: Runtime experiment

Date: <ISO date>
Related workstream: <OVERVIEW.md path>

## Work completed

- <Verified code, test, analysis, or experiment progress.>

## Evidence

- Code/diff: <paths or commit>
- Tests/checks: <commands and results>

## Experiment artifacts

- `experiment_results/E012_gain_update_runtime/`

## Verified findings

- <Directly supported facts.>

## Preliminary inferences

- <Qualified interpretations not yet fully established.>

## Follow-up hypotheses

- <Ideas requiring further validation.>

## Impact on the workstream

- <Changes to implementation, remaining work, or validation plan.>

## Next action

<one bounded action>
```

Name progress documents by outcome, not by chat or date. Do not create `session_001.md`, `chat_2026_07_14.md`, or `conversation_log.md`. If a work period produced no meaningful verified code, test, or experimental result, do not create a progress document.

## Next-session breakpoint

`NEXT_SESSION.md` contains the single latest exact recovery point. Rewrite it only when the actual breakpoint changes.

```markdown
# Next Session Breakpoint

Prepared: <ISO date or timestamp>
Context verified against: <branch/commit/diff>; <tests/checks/artifacts>

## Current task

<The specific workstream task being executed now.>

## Last verified step

<The last step supported by code, test, or experiment evidence.>

## Exact next step

1. <One executable operation naming the file, symbol, test, command, or run.>

Expected observation: <what should be true before proceeding>

## Working state

- Active milestone/workstream: <IDs and entry path>
- Branch/worktree: <name/path or unavailable>
- Relevant files/symbols: <small ordered list>
- Relevant tests: <commands and latest results>
- Local blocker or failing test: <exact failure or none>
- Uncommitted changes: <verified summary or none>

## Current experiment

- Experiment: <E-nnn or none>
- Artifacts: `<experiment directory or none>`
- Last confirmed runs: <concise list>
- Pending/failed runs: <concise list>
- Resume command source: <experiment README path>

## Commands to resume

```text
<exact command or ordered commands>
```

## Avoid

- <Known incorrect path, stale assumption, destructive action, or invalid run configuration.>

## Required reading

1. <workstream file or OVERVIEW.md>
2. <current experiment README when applicable>
```

Do not keep multiple breakpoints, append session records, copy the whole workstream, or convert planned/unverified work into “last verified.” Conversation end alone is not a rewrite condition.

## Decision register

Use `DECISIONS.md` only for confirmed important choices that constrain future work.

```markdown
# Decision Register

## D-<nnn>: <decision title>

- Status: accepted
- Date confirmed: <ISO date>
- Scope: <architecture/algorithm/data structure/project scope/research direction>
- Authority: <user/team/specification/accepted process>
- Context: <problem and constraints>
- Decision: <specific confirmed choice>
- Rationale: <why it was selected>
- Alternatives considered:
  - <alternative and important reason not selected>
- Consequences: <trade-offs and required follow-up>
- Evidence: <code, test, experiment directory, issue, benchmark, or explicit confirmation>
- Supersedes: <D-nnn or none>
- Superseded by: <D-nnn or none>
```

Do not record temporary ideas, preliminary inferences, candidate approaches, ordinary code details, hypotheses, or unresolved discussion as accepted decisions.

## Milestone record

```markdown
# M-<nn>: <milestone title>

- State: <planned | active | blocked | validating | completed | archived>
- Created: <ISO date>
- Last verified: <ISO date>

## Outcome

<Phase-level user-visible, scientific, or engineering result.>

## Scope and composition

- Included: <results>
- Excluded: <boundaries>
- Workstreams: <IDs and entry paths>

## Risks and dependencies

- <phase-level risk or dependency>

## Completion evidence

- <test, benchmark, artifact, review, deployment, or acceptance>

## Final result

<Fill only after milestone-level evidence exists. Link workstreams and experiment directories.>
```

Update only for phase-level composition, risk, state, acceptance, or final-result changes.

## Archive record

```markdown
# Archive: <topic or period>

- Archived: <ISO date>
- Source documents: <paths>
- Reason: <completed | superseded | consolidated | obsolete>
- Still-valid constraints: <decision IDs or concise facts>
- Replacement/current source: <path or none>

## Preserved history

<Concise detail needed for audit, provenance, or avoiding repeated work.>
```

Do not archive active blockers, current decisions, experiment provenance, or facts still needed for execution.

## Cross-document experiment references

Workstream:

```markdown
## Experimental evidence

### E012: Affected-region depth ablation

- Status: Completed
- Artifacts: `experiment_results/E012_affected_region_depth/`

#### Verified findings

- Depth 1 has the lowest runtime but worse solution quality.
- Depth 2 gives the best tested runtime-quality trade-off.
- Depth 3 provides no consistent quality improvement.

#### Preliminary inferences

- Larger affected regions may explain the runtime increase.
- Benchmark-size effects have not yet been isolated.

#### Follow-up hypotheses

- An adaptive depth threshold may improve larger benchmarks.

#### Impact on this workstream

- Keep depth 2 as the current default.
- Add larger-benchmark validation.
- Do not treat the current threshold as final.
```

Experiment README back-links:

```markdown
## Related workstreams

- `docs/project-memory/workstreams/M02/T03_GAIN_UPDATE.md`
- `docs/project-memory/workstreams/M02/T05_INTEGRATION.md`
```

Recovery breakpoint:

```markdown
- Experiment: E012
- Artifacts: `experiment_results/E012_affected_region_depth/`
- Last confirmed runs: depth 1 and depth 2 complete; depth 3 complete on ibm01 and ibm02.
- Pending/failed runs: depth 3 on ibm03 is pending.
- Exact next step: run the documented depth-3 command on ibm03.
```

Decision evidence:

```markdown
- Evidence: E012 and `experiment_results/E012_affected_region_depth/tables/summary.csv`
```

Add a decision only after the important choice is confirmed.

## Initialization checklist

1. Read the entire root `AGENTS.md` when present and inventory `README.md`, `docs/`, `STATUS.md`, `ROADMAP.md`, `experiments/`, `results/`, `experiment_results/`, and overlapping sources.
2. Identify authoritative document/result roots, naming, IDs, and link conventions.
3. Map compatible existing structures to the logical roles in this protocol.
4. Select defaults only for missing roles; avoid duplicate status or experiment systems.
5. Default each workstream to one file and upgrade only when complexity justifies it.
6. Create only missing active documents and only experiment directories for formal experiments needing durable evidence.
7. Populate claims from code, Git, tests, experiment READMEs, and artifacts rather than assumptions.
8. State unavailable evidence such as missing Git, unknown commit, or tests that cannot run.
9. Confirm status, milestone, active workstream, handoff, decisions, and experiment links agree without duplicating full results.
10. Install or refresh exactly one managed `AGENTS.md` bootstrap without modifying user content outside its markers.
11. Confirm repeated initialization would not create duplicate documents, result roots, mappings, or bootstrap blocks.
12. Confirm every formal experiment has a unique ID, directory, README, and valid relationship or explicit retained purpose.
