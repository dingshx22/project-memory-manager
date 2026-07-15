# Lightweight Project Memory Templates

Adapt these templates to the repository. Preserve compatible existing conventions and omit sections that do not help the project.

## Contents

- [Default layout](#default-layout)
- [AGENTS.md managed block](#agentsmd-managed-block)
- [Current status](#current-status)
- [Milestone](#milestone)
- [Workstream](#workstream)
- [Decision register](#decision-register)
- [Experiment relationship](#experiment-relationship)
- [Initialization checks](#initialization-checks)

## Default layout

```text
docs/project-memory/
|-- CURRENT_STATUS.md
|-- DECISIONS.md
|-- milestones/
|   `-- M01_<stage-name>.md
`-- workstreams/
    `-- M01/
        `-- T001_<work-name>.md

experiment_results/
`-- E001_<experiment-name>/
```

Treat this as a starting layout. Add files and directories when they have a clear role in the project's actual work.

## AGENTS.md managed block

Use these exact markers. Substitute repository-specific paths only when compatible existing files fulfill the same roles.

```markdown
<!-- project-memory-manager:start -->
## Project memory

This repository uses lightweight, file-based project memory. These instructions run when an agent works in the repository; they are not a background service.

### Memory roles

- `docs/project-memory/CURRENT_STATUS.md` is the concise project-level snapshot and navigation entry.
- `docs/project-memory/milestones/` records bounded project stages, their main tasks, state, and completion conditions.
- `docs/project-memory/workstreams/<milestone-id>/` contains detailed records of meaningful plans, implementations, investigations, experiments, analyses, and outcomes belonging to that milestone.
- `docs/project-memory/DECISIONS.md` contains confirmed decisions that materially constrain later work.
- `experiment_results/` contains experiment-specific materials. Each formal experiment uses a unique directory; its internal contents are chosen according to the experiment.

### Before substantial work

- Read `docs/project-memory/CURRENT_STATUS.md`.
- Read the active milestone and the workstream records relevant to the request.
- Read only the experiment materials needed for the current task.
- Use current code, tests, artifacts, and user direction to resolve conflicts with older memory.

### Recording meaningful work

- Before finishing a substantial task or conversation, check whether it produced reusable project information.
- Before creating a milestone, workstream, decision, or experiment, scan existing records of that type and choose the next unused `M`, `T`, `D`, or `E` identifier. Keep assigned identifiers stable and never reuse them.
- Create or update a workstream when the work produced a meaningful plan, design, implementation, investigation, experiment, analysis, result, failure, hypothesis, or change of direction.
- Conversation end is a common time to record completed work, but conversation end alone is not a reason to create a document.
- Do not record ordinary explanations, metric definitions, generic algorithm questions, simple file inspection, or discussion with no project consequence.
- Keep a continuing topic in its existing workstream when that remains clear. Create a new workstream document for a distinct task, experiment, investigation, design, or outcome; multiple detailed documents are acceptable.
- Record what was done, why and roughly how it was done, results, interpretations, unresolved issues, related paths, and next actions. Clearly distinguish confirmed facts, proposals, and untested hypotheses.

### Experiments

- Give each formal experiment a stable unique directory under `experiment_results/`; never reuse an experiment ID.
- Let the experiment determine which descriptions, configurations, scripts, data, logs, tables, figures, failures, or reproduction notes are useful.
- Summarize the experiment's purpose, method, main result, and project impact in the owning workstream, then link to the experiment directory for detailed material.
- Do not duplicate full experimental evidence in project-memory documents.

### Maintaining navigation

- Update `CURRENT_STATUS.md` only when the project objective, active milestone, active work, major blocker, major result, or next project-level action changes.
- Update a milestone when its phase-level tasks, state, risks, completion conditions, or result changes.
- Update `DECISIONS.md` only for confirmed decisions that future agents should not silently reopen.
- Keep active workstreams explicit about current state, remaining work, and next action.
- If no meaningful project information changed, leave project memory unchanged.
- In the final response, report which memory files changed and why, or state that no memory update was warranted.
<!-- project-memory-manager:end -->
```

Installation rules:

1. Preserve all root `AGENTS.md` content outside the markers.
2. Add the block once when absent.
3. Replace only the marked region when one valid pair exists.
4. Do not guess when markers are malformed or duplicated.
5. Re-read the file and confirm one start marker occurs before one end marker.

## Current status

```markdown
# Current Project Status

Last updated: <date | unknown>

## Project objective

<The final project outcome, distinct from the current milestone.>

## Active milestone

- ID: <M01>
- Outcome: <bounded stage outcome>
- State: <planned | active | blocked | validating | completed>
- Record: `<milestone path>`

## Active work

- Workstream: `<most relevant active workstream path | none yet>`
- Current state: <concise state>
- Next project action: <one useful next action>

## Major blockers

- <current blocker and resolution condition | none known>

## Recent important progress

- <small number of project-level developments with links>

## Navigation

- Milestones: `docs/project-memory/milestones/`
- Workstreams: `docs/project-memory/workstreams/`
- Decisions: `docs/project-memory/DECISIONS.md`
- Experiments: `experiment_results/`
```

Keep this file concise. Detailed work belongs in workstreams and experiment directories.

## Milestone

```markdown
# M01: <Stage title>

- State: <planned | active | blocked | validating | completed>
- Created: <date | unknown>
- Last updated: <date | unknown>

## Stage outcome

<One bounded, verifiable phase outcome. Do not restate the final project objective.>

## Main tasks

- [ ] <phase-level task>
- [ ] <phase-level task>

## Scope

- Included: <stage boundaries>
- Excluded or deferred: <later phases or unrelated work>

## Workstreams

- `<workstream path>` - <short purpose and state>

## Risks and dependencies

- <phase-level risk or dependency>

## Completion conditions

- <observable evidence required to finish this stage>

## Stage result

<Fill when evidence supports completion; otherwise `Pending`.>
```

Split milestones that combine independent lifecycle phases such as algorithm optimization, full evaluation, manuscript writing, deployment, or release.

## Workstream

Use one document for one coherent piece of meaningful work. Adapt the sections to planning, implementation, investigation, or experiment work.

```markdown
# T001: <Work title>

- Milestone: <ID and path>
- State: <planned | active | blocked | validating | completed>
- Created: <date>
- Last updated: <date>

## Objective and context

<Why this work matters and what it is intended to accomplish.>

## Work performed

- <Meaningful actions, implementation, investigation, or planning completed>

## Approach

<A useful account of how the work was done. Include important alternatives or constraints when they matter.>

## Results

- <Observed or verified result>
- <Failure or negative result that should be preserved>

## Interpretation and project impact

- Confirmed: <supported conclusion>
- Proposed or preliminary: <idea not yet confirmed>
- Impact: <how this changes the project, milestone, or next task>

## Related material

- Code/tests: `<paths or commands>`
- Experiments: `<experiment directory paths | none>`
- Decisions: <decision IDs | none>

## Remaining work and next action

- Remaining: <open work or unresolved issue>
- Next action: <one concrete next step>
```

Create detailed workstream records when they preserve useful project context produced by the work.

## Decision register

```markdown
# Project Decisions

## D001: <Decision title>

- Status: accepted
- Date: <date | unknown>
- Context: <why a decision was needed>
- Decision: <confirmed choice>
- Rationale: <important reasons>
- Consequences: <constraints and follow-up>
- Evidence: <user confirmation, workstream, experiment, code, or test>
- Supersedes: <decision ID | none>
```

Keep unconfirmed alternatives, proposals, and hypotheses in their workstream until a decision is confirmed.

## Experiment relationship

Represent an experiment in its workstream with a useful summary and a link to the experiment materials:

```markdown
## Related experiment

- Experiment: E005 topology-aware local-FM allocation
- Materials: `experiment_results/E005_topology_aware_local_fm/`
- Purpose: <question tested>
- Method summary: <high-level approach>
- Main result: <result or current run state>
- Project impact: <what changes because of this result>
```

The experiment directory may contain any combination of notes, commands, configuration, code, data, logs, tables, figures, environment records, or reproduction material that is useful for that experiment.

## Initialization checks

Confirm:

- the repository has one memory system rather than competing parallel structures;
- the final project objective is distinct from each milestone outcome;
- each milestone is a bounded phase with completion conditions;
- each workstream is owned by an existing milestone;
- `CURRENT_STATUS.md` links to real active records;
- milestone, workstream, decision, and experiment identifiers are unique, stable, and allocated after scanning existing records;
- the installed structure matches current project needs without duplicating an existing source of truth;
- exactly one valid managed block exists in the root `AGENTS.md`;
- repeated initialization would update the same structure rather than duplicate it.
