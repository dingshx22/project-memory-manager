# Experiment Result and Reference Protocol

Use this protocol for frequent algorithm, parameter, ablation, benchmark, and research experiments. Keep each experiment's complete facts and artifacts in one directory; record only its meaning and downstream effects in project-memory documents.

## Contents

- [Single source of experiment truth](#single-source-of-experiment-truth)
- [Result-root compatibility](#result-root-compatibility)
- [Experiment and run](#experiment-and-run)
- [ID allocation and names](#id-allocation-and-names)
- [Recommended directory structure](#recommended-directory-structure)
- [Experiment README](#experiment-readme)
- [Finding and inference boundaries](#finding-and-inference-boundaries)
- [Experiment lifecycle](#experiment-lifecycle)
- [Workstream relationships](#workstream-relationships)
- [Failures, anomalies, and exclusions](#failures-anomalies-and-exclusions)
- [Reproducibility](#reproducibility)
- [Git and large-artifact policy](#git-and-large-artifact-policy)
- [Progressive experiment reading](#progressive-experiment-reading)
- [Experiment audit checklist](#experiment-audit-checklist)

## Single source of experiment truth

Use one directory for one formal experiment:

```text
experiment_results/E<unique-id>_<short-name>/
```

Treat the directory as the sole source for experiment configuration, run state, data, logs, plots, findings, limitations, and reproduction evidence. Treat its `README.md` as the authoritative entry point and map to all evidence paths from there.

Project-memory documents must not maintain a second experiment-status ledger. They may cite the directory and record only:

- what the saved evidence means for a workstream;
- the exact unfinished breakpoint;
- a confirmed important decision supported by evidence;
- a project- or milestone-level consequence.

Never duplicate the same experiment into multiple directories for different workstreams.

## Result-root compatibility

Before creating `experiment_results/`, inspect existing `experiments/`, `results/`, `benchmarks/`, `runs/`, artifact stores, and repository documentation.

- Reuse a compatible established root and record its logical mapping.
- Do not move, rename, or duplicate existing results merely to match this protocol.
- Preserve existing stable IDs and names.
- Use repository-relative paths for repository artifacts.
- Record explicit external locations and version/checksum information for artifacts stored elsewhere.

Default only when no compatible convention exists:

```text
experiment_results/
└── E<unique-number>_<short-name>/
```

## Experiment and run

```text
Experiment = one research question, hypothesis, comparison, or evaluation objective
Run        = one execution under a parameter set, benchmark, seed, repetition, or environment
```

Example:

```text
Experiment: E012 affected-region depth ablation

Runs:
- depth=1, seed=1
- depth=1, seed=2
- depth=2, seed=1
- depth=2, seed=2
```

Keep comparable runs in the same experiment directory. Create a new experiment only when the research question, comparison objective, success criteria, or materially important methodology changes—not for every program invocation.

## ID allocation and names

Before assigning an ID:

1. Scan existing `E*` directories in the result root.
2. Search documented historical, archived, deleted, moved, and superseded IDs when available.
3. Follow an existing stable project convention when present.
4. Select the next known-unused ID.
5. Do not assume a missing number is safe to reuse.
6. Never reuse an old ID or silently replace its evidence.

Prefer:

```text
E012_affected_region_depth/
E013_fallback_threshold/
```

Avoid:

```text
test1/
new_test/
final_test/
final_final/
```

Use dates inside the README rather than as the sole identity.

When one experiment replaces another:

- mark the old experiment `Superseded`;
- preserve its evidence;
- link the replacement from the old README;
- identify the predecessor from the new README when useful;
- never overwrite or silently delete the old result.

## Recommended directory structure

Create only files and directories the experiment actually uses. Do not mechanically create empty folders.

```text
experiment_results/
└── E012_affected_region_depth/
    ├── README.md
    ├── config.yaml
    ├── command.sh
    ├── environment.txt
    ├── runs/
    │   ├── depth_1_seed_1/
    │   ├── depth_1_seed_2/
    │   └── depth_2_seed_1/
    ├── raw/
    ├── processed/
    ├── tables/
    ├── plots/
    └── logs/
```

Adapt names to the project, for example `command.ps1`, `commands.txt`, `config.json`, or a checked-in runner script.

Suggested responsibilities:

- `README.md`: authoritative entry point, state, provenance, run summary, findings, inferences, failures, and reproduction map.
- configuration files: parameters, benchmark selection, seeds, repetitions, and build flags.
- command/runner files: exact commands or executable orchestration.
- `environment.txt`: software, hardware, compiler, driver, container, and dependency details.
- `runs/`: per-run configurations, logs, state, and outputs when separation helps.
- `raw/`: immutable or minimally transformed captured results.
- `processed/`: normalized, filtered, joined, or aggregated data.
- `tables/`: compact final or intermediate summaries.
- `plots/`: figures and, when useful, source scripts.
- `logs/`: key execution/error logs not stored per run.

## Experiment README

Every formal experiment directory must have a lightweight `README.md`. Fill fields from evidence. Use `unknown`, `not recorded`, or `pending` when information is unavailable; never guess.

```markdown
# E012: Experiment title

Status: Planned | Running | Partial | Completed | Failed | Superseded
Date: <ISO date/range | unknown>
Related milestone: <M-nn and path | none>
Supersedes: <E-nnn | none>
Superseded by: <E-nnn | none>

## Related workstreams

- `<workstream file or OVERVIEW.md path>`

## Objective

<Research question or comparison objective.>

## Hypothesis

<Testable expectation | pending | not applicable.>

## Code version

- Commit: <full/short commit | unknown>
- Branch: <branch | unknown>
- Dirty working tree: <yes | no | unknown>
- Relevant diff or patch: <path/description | none | not recorded>

## Dataset or benchmarks

- Name/version: <value | unknown>
- Split/subset/cases: <value | not applicable>
- Source or checksum: <value | not recorded>

## Configuration

- Configuration files: <paths>
- Parameters: <summary or path>
- Seeds: <values | not recorded | not applicable>
- Repetitions: <count | not recorded>
- Build mode: <debug/release/profile/etc. | unknown>

## Environment

- Environment record: <path | not recorded>
- Software: <versions or path>
- Hardware: <CPU/GPU/memory/host or unknown>

## Run command

```text
<exact command or reference to command/runner file>
```

## Run status

| Run | Parameters/benchmark/seed | Status | Output | Notes |
|---|---|---|---|---|
| <run-id> | <values> | <pending/running/completed/failed/excluded> | <path> | <notes> |

## Artifact locations

- Raw results: <path | pending | none>
- Processed results: <path | pending | none>
- Tables: <path | pending | none>
- Plots: <path | pending | none>
- Logs: <path | pending | none>
- External artifacts: <location/version/checksum | none>

## Result summary

<Compact measurement summary with links to saved evidence. Use pending until supported.>

## Verified findings

- <Facts directly supported by saved results.>

## Preliminary inferences

- <Plausible explanations suggested by evidence but not yet isolated or confirmed.>

## Follow-up hypotheses

- <Ideas that require additional experiments.>

## Failed or excluded runs

- <run ID, failure/exclusion reason, evidence path, retry judgment, and effect on aggregation | none>

## Limitations

- <Validity limits, missing cases, confounders, or unknowns.>

## Reproducibility notes

- <Steps, prerequisites, processing scripts, nondeterminism, and regeneration instructions.>
```

Do not mark `Completed` until required runs and analysis are saved and completion criteria are met. Discussion alone does not require a directory. A `Planned` directory is appropriate only when a durable experiment definition, unique ID, objective, and configuration or run plan are worth preserving.

## Finding and inference boundaries

Use these meanings consistently:

```text
Verified finding
= a fact directly supported by the experiment's saved data and analysis

Preliminary inference
= an explanation suggested by evidence but not sufficiently isolated or validated

Follow-up hypothesis
= an idea that requires a future experiment
```

Keep result measurements separate from causal interpretation. Never promote an inference or hypothesis into a finding because it seems plausible. Record what new evidence would be required.

When a workstream cites the experiment, copy only concise task-relevant findings/inferences/hypotheses and the experiment path. The experiment README remains authoritative if wording diverges.

## Experiment lifecycle

- **Planned**: durable experiment definition exists, but no run evidence exists.
- **Running**: execution is active or the first run started.
- **Partial**: some planned runs or analysis exist, but required evidence remains.
- **Completed**: required runs, artifacts, analysis, and findings are saved.
- **Failed**: the experiment cannot currently produce required evidence; preserve partial work and failure details.
- **Superseded**: a named later experiment replaces the question, method, or evidence package.

Recommended transitions:

```text
Planned -> Running -> Partial -> Completed
                   -> Failed
Planned/Running/Partial/Completed/Failed -> Superseded
```

Update the README when status, related workstreams, run matrix, configuration, processing, evidence paths, finding/inference boundaries, failure/exclusion state, limitation, or reproduction instructions change materially.

Completing one run usually changes only the experiment directory and possibly the recovery breakpoint. It does not automatically change a milestone, project status, or justify a progress document.

## Workstream relationships

One experiment may support multiple workstreams. In the experiment README:

```markdown
## Related workstreams

- `docs/project-memory/workstreams/M02/T03_GAIN_UPDATE.md`
- `docs/project-memory/workstreams/M02/T05_INTEGRATION/OVERVIEW.md`
```

Each workstream may cite the same directory and record its own interpretation:

```markdown
### E012: Affected-region depth ablation

- Status: Completed
- Artifacts: `experiment_results/E012_affected_region_depth/`
- Verified findings: depth 2 gives the best tested runtime-quality trade-off.
- Preliminary inference: benchmark size may influence the runtime curve.
- Impact: keep depth 2 as the current default and add larger-benchmark validation.
```

Do not create separate experiment copies or result summaries as alternate truth sources.

For a complex workstream, create `progress/Pxxx_<outcome>.md` only if the experiment work forms an independently useful verified progress unit. The progress document must cite the experiment directory and omit full artifacts.

## Failures, anomalies, and exclusions

Preserve:

- exact command or runner version;
- configuration and environment;
- completed, incomplete, failed, and excluded run IDs;
- error logs or stack traces stored as artifacts;
- failure cause when known, otherwise `unknown`;
- whether retry is worthwhile and under what change;
- effect on verified findings, aggregation, and the related workstream.

Do not delete failed or anomalous runs without explanation. For exclusions, record the run IDs, rule and reason, data retained in the final aggregate, processing script/configuration, and whether restoring the runs changes findings when known.

Keep raw evidence immutable when practical. Write corrected or filtered data to `processed/` and document the transformation.

## Reproducibility

Record when available:

- Git commit and branch;
- working-tree cleanliness and relevant diff/patch;
- build mode, compiler, and runtime flags;
- configuration files and exact commands;
- benchmark/dataset name, version, split, source, and checksum;
- parameters, seeds, repetitions, and run matrix;
- software environment, container, and hardware;
- raw data and immutable run outputs;
- processing, filtering, aggregation, and plotting scripts;
- final tables and figures;
- failed, anomalous, retried, and excluded runs.

Do not claim reproducibility when critical inputs are unknown. State gaps precisely. Do not derive formal findings solely from terminal output; save or export evidence into the experiment directory.

## Git and large-artifact policy

Inspect repository policy, `.gitignore`, existing storage conventions, Git LFS use, and constraints before adding outputs.

Usually suitable to commit when reasonably sized and permitted:

- experiment README;
- configurations and runner scripts;
- processing and plotting scripts;
- small CSV/JSON/text results;
- final summary tables and figures;
- key diagnostic logs;
- environment and reproduction notes.

Often unsuitable to commit directly:

- multi-gigabyte raw logs;
- large benchmark or dataset copies;
- regenerable caches;
- build artifacts;
- large intermediate files;
- repeated binary outputs.

For external or uncommitted artifacts, record location, filenames/object IDs, checksum or version marker, regeneration/download instructions, compact repository summaries, and retention risk.

Do not automatically introduce Git LFS, cloud storage, a database, artifact service, or another dependency. Use an existing project mechanism or obtain explicit authorization. Never commit secrets, credentials, private datasets, or restricted artifacts.

## Progressive experiment reading

For an experiment-related task:

1. Read the active workstream file or overview.
2. Read the referenced experiment README.
3. Read required processed summaries, final tables, or plots.
4. Read raw logs, individual runs, or full raw data only to resolve a specific question.

Do not scan every experiment directory by default. Scan the entire result root only for new-ID allocation, unknown-experiment discovery, orphan/duplicate audit, project-wide inventory, or explicit full aggregation.

## Experiment audit checklist

Confirm:

- ID is unique, stable, and not reused;
- directory name is meaningful;
- README exists and is authoritative entry point;
- experiment question is distinct from runs;
- status matches saved runs and analysis;
- related milestone/workstream/decision paths resolve, or retained purpose is explicit;
- workstream paths point back to the same experiment directory;
- multiple workstreams reuse one directory;
- verified findings match saved evidence;
- preliminary inferences and follow-up hypotheses remain qualified;
- commit, branch, dirty state, configuration, commands, data, seeds, repetitions, environment, and build mode are recorded or explicitly unknown;
- failed, excluded, anomalous, and superseded evidence remains visible;
- raw and processed artifacts are not silently conflated;
- large/external artifacts have location, version/checksum, and regeneration notes;
- no unapproved Git LFS or external-storage scheme was introduced;
- no orphan experiment was deleted merely because its relationship was missing.
