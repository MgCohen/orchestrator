# Workflows and runs

## 1. Purpose

The module defines workflows as configuration (a graph of steps) and moves one run of a workflow from step to step with a deterministic runner. It serves an orchestrator session that owns a run, the worker sessions that do its steps, and the user who answers its questions and approvals. It exists so that a multi-step process (for example planning) has a fixed shape, a recorded history and clear waits, and does not live only in agent prompts.

The module also holds the template system: the message templates, the modes and the workflows are three catalogs of one definition store, checked with JSON Schema and rendered with a small `{{field}}` syntax.

## 2. History

| Date | PR or commit | What changed | Why |
|---|---|---|---|
| 2026-11-16 | `e7b412a` | Seven message templates (`schema.json`, `render.md`); `TemplateSet` reads `templates/` | One source for each text that a session or the user gets |
| 2026-11-16 | `8126d3d` | Thin plugin: the MCP tool input schema is the template `schema.json` | The engine checks the fields before the tool call |
| 2026-11-17 | `7ce3a91` | The kinds `decision` and `query` join into one kind `question` | Two kinds for one act confused the sessions |
| 2026-11-17 | `0a6d8aa`, `f973ead` | `view.json` for each kind; `Views` render model for the card, row and document | The UI shows each kind from data, not from code for each kind |
| 2026-11-17 | PR #30 (F1), `bf00056` | `ITemplateStore`, local store, `_spec/` files, look catalog with one Razor component for each look | Added templates live in the store; a store template can replace a core template |
| 2026-11-17 | PR #29 (C1) | Stream and workflow design: roles, types, workflow graph, executors | The user asked "what is a stream and its workflow" before more real use |
| 2026-11-18 | PR #36 (F2), `35d759b` | Templates, modes and workflows on `IRepository<Doc<Definition>>`; `workflow.schema.json`; `planning` workflow | One definition shape for a later Notion store (H6) |
| 2026-11-18 | PR #41 (C2), `7d749f8`, `e55b1b7` | `WorkflowRunner`, three executors, `runs/<id>.json`, `orch run` commands, 38 runner tests | Make the C1 design run |
| 2026-11-18 | C3 live run (`docs/plan.md`) | One planning run from entry to done on a scratch store, 143 envelopes | First real proof; found C3-F1 to C3-F7 |
| 2026-11-18 | PR #45 (C5), `a3ad183` | A run closes its stale question; an ask step reuses the open question of the owner | Fixes of C3-F2 and C3-F3 |
| 2026-11-18 | L live demo | `planning-586ab943` waited at step `answer` on `haiku` | L-F2: a weak model ends its turn after `orch run start` |
| 2026-11-20 | PR #56 (P), `ece44f7` | Workflows sketches, data gaps P-G1 to P-G15 | Plan the UI of F2 Workflows |
| 2026-11-20 | `79de3c3`, `d1dd65d` | `workflow-graphs.html`: five sample workflows in four graph shapes | Find a graph shape for loops, fan-out and open graphs |
| 2026-11-21 to 22 | `5d68c74`, `0ab291c`, `20fa421` | `run-views.html` rounds 1 to 3; the Git tree shape wins | The user picked the Git tree for the run page |
| 2026-11-23 | decisions "P, F2" | Workflow model P5 "Forward and restart"; two definition kinds; issue #80 | Workflow brainstorm artifact, version 10 |
| 2026-11-24 | `4aeeded`, `docs/f2-page-intents.md` | Intent pass and sketch round 5; F2 is "sketched" | The user: "this workflow is done for now" |
| 2026-11-23 | K, W audits | `WorkflowHost` is feature logic in Store (K finding C2); `runs/` is only in files (W-9) | Architecture rules A1 to A9 and stream rules R1 to R8 |

Sessions and discussions:

- The build sessions of C1, F1, F2, C2, C3 and P ran on the other computer. Their transcripts are not on this computer (no `C--Dev-playground/*.jsonl`).
- C1 design (2026-11-17 to 18): the user answered W1 to W5 and T1 to T3e in chat (`docs/decisions.md` rows 101 to 113).
- C3 live run and L demo (2026-11-18): `docs/plan.md`, sections "C3 live run" and "L live demo".
- P task (2026-11-20 to 25): `docs/handover/P.md`; model source https://claude.ai/artifact/4hexcdNxAtjP4ZF1hoonC8 (P5).
- Sessions that used the orchestrator (`C--Dev-vsa-*-wt-orch-*`, 2026-11-30): the worker agent text has rule 9 ("end it with the `orch run step` command"). No session started a run.
- Real store `%LOCALAPPDATA%\orch\store` has no `runs/` folder and no `templates/` folder. So no real run exists, and no store template exists.

## 3. Decisions

| Decision | Reason | Source |
|---|---|---|
| Render syntax: `{{field}}` and `{{#field}}...{{/field}}`; a list shows as "a, b" | The simplest syntax for optional fields | `decisions.md` 2026-11-16 |
| `Orchestrator.Core` reads template files (`TemplateSet`) | Validate and render belong in Core | `decisions.md` 2026-11-16. Later in conflict with K rule A9 (IO only in `Store/Local`) |
| PR texts are extra renders of the question template (`render/pr-*.md`) | A PR shows one decision | `decisions.md` 2026-11-16 |
| Added templates live in `<store>/templates/<kind>/` | User decision F1 Q1 | `decisions.md` 2026-11-17 |
| A store template with a core name replaces the core template; a core template cannot be removed | Customization of a core kind | F1 Q2 |
| `_spec/` holds `meta.schema.json`, `view.schema.json`, `looks.json`, `mode.schema.json`, `workflow.schema.json`; one Razor component for each look | Parity of app and page is a test | F1 Q6 |
| One entity `Definition` (files of one folder by path) for all three catalogs | One shape for a Notion store | F2 |
| `modes` and `workflows` are reserved kind names | One folder rule for the hook and C# | F2, `TemplateStore.Reserved` |
| A workflow is a graph: one entry step, a definition of done, no fixed exit, loops allowed | User decision C1 W1 (refined) | `decisions.md` row 105 |
| Workflows first as Markdown or a skill, later in the template store | C1 W2. **Reversed** by F2: workflows are `workflow.json` in the catalog | rows 102, 168 |
| Traversal "valid, then pick": one valid next step goes; many: agent picks; none: stop and ask | A state machine needs each condition coded; a pure agent choice is not deterministic | C1 T2, row 107 |
| Each step defines its approval: `by` and `required`, `skippable` or `ignored` | User decision C1 W5 | row 108, 195 |
| Executors `agent`, `ask`, `tool`; replaces `actor` (agent, human) | C1 runner section | F2 row 170 |
| Conditions are text; the session reports true conditions with `--holds`; text compare with no case and no end period | Deterministic, no model call; tool checks later | F2-2, C2 row 189 |
| An agent step ends with `orch run step`, no plugin tool | The brief asked for `orch` commands | C2 row 191 |
| The session sends the step messages; the runner sends only ask, approval, stuck questions, the pick notice and the done message | The message content needs the agent | C2 row 193 |
| The answer of an ask step with an approval is also the verdict (first word) | One question is enough for the user | C2 row 194 |
| A run records the version at start; each step reads the current definition | A copy for each run is not necessary now | C2 row 203. In conflict with the doc comment `WorkflowRun.cs:7` |
| The owner gets role `orchestrator`; a step session gets `worker`; the run end does not reset a role | C1: the run gives the role | C2 row 199 |
| Run page shape: Git tree, graph left, rows right | User answer after two rounds | P row 295, 301 |
| Workflow model P5: forward moves (branch, merge), child flow, exit with a named result, restart to step 1 | Workflow brainstorm v10 | P row 296. **Not built** |
| Steps belong to their workflow in version 1 (Q-D1) | Reuse depends on store design #80 | P row 304 |
| W-3 Runs page removed; a run belongs to a session | Runs show on the session views | P row 310 |

## 4. How it works

### Folder tree

```
src/Orchestrator.Core/Workflows/
├─ WorkflowRun.cs        run state records: WorkflowRun, RunStep, RunWait; RunStates, WaitKinds, ApprovalStrategies, RunVerdicts
├─ WorkflowRunner.cs     the runner: Start, Step, Stop, Route ("valid, then pick"), approvals, done, 200-visit guard
├─ Executors.cs          StepResult, StepStart, IStepExecutor, IWorkflowTool, IRunSessions, IRunMessages; Tool, Ask, Agent executors
└─ RunPrompt.cs          the text prompt of one step, with each condition and the end command
src/Orchestrator.Core/Templates/
├─ Definitions.cs        DefinitionCatalog<T>; ModeDefinition; WorkflowDefinition, WorkflowStep, graph checks
├─ TemplateStore.cs      TemplateFiles, LayeredDefinitions (core + store layers), ITemplateStore, TemplateStore
├─ TemplateSet.cs        Kinds, TemplateMeta, Template, TemplateSet: load, Validate, Render
├─ TemplateCheck.cs      TemplateSpec (_spec loader); checks of meta, view, looks, example
├─ Render.cs             the {{field}} and {{#field}} renderer
└─ View.cs               ViewSpec and Views: document and preview models from view.json
src/Orchestrator.Store/WorkflowHost.cs     IRunSessions + IRunMessages on the registry and the event stream
src/Orchestrator.Cli/Commands/RunCommands.cs   orch run start|show|list|step|stop
templates/
├─ _spec/                spec schemas of the marker files, looks.json
├─ <kind>/               11 message kinds: schema.json, meta.json, view.json, example.json, render.md, render/*.md
├─ modes/<name>/         auto, chat, ask, approve: mode.json
└─ workflows/planning/   workflow.json, 7 steps
docs/workflow-graphs.html, workflows-sketches.html, run-views.html, run-views/   UI sketches (SVG + JSON), no code
```

### Flow of one run

```mermaid
flowchart TD
    A[orch run start] --> B[Enter step]
    B --> C{executor.Start}
    C -->|result now| E[Complete]
    C -->|wait agent, ask, tool| W[status waiting]
    W -->|orch run step| R[Result: input or Poll]
    R --> E
    E --> X{exit condition holds?}
    X -->|no| W
    X -->|yes| P{approval}
    P -->|no verdict| W
    P -->|refuse| S[stopped]
    P -->|approve, change, skip, ignored| D{done step and done holds?}
    D -->|yes| F[done, notify owner]
    D -->|no| V{valid next steps}
    V -->|one or pick| B
    V -->|many| W
    V -->|none: stuck question| W
```

### States and waits

| Status | Meaning |
|---|---|
| `running` | Only inside a call; a saved run is `waiting`, `stopped` or `done` in practice |
| `waiting` | `wait.kind` tells for what |
| `stopped` | `orch run stop`, refused approval, or 200 visits (`WorkflowRunner.cs:17`). No resume |
| `done` | A step with `"done": true` and the definition of done in the holds, or `--done` |

| Wait kind | Who moves it | How |
|---|---|---|
| `agent` | The step session | `orch run step <run> --holds "..."` |
| `ask` | Any caller after the answer | `orch run step <run>` with no input polls the thread |
| `tool` | Any caller | `orch run step` runs the tool again |
| `exit` | The step session | `--holds` with the exit condition |
| `approval` | `approval.by`, then any caller | Answer, or `--verdict`, or `--skip-approval` (skippable only) |
| `pick` | The step session | `--pick <step>` (a notice, not a question) |
| `stuck` | The user answers; any caller | `--pick`, or first word of the answer; any step id is allowed (`WorkflowRunner.cs:94`) |

### Main rules

- A condition holds when the holds of the **current visit** have the same text (`WorkflowRunner.cs:285`). Holds do not carry over from earlier visits. A verdict adds the fact `the verdict is <verdict>`.
- A next step is valid when its `next[].when` and the `when` of the target step both hold. No text: always true.
- The ask step reuses an open question that the owner asked itself since the step before (`Executors.cs:154`, C3-F3). Else it asks the `question` output of the step before, else "title: instructions".
- An agent step resolves its session: `owner`, `new` (child worker), `{session}`, `{type}` (active session of that type in the work tree, else a new child). `SameType` ignores the `orch:` prefix (`Executors.cs:230`).
- When a run leaves a wait with a question thread and that thread has no answer, `CloseStale` closes it with a supervisor answer and a `question-closed` notice (`WorkflowRunner.cs:105`, C3-F2).
- `Outputs` is one dictionary by name; a later output of the same name replaces the earlier one.

### Data

| Reads | Writes |
|---|---|
| `templates/workflows/<name>/workflow.json` (core and store layer) | `runs/<id>.json` with `.lock` (only `WorkflowRunner`) |
| Session registry (`Get`, `Tree`, `Chain`) | Registry `role`, `workflow` (`SetRole`) |
| Event stream: first answer of a thread, open questions of the owner | Events: `question` (thread `run-<hex>`), messages, answers, `notice question-closed` |
| | New session: registry entry + brief (`Messages.NewSession`, skill `orch-report`) |

### Template system

| Catalog | Marker | Other files | Spec | Read by |
|---|---|---|---|---|
| `templates/<kind>/` | `schema.json` | `meta.json`, `view.json`, `example.json`, `render.md`, `render/*.md` | `meta.schema.json`, `view.schema.json`, `looks.json` | Event stream, UI, `Renderer`, plugin hooks |
| `templates/modes/<name>/` | `mode.json` | `render/*.md` | `mode.schema.json` | Session settings (S4) |
| `templates/workflows/<name>/` | `workflow.json` | `render/*.md` | `workflow.schema.json` | `WorkflowRunner` |

Definition, check and render of one message kind:

| File | Role | Check (`TemplateCheck.cs`) |
|---|---|---|
| `schema.json` | The fields; also the MCP tool input schema (`plugin/hooks/tools.ts:14`) | Parses; has `properties` |
| `meta.json` | Purpose, `from`, `to`, `needs`, `replies`, `card`, `turn` | Against `meta.schema.json`; `type` = folder |
| `view.json` | Card, row, document: facts, blocks, looks, actions | Against `view.schema.json`; each field in the schema; each look in `looks.json` and allowed in its place; one main action |
| `example.json` | One valid body | Matches `schema.json` |
| `render.md`, `render/<name>.md` | Texts for a receiver: `session`, `parent`, `tool`, notice kinds, PR texts | No check of placeholders against the schema |

Three validation levels for a post: (1) the engine checks the MCP input schema; (2) the plugin checks required fields and `from`/`to` (`plugin/hooks/stream.ts:50`); (3) `EventStream` checks the full schema, `from`, `to` and `replies` (`EventStream.cs:173`). `Renderer.cs` picks the render name by kind and receiver.

### Contracts

| Direction | Party | Contract |
|---|---|---|
| Calls | Session registry (S2) | `Get`, `List`, `Chain`, `Update` role and workflow |
| Calls | `Messages` (Store) | `NewSession`, `Send`, `Answer` |
| Calls | Event stream | `Post` question and notice, `FirstAnswer`, `PostsFrom`, `DecisionEvent` |
| Calls | `Home.Workflows`, `Home.LoadTemplates` | Layered catalogs on `<home>/templates` and `<store>/templates` |
| Called by | `orch run` (CLI) | `WorkflowHost.Runner(store, writer)`; no tools passed |
| Called by | Agent texts `plugin/agents/orchestrator.md`, `worker.md` | "start it with `orch run start`", "end it with `orch run step`" |
| Called by | Remote store | `StoreWire.WorkflowRuns` repository over HTTP |
| Not called by | Supervisor, Web API, UI | No code drives or shows a run (P-G2, P-G3) |

## 5. Capabilities and expectations

| Capability | Expected behaviour | Proof | Status |
|---|---|---|---|
| Workflow definition check | Refuse repeated ids, unknown entry or next, wrong session or tool fields, unknown kind, no done step, unreached step | `A_workflow_with_a_broken_graph_is_refused`, `The_planning_workflow_is_a_valid_graph_with_the_question_loop` | works |
| Planning run entry to done | read, ask, answer, record, spec, approve, propose | `The_planning_workflow_runs_from_its_definition_...`, C3 live run | works |
| Valid, then pick | One goes, many wait for pick, none ask | `One_valid_next_step_goes_there`, `Many_valid_next_steps_wait_...`, `No_valid_next_step_stops_the_run_and_asks` | works |
| Exit condition | Run stays on the step until it holds | `The_exit_condition_keeps_the_run_on_the_step_until_it_is_true` | works |
| Approval strategies | required, skippable, ignored, refuse stops | Five approval tests | works |
| Definition of done | Done only when the text holds | `A_done_step_ends_the_run_only_when_...` | works |
| Loop guard | Stop at 200 visits | `A_loop_with_no_end_stops_at_the_visit_limit` | works |
| Agent session resolve | owner, new, existing, type | Four agent step tests | works; `{type}` not used live (C3) |
| Tool step | Runs `IWorkflowTool` | `A_tool_step_runs_its_tool_...` | partial: no tool exists in production; `WorkflowHost.Runner` gets none |
| Stale question close | Close an open run question when the run moves | `A_run_that_moves_on_closes_its_stale_stuck_question` | works |
| One question for ask | Reuse the owner question | `An_ask_step_uses_the_open_question_of_the_owner_...` | works |
| Run moves by itself after an answer | Not expected by code: a caller must run `orch run step` | L demo: run waited at `answer` | broken in use |
| Run state survives a new runner | Read from repository | `The_run_state_is_on_the_repository_...` | works |
| Template check | Meta, view, looks, example | `TemplateTests`, `ViewTests` (14) | works |
| Store layer replace | Store wins; remove brings core back | `A_store_mode_replaces_a_core_mode_until_it_is_removed` | works; never used in real store |
| Plugin and C# read the same catalogs | Same marker and name rules | `The_plugin_hook_reads_the_same_catalogs_as_the_csharp_code` | works |
| Render sections | Section only with a value | `A_section_shows_only_when_its_field_has_a_value` | works |
| Run UI (W-1 to W-C2) | Pages for workflows and runs | Sketches round 5 only | untested (not built) |
| Parallel steps, child flows, restart (P5) | Fan-out, join, levels, restart passes | `workflow-graphs.html` samples | not built |

## 6. Problems

| Problem | Effect on the user | Cause | Workaround today | Source |
|---|---|---|---|---|
| Nothing drives a run | A run stops at an answered ask or approval until a session runs `orch run step` | No supervisor tick polls runs; only the CLI calls `Step` | The owner runs `orch run step <run>` | `WorkflowRunner.Step`, grep: no caller in Supervisor |
| A weak model ends its turn after `orch run start` | Run stays at step `read`, no stuck question | The agent text alone is not enough on `haiku` | The demo goal names each command | L-F2 |
| Conditions are free text that must match | A small word change sends the run to `stuck` and a high question to the user | Text compare (`Holds`) | The prompt lists each condition with its exact words | C3-F2, O-1 open |
| Holds are per visit only | A fact from an earlier step does not count later | `Facts(run.Current)` | Repeat the fact in each step | `WorkflowRunner.cs:232` |
| Output names with spaces | `--output-open questions` cannot be typed as one CLI option | Planning outputs are phrases | Write outputs to files, as the instructions say | `RunCommands.cs:94`, `planning/workflow.json` |
| Definition version not kept | A changed definition changes open runs | Each step reads the current definition | None | C2 row 203; doc comment `WorkflowRun.cs:7` says the opposite |
| Stuck pick allows any step | The first word of a user answer can move the run to any step | `allowed` = all step ids | None | `WorkflowRunner.cs:94` |
| Stopped run cannot resume | The work restarts as a new run | No resume or "go back to X" | Start a new run | P-G12 |
| No run API, no `run.changed` event, no stream on a run | The UI cannot show runs; views must poll files | Runs live only in `runs/` | `orch run show` | P-G1 to P-G3, W-9 |
| Step `messages` and `templates` are prompt text only | The runner does not check that a step sent its report | C2 row 193 | Trust the agent | `RunPrompt.cs` |
| One current step | Fan-out and join (Feature delivery sample) cannot run | `WorkflowRun.Step` is one id | None | `workflow-graphs.html` w4 |
| Feature logic in Store | Breaks rule A9 and slice rules | `WorkflowHost.cs` in `Orchestrator.Store` | None | K finding C2 |
| Supervisor reads templates only at start | A template change needs a restart | `TemplateSet` loads once | Restart the supervisor | F1-3, F2-4 |
| Render placeholders not checked | A wrong `{{name}}` renders empty, with no error | `TemplateCheck` skips render files | Tests for some kinds | `TemplateCheck.cs` |
| Duplicate validation in TS and C# | Two code paths for one rule set | Engine runs only TypeScript hooks | `The_plugin_hook_reads_the_same_catalogs_...` test | `stream.ts`, `EventStream.cs` |
| Provider: installed `orch` has no `run` command | A session calls an old `orch` | Sessions call `orch` by name on `PATH` | `ORCH_BIN`, supervisor folder first on `PATH` | C3-F5 |
| Provider: no model or effort setting for a turn | Cheap test runs need `ANTHROPIC_MODEL` | Provider has no option | Environment variable | L-F3 |
| Provider: host env leaks into turns | A demo root got the app id of the host session | Supervisor passes its full environment | The demo removes the variables | L-F1 |
| Provider: chat answer path | A chat line could close a run question by mistake | `answerFromChat` (W5) | Only `answer:` prefix closes | W5, PR #27 |

## 7. Keep or change

### Keep

- **Workflow as configuration with a JSON Schema and graph checks.** The check catches broken graphs before a run starts.
- **"Valid, then pick" traversal.** It is deterministic where it can be, and it asks only when it must. The user chose it (C1 T2).
- **Explicit wait records with a kind.** Each wait tells who must act and how. A UI wait card (W-C2) maps one to one.
- **One history entry for each step visit.** Loops stay visible; the run page (W-4) needs it.
- **Approval strategies `required`, `skippable`, `ignored`, and the verdicts approve, change, refuse.** Simple and different rules.
- **Close of stale run questions (C3-F2) and one question for one answer (C3-F3).** Both came from the real run.
- **Executor ports `IRunSessions`, `IRunMessages`, `IWorkflowTool`.** The runner names no provider and no store.
- **The visit limit.** A loop with no end stops.
- **Two layers of definitions (core read-only, store replaces).** One rule for all catalogs and all repositories.
- **One template folder for each kind: schema, meta, view, example, renders.** One source for the tool schema, the post check, the UI and the texts.
- **The look catalog with a component check.** The app and the docs page stay in parity.

### Change or drop

- **Drive runs from events.** An answer, a verdict or a report must move the run with no CLI call. Make a run a projection of the stream (rule R1, W-9) with `run.*` envelopes.
- **Keep the definition version in the run.** Copy or pin the definition at start (issue #80 Q3). Fix the doc comment.
- **Make conditions structured.** Use named results ("ways out") from P5 in place of free-text holds, or a tool check. Text match fails on word changes (O-1).
- **Model levels, passes and parallel lanes.** P5 needs child flows, restart with reason and limit, and branch and merge. The current model has one step id.
- **Move `WorkflowHost` out of Store** into a feature slice (K rule A9).
- **Drop free-text output names.** Use ids for inputs and outputs, and template documents as values (F2 page intents).
- **Limit the stuck pick** to the next steps of the step, not all steps.
- **Check render placeholders** against `schema.json` at template check.
- **One validator.** Generate the TS check from the same schema, or post only through one path.
- **Hot reload of templates** in the supervisor, or a version stamp on each definition.

### Open questions for the domain model

1. Is a run a projection of the event stream (`run.started`, `step.entered`, `step.ended`, `run.waiting`), or a record with its own writer?
2. How does a step select its way out: named results (P5), text conditions, or tool checks (O-1)?
3. Which split kind comes first: choice or parallel (Q-P1)? How does a join know that all lanes are done?
4. Is a child flow a separate run with a parent link (P-G13), or a level inside one run?
5. Is a step definition reusable across workflows, and where does a definition version live (issue #80)?
