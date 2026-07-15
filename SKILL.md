---
name: project-memory-manager
description: Initialize or refresh a lightweight, repository-local project memory system. Use when Codex needs to set up project memory, install durable AGENTS.md instructions, organize project objectives into milestones and detailed workstream records, add flexible experiment-result storage, or non-destructively adapt an existing repository memory layout.
---

# Project Memory Manager

Install a small project-memory structure and durable repository instructions. Treat this Skill as an initializer and repair tool, not as a service that must be invoked during every later task.

## Installed model

Use these logical roles:

```text
root AGENTS.md                 = durable instructions for later agents
docs/project-memory/
|-- CURRENT_STATUS.md         = concise project-level snapshot and navigation
|-- DECISIONS.md              = confirmed decisions that constrain later work
|-- milestones/               = bounded, verifiable project stages
`-- workstreams/<milestone>/  = detailed records of meaningful project work
experiment_results/<id>/      = experiment-specific materials chosen by the agent
```

Keep the initial structure small. Recover active context by following `CURRENT_STATUS.md` to the active milestone, relevant workstream, and related experiment materials. Add other files and directories when the project's actual work requires them.

Use stable identifiers for milestones (`M`), workstreams (`T`), decisions (`D`), and experiments (`E`). Before allocating an identifier, scan existing records of that type, choose the next known-unused value, and preserve assigned identifiers without renumbering or reuse.

## Initialize the repository

Read [references/templates.md](references/templates.md) completely before initializing, refreshing, or restructuring a memory system.

1. Read the entire root `AGENTS.md` when present.
2. Inspect the repository's existing instructions, README, status or roadmap documents, documentation, experiment/result directories, code, tests, and available version-control state.
3. Identify compatible existing documents before creating new ones. Adapt them when they already fulfill a logical role; do not create a parallel source of truth.
4. Establish the project objective and current stage only from user direction and available project evidence. Mark missing facts `unknown` or ask the user when a wrong assumption would materially alter the structure.
5. Create or adapt the smallest useful memory structure. Use the default paths only when the repository has no compatible convention.
6. Separate the final project objective from milestones. A milestone must represent one bounded phase with its own completion conditions, such as algorithm optimization, full evaluation, or manuscript preparation.
7. Create only the active milestone and immediately useful future milestones. Do not generate speculative detail merely to fill a roadmap.
8. Scan existing milestone, workstream, decision, and experiment identifiers before assigning new ones.
9. Create the current workstream only when meaningful project work already exists. Later agents may add multiple detailed workstream documents under the owning milestone.
10. Create `experiment_results/` as a result root when formal experiments are part of the project. Let each experiment's needs determine its directory contents.
11. Install or refresh exactly one managed project-memory block in the root `AGENTS.md` using the template in [references/templates.md](references/templates.md).
12. Validate paths, links, identifier uniqueness, milestone/workstream ownership, marker integrity, and the absence of duplicate memory systems.
13. Report what was created, adapted, preserved, omitted, and left unresolved.

## Model milestones correctly

Treat the project objective as the final destination and milestones as stage gates toward it.

A milestone should:

- describe one coherent phase-level outcome;
- contain a bounded set of major tasks;
- have observable completion conditions;
- own the workstream records produced during that phase.

Split a milestone when it combines distinct lifecycle phases such as algorithm discovery, full evaluation, manuscript writing, deployment, or release. Do not use the final project objective verbatim as the first milestone outcome.

## Model workstreams as detailed work records

Store detailed, durable records under `workstreams/<milestone-id>/`. Allow multiple documents when separate pieces of work deserve independent retrieval.

A workstream record may describe:

- a plan or technical design;
- an implementation or investigation;
- an experiment design, execution, or analysis;
- a meaningful project discussion and its consequences;
- verified results, open hypotheses, failures, and next actions.

Create or update a workstream because the work produced reusable project information, not merely because a conversation ended. Conversation end is a common time to perform this check. Ordinary explanations, metric definitions, generic algorithm questions, simple file inspection, and discussions without project consequences do not require a record.

Prefer updating an existing record when the work continues the same coherent topic. Create a new document when the work forms a distinct task, experiment, investigation, design, or outcome. Do not impose a low document-count target and do not create empty conversation logs.

## Keep experiment storage flexible

Use one stable, unique directory for each formal experiment, normally:

```text
experiment_results/E<unique-id>_<short-name>/
```

Let the agent decide which files and subdirectories are useful for that experiment. Depending on the work, these may include a description, configuration, scripts, commands, environment details, raw or processed data, logs, tables, figures, failures, or reproduction notes. None is universally required.

Require only that:

- experiment IDs are not reused;
- materials for one experiment remain discoverable together;
- the related workstream links to the experiment directory and summarizes its project meaning;
- claims distinguish observed results from interpretation or untested hypotheses;
- the saved material is sufficient for the claims actually made.

Keep detailed experiment material in its experiment directory and summarize only its project meaning in project-memory documents.

## Install durable behavior in AGENTS.md

The managed block is the operational memory protocol for later agents. It must explain:

- what each memory file and directory is for;
- what to read before substantial work;
- when to create or update a workstream;
- how experiments relate to workstreams;
- when project status, milestones, and decisions should change;
- that a final response should report memory changes or explicitly report no change.

Later agents should follow this block without needing to invoke this Skill again. Do not describe this as background, scheduled, asynchronous, or daemon behavior.

## Preserve and migrate safely

Use these exact markers:

```markdown
<!-- project-memory-manager:start -->
<!-- project-memory-manager:end -->
```

- Preserve all user-authored `AGENTS.md` content outside the managed markers.
- Add one block when none exists; replace only the marked block when exactly one valid pair exists.
- Never append a duplicate block.
- Stop and report unmatched, reversed, nested, or conflicting marker pairs instead of guessing.
- Make repeated initialization idempotent.
- Preserve compatible existing paths and naming conventions.
- Do not delete or rename existing memory or experiment records merely to match the defaults.
- Preserve useful content in compatible existing memory files. Consolidate overlapping responsibilities only when the result is clear and authorized.
- Do not invent completed work, decisions, milestones, or experiment results.

## Validate the result

After initialization or repair:

1. Re-read every file changed by the operation.
2. Confirm exactly one valid managed marker pair.
3. Confirm `CURRENT_STATUS.md` links to existing active records.
4. Confirm each created workstream belongs to an existing milestone.
5. Confirm milestone, workstream, decision, and experiment identifiers are unique and stable.
6. Confirm referenced experiment paths exist or are explicitly planned.
7. Confirm the installed structure matches current project needs without creating a duplicate source of truth.
8. Confirm a later agent can recover the active context using only `AGENTS.md` and the installed memory files.

Use workstreams for durable project knowledge rather than chronological chat transcripts or installation-process notes.
