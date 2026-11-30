# Plugin, skills and agents

## 1. Purpose

The `orch` plugin is the Claude Code side of the orchestrator. It runs inside each live session (desktop app, Remote Control, `claude -p` supervisor turn). It gives that session the store link (lease, heartbeat, mirror, inbox delivery), the eight `mcp__orch__*` tools, the six `orch:` skills and the four `orch:` agents.
It exists because only a hook module inside the engine can push a prompt into a running session, see each transcript row, and register tools. The C# supervisor cannot do these things from outside.

## 2. History

| Date | PR or commit | What changed | Why |
|---|---|---|---|
| 2026-11-16 | `7d16f4b`, `69639e7` (mod `mod/orch`, before PR numbers) | First mod: inbox files, mirror rows, events with subject and body file | Spike S-series: prove push into a live app session |
| 2026-11-16 | `8126d3d` | Thin plugin `plugin/`: tool schemas from templates, skills, agents (M2) | Auto mode could not evaluate edits of `mod/orch/hooks/register.ts`, so fixes moved to a new plugin (`decisions.md:26`) |
| 2026-11-16 | `63aad31` | Hook denies `gh pr merge`; `orch merge` refuses unapproved defaults | User review: enforce the merge rule in code (`decisions.md:66`) |
| 2026-11-16 | `ea6fcc4`, `c7fc0eb` | `/orch-enable` command and `orch enable` from the shell | A session joins the orchestrator after its start |
| 2026-11-16 | `2f1b4fb` (PR #17) | Old `mod/orch` deleted | No session loads it (`decisions.md:65,70`) |
| 2026-11-17 | `9bc4d6b` (PR #82) | All communication moves to the Stream API (envelopes, ack, `orch watch`) | One event stream for the supervisor, the UI and the plugin |
| 2026-11-17 | `4d5746a` (PR #14) | Live process stays off the lease during a supervisor turn | Review item 1: brief delivered two times, two writers (S0) |
| 2026-11-17 | `1c5d85a` (PR #14) | Plugin posts `meta.update`; only the supervisor writes the registry | Review item 2: the parent plugin wrote the child entry |
| 2026-11-17 | `d81ba6e` (PR #27) | Chat answer only with the `answer:` prefix | W5: a new question in the chat closed an open decision |
| 2026-11-18 | `3321463` (PR #33) | Store IO only in `backend.ts` (H3); FNV-1a version rule same as C# | Swappable store; one write rule on both sides |
| 2026-11-18 | `5c91887` (PR #40) | Plugin inactive with `ORCH_URL` (H5, C0-2) | A store folder in a cloud VM is not the store |
| 2026-11-18 | `91530d2` (PR #45) | `spawn_child` default `--app-start`: parent starts the child in the app | R-F8: only `start_session` gives sidebar and Remote Control at once |
| 2026-11-23 | PR #103 (`a3572db`, `95be2d7`, `f0b1819`, `43b91e1`, `9cc3739`) | Marketplace copy, `orch home`, `publish-plugin.ps1`, `spawn_child` only spawn path, alias by `orch whoami`, root check | P1-F1..F12: hard-coded home path, `core:spawn` failures, new engine id, root `CronCreate` |
| 2026-11-23 | `9769f46` (PR #112) | `author` in `plugin.json`, version 0.3.1 | claude.ai did not list `orch` 0.3.0 (P1-F13, `know-how.md:26`) |
| 2026-11-25 | `c477bd8` | Plugin inactive with a `notion:` store root | N1-3: hooks have no Notion backend |
| 2026-11-29 | `bb6a333` (PR #114) | Activation inside an open turn (`orch join`, `orch enable`) keeps `idle=false` | O1-2: the brief arrived inside a running turn |
| 2026-11-29 | `b0b2e4b` (PR #115) | `refusal.ts`, one prompt per envelope, worker asks on refusal, version 0.3.3 | O1-1: silent children; O1-4: joined batches |

Sessions and discussions:

- Old computer, not here: M2 tests (sessions `19d1b782`, `99961e91`, `5bec7d79`), live probe `plugin-probe`, root `ab9acae5` (W1..W11, P1 audit). Source: `docs/plan.md:313-330, 531-631, 2612-2640`.
- `C--Dev-playground--claude-worktrees-notion-like-storage-api-744294/d84f678b-*.jsonl` (2026-11-29): O1 fixes and plugin publish. Content details not verified.
- `C--Dev-vsa-template-wt-orch-2b788237/2b788237-*.jsonl` (2026-11-30): a real child ran `gh pr merge 456`; the hook denied it with the `MERGE_IN_ORCH` text. Proof that the deny works.
- `C--Dev-vsa-*-wt-orch-*` (5 folders, 2026-11-30): children that used `spawn_child`, `ask_user` and the worker agent with the refusal rule of O1-1.
- PR #103 body: the P1 audit; most lifecycle failures came from `core:spawn` or a free `start_session` call.
- PR #115 body: O1 diagnosis in `C:\Dev\cleanup-review\O1-orch.md` (outside the repo, not read).

## 3. Decisions

| Decision | Reason | Source |
|---|---|---|
| Hooks stay in TypeScript; all else in C# | The engine runs only TS hook modules | `AGENTS.md` Stack |
| One hook module entry `register.ts`; other modules by relative import | Spike: relative `.ts` import works, modules share state | `hooks.json`, `decisions.md:27` |
| A tool input schema is the template `schema.json` | One schema for tool, C# check and UI card | `tools.ts:14-18`, `plan.md:68` |
| `spawn_child` runs `orch new`; brief rules stay in C# | "For other rules, the plugin calls orch" | `decisions.md:29`, `tools.ts:167-194` |
| `/orch-enable` is a registered command, not a Markdown command | A Markdown command cannot write the `enabled` file | `decisions.md:33` |
| Plugin writes `session.json` only in `/orch-enable`; else `meta.update` | Single writer of the registry (review PR #14 item 2) | `register.ts:43-47, 174-199` |
| Live process does not take the lease while a supervisor turn runs (grace 120 s) | Two writers split the transcript (S0) | `lease.ts:20-38` |
| Lease carries `pid` and `started` from `orch process` | Supervisor releases a stale lease only when the process is gone | `lease.ts:4-18`, `decisions.md:74-75` |
| Only `backend.ts` has store IO; a test enforces it | Swappable store (H1, H3) | `backend.test.ts:32` |
| Version = 64-bit FNV-1a of the text, same as C# `Versions.Of` | Optimistic writes on both sides | `backend.ts:38-48` |
| Plugin posts no `answer` and no `review` | Reply-type and first-answer checks stay in C# | `stream.ts:52-57` (R3) |
| Inactive with `ORCH_URL` or `notion:` store | No local store folder; hooks have a 10 s budget, so no Notion calls | `register.ts:79-90`, `decisions.md:218` |
| Inactive with another store version (now 3) | A store of another version has another contract | `register.ts:71-77` (R7) |
| Chat answer needs `answer:` prefix and one open question | W5: a chat question closed a decision. W2: reminder blocks went into the answer | `tools.ts:223-250` |
| Deny `AskUserQuestion` everywhere; describe it as "Do not use" and deferred | User rule: no click questions, answers in free text or voice | `register.ts:52-58, 296-298` |
| Deny `gh pr merge` in enabled sessions; use `orch merge` | Merge of PRs with unapproved default decisions | `register.ts:54-56, 293-294`, `decisions.md:66` |
| `spawn_child` is the only spawn path; `inApp:false` in Remote Control | P1-F3 audit | PR #103, `orch-brief` |
| Default `inApp: true` (`--app-start`): parent makes the `start_session` call | R-F8: sidebar plus Remote Control from the start | `tools.ts:93-96, 180, 196-205` |
| Root check every 5 min in the hook, no `CronCreate` | P1-F12 | `check.ts` |
| Home lookup: `ORCH_HOME`, `orch home`, plugin folder; publish copies `templates/` | P1-F2, P1-F8 | `state.ts:53-64`, `register.ts:126-143` |
| One prompt per envelope (was: one joined turn) | O1-4: joined batch confused the root | `deliver.ts:85-96` |
| Refused tool call: post `blocked` trace, worker asks with `ask_user` | O1-1: silent children | `refusal.ts`, `worker.md` step 7 |
| Plugin delivered via account marketplace `mgcohen`; no `CLAUDE_CODE_PLUGIN_DIRS` together | Two copies register each tool two times | `AGENTS.md` Load the plugin, P1-F6 |
| REVERSED: `CLAUDE_CODE_PLUGIN_DIRS` in user settings points to `plugin/` | Was the M2 load path; replaced by the marketplace | `decisions.md:31`, P1-F13 |
| REVERSED: inbox files `inbox/<seq>.txt` drained by the mod | Replaced by the Stream API and `orch watch` | `mod/orch-spike/hooks/register.ts`, PR #82 |
| REVERSED: `blocked.json` written by the deliverer | No reader; the newest `blocked` envelope is the state | `plan.md:740, 916` |
| REVERSED: `answerFromChat` took each composer prompt as the answer | W5 | PR #27 |
| REVERSED: tool name `decision` field of `answer` | C2 rename to `question`; old field kept valid | `tools.ts:75-78, 207-209` |

## 4. How it works

### Folder tree

```
plugin/
├─ .claude-plugin/plugin.json   name orch, version 0.3.3, author; engine writes types/ here (git-ignored)
├─ tsconfig.json                extends .claude-plugin/types/tsconfig.json (needs one engine load first)
├─ hooks/
│  ├─ hooks.json                { "modules": ["./register.ts"] }
│  ├─ register.ts               all on(...) hooks: activation, /orch-enable, turn status, mirror, nudge, tools, denies
│  ├─ tools.ts                  registers 8 tools from templates; tool handlers; chat answer parse
│  ├─ deliver.ts                orch watch child process; deliver envelopes with no ack as prompts
│  ├─ lease.ts                  lease.json, heartbeat beat, supervisor-turn guard, process id
│  ├─ stream.ts                 post, ack, subject rule, kind check (TS binding of the Stream API)
│  ├─ events.ts                 session.input / session.output / session.tool traces
│  ├─ check.ts                  recurring root check (5 min)
│  ├─ refusal.ts                engine refusal text -> blocked trace
│  ├─ backend.ts                ONLY store IO: paths, create, versioned replace, templates, log
│  ├─ state.ts                  shared module state S, constants, orch runner, home lookup
│  └─ test/*.test.ts            31 node tests (node --test plugin/hooks/test/)
├─ skills/orch-{ask,brief,messages,reply,report,stack}/SKILL.md
└─ agents/{worker,orchestrator,docs-checker,state-checker}.md
mod/orch-spike/                 frozen first spike: hard-coded old-computer path, file inbox, mcp__orch-spike__ask_user
tools/publish-plugin.ps1        copy plugin/ + templates/ to MgCohen/claude-plugins plugins/orch, open PR
```

### Flow

```mermaid
sequenceDiagram
  participant E as Claude Code engine
  participant P as plugin hooks
  participant O as orch CLI
  participant St as store folder
  participant Sup as supervisor
  E->>P: session.start / turn.start / tool-result
  P->>St: exists sessions/<id>/enabled ?
  P->>O: orch process, orch home, orch whoami
  P->>St: lease.json, heartbeat.txt, status.json
  P->>E: tool.register (8 tools from templates)
  P->>O: spawn: orch watch --to session:<id>
  Sup->>St: envelope to session:<id>
  O-->>P: JSON line (new envelope)
  P->>O: orch watch --list (when idle)
  P->>E: prompt.submit (one per envelope)
  P->>St: ack envelope
  E->>P: tool.call mcp__orch__report
  P->>St: body + envelope (report, needs ack)
```

### State and rules

Module state `S` (`state.ts:5-39`) is in memory only. A mod reload starts it over (`know-how.md:13`).

| Field | Meaning |
|---|---|
| `dir`, `id`, `alias` | Session folder and store id. `alias` from `ORCH_SESSION_ID` or `orch whoami` (P1-F11) |
| `holder` | `live` (app process) or `supervisor` (`ORCH_HOLDER`) |
| `idle`, `busy`, `wanted` | Turn open; delivery in flight; envelopes may wait |
| `dropped` | Last `prompt.submit` drop reason (stop latch) |
| `handled`, `shown` | Envelope ids acked; question ids shown by the root |
| `root` | `role == orchestrator` and no parent: gets the 5 min check |

Activation (`register.ts:92-124`):

1. Gate: no `ORCH_URL`, no `notion:` store, `version.json` is 3 or absent.
2. Gate: file `<store>/sessions/<id>/enabled` exists. Triggers: `session.start`, `turn.start`, a `tool-result` row (after `orch enable` or `orch join`), `/orch-enable`.
3. Write heartbeat, find process, take the lease unless a supervisor turn runs.
4. If holder is `live`, post `meta.update appId` from `CLAUDE_CODE_HOST_SESSION_ID` (P1-F10).
5. Register tools (home fallback chain), start `orch watch` (live only), start timers: beat 3 s, tick 3 s, root check 300 s.

Hook table (`register.ts:204-299`):

| Hook | Action |
|---|---|
| `session.start` | Activate if enabled; register `/orch-enable` |
| `command.run orch-enable` | Write or retitle `session.json` (versioned), write `enabled`, activate |
| `turn.start` / `turn.complete` (main agent only) | `status.json` running/idle; on complete, deliver |
| `session.append` | Mirror rows `mirror/<ms>-<uuid>.json` + traces; refusal check; `answer:` chat parse |
| `session.receive` | Consume `[orch nudge]` text; deliver |
| `tool.call set_remote_control` | Post `meta.update remoteControl` for self or child |
| `session.end` | Release lease to `none` |
| `tool.call mcp__orch__*` | Tool handlers, each with a `.catch` fallback text for the model |
| `tool.call Bash/PowerShell` | Deny when command matches `/\bgh\s+pr\s+merge\b/` and session enabled |
| `tool.describe` / `tool.call AskUserQuestion` | Deferred, "Do not use"; always deny |

Lease rules (`lease.ts`): `beat` releases the lease to `none` when `enabled` is gone (archive). It takes back a `none` lease. It only logs a conflict with another holder. `mayDeliver` needs `lease.holder == S.holder` and no supervisor turn.

Delivery rules (`deliver.ts:144-182`): only `live`, idle, not busy, phase `active`, `mayDeliver`. It lists envelopes with no ack through `orch watch --list`, submits one prompt each, and acks each. On a drop it posts `blocked` once and retries on each tick.

Post rules (`stream.ts:274-292`): body file first, then the envelope (commit point), both create-only. Id `<ms>-<8 hex>-<holder>`. Subject: first sentence, max 80 chars (same rule as C# `Subjects.Of`). Check: known kind, required and `dependentRequired` fields, `from` and `to` classes from `meta.json`.

Data read and written:

| Path under the store | R/W | By |
|---|---|---|
| `version.json`, `policy.json` | R | activation, `ask_user` risk enum |
| `sessions/<id>/enabled` | R/W | gate; written by `/orch-enable` |
| `sessions/<id>/session.json` | R; W only in `/orch-enable` | role, parent, stream, lifecycle phase |
| `sessions/<id>/lease.json`, `heartbeat.txt`, `status.json`, `last-output.json` | W | lease, beat, turn hooks, output trace |
| `sessions/<id>/turn.json` | R | supervisor-turn guard, sender of input |
| `sessions/<id>/mirror/*.json`, `log-<holder>.txt` | W | mirror, log (trim at 200 000 chars) |
| `events/<day>/<id>.json`, `bodies/<day>/<id>.json` | W | each post |
| `templates/<kind>/{schema,meta}.json` (store first, then home) | R | tool schemas, kind check |

### The eight tools (`tools.ts`)

| Tool | Input | Handler | Result to the model |
|---|---|---|---|
| `ask_user` | question template + `risk` enum from policy; `waitSeconds` 0..580 | Post `question` (thread = tool_use_id, needs `answer`). If wait > 0: `orch watch --kind answer --thread <id> --once` | `PENDING: ...` with reply instructions, or the answer text |
| `plan` | plan template | Post `plan` (needs `review`) | `PENDING`, verdict comes as "Review of plan <id>" |
| `report` | report template | If `done`: `orch decisions --session` must say "No open"; else refuse with `EARLY_DONE`. Post `report`, needs `ack` for done/blocked | `Recorded.` |
| `update` | update template | Post `update` | `Recorded.` |
| `send` | message template + `to` | `parent` resolves from entry. Full id or `user`: post + peer nudge. Short id: `orch post message` | `Sent to ...` |
| `answer` | `question` (or old `decision`), `text` | `orch answer <id> <text> --via session:<self>` | CLI text |
| `questions` | none | `orch decisions` | CLI text |
| `spawn_child` | brief template minus `parent`, `allowDefaults`; plus `inApp` | `orch new ... --parent <self> --created-by spawn_child [--app-start]` | App path: the `start_session` call text after `app-start <file>`. Else "Started child" |

### Skills and agents: what they tell the model

| Item | Main content |
|---|---|
| `orch-ask` | When to ask (docs first; decide if easy to undo; ask with default for design; strict risk for irreversible). Field table. After PENDING: write the question, tell "start the answer with `answer:`", end the turn |
| `orch-brief` | Brief field table. Spawn path table by turn kind (app, Remote Control, refused, supervisor). Archive steps. One task per child; task ids like `C2`; end the turn after spawn |
| `orch-messages` | Type to tool map (question, plan, report, update, message, brief, answer). Fixed message prefixes |
| `orch-reply` | Fixed Markdown formats: status block (Waits for you / Working / Done / Blocked with emoji), short status, question. How to relay user answers with `answer` |
| `orch-report` | update vs report states; field limits (300/200 chars, 12 items); no decision ids; done only when `doneWhen` passes; one report per state change; refusal -> ask first |
| `orch-stack` | Git steps of a default decision (`orch decision start/pr/ready`) and of each review verdict (`orch stack rebase/close`); never `gh pr merge` |
| `worker` agent | Load skills; commit each step; ask, update, report; refusal -> `ask_user` with exact call; obey Remote Control and archive notices; workflow steps |
| `orchestrator` agent | Split, spawn, relay child questions verbatim, review PR diff, `orch merge` if the brief allows, `orch archive`, report done; workflow runs |
| `docs-checker` agent | Read-only; JSON `{answered, answer, source}` |
| `state-checker` agent | Read-only; pick one of 9 lifecycle states; JSON `{state, reason}`. Used by the supervisor only as a fallback |

### Publish and load

1. Increase `version` in `plugin/.claude-plugin/plugin.json`.
2. Run `tools/publish-plugin.ps1`. It clones `MgCohen/claude-plugins`, resets to `main`, robocopies `plugin/` (without `types`, `test`, `node_modules`, `*.log`) and `templates/` into `plugins/orch`.
3. The script adds the catalog entry and a README row once. It refuses a same-version change, then pushes branch `orch-<version>` and opens a PR.
4. Merge the PR. claude.ai account sync reaches sessions only when Claude Code starts (`know-how.md:25`).
5. Development: `claude --plugin-dir plugin/`, or `ORCH_PLUGIN_DIR` for a test supervisor (`--setting-sources project,local --permission-mode auto`).

### Contracts with other modules

| Direction | Contract |
|---|---|
| Plugin -> `orch` CLI | `process`, `home`, `whoami`, `watch` (push, `--list`, `--once`), `decisions`, `new`, `answer`, `chat-answer`, `post message`. Runs with no shell; 60 s default timeout |
| Plugin -> store | Files above; contract `docs/store.md`, version 3 |
| Plugin -> templates | `schema.json`, `meta.json` (purpose, from, to) |
| Supervisor -> plugin | `ORCH_HOLDER=supervisor`, `ORCH_SESSION_ID`, `ORCH_STORE`, `ORCH_HOME`, `--agent orch:<name>`; `turn.json`; registry `lifecycle.phase` |
| Supervisor -> agents | `docs-checker`, `state-checker` model calls |
| Peer sessions | `$.session.send` nudge text `[orch nudge] look at the stream` |
| App tools | `start_session` call text comes from `orch new --app-start` output, made by the model |

## 5. Capabilities and expectations

| Capability | Expected behaviour | Proof | Status |
|---|---|---|---|
| Store IO only in backend | No `$.fs` or `fs` in other modules | `backend.test.ts` "only backend.ts has store IO" | works |
| Create rule | Second create of an id fails | `backend.test.ts` "a second create of an envelope id fails" | works |
| Version rule | FNV-1a equal to C# values | `backend.test.ts` "the version is the FNV-1a hash" | works |
| Template layers | Store root first, then home | `backend.test.ts` "a template reads from the store templates root first" | works |
| Stream id in envelope | From the registry entry | `backend.test.ts` last test | works |
| Remote store mode | No activation with `ORCH_URL` or `notion:` | `store-api-mode.test.ts` (3 tests) | works |
| Chat answer | Only `answer:` prefix, composer origin, reminders stripped | `chat-answer.test.ts` (5 tests) | works |
| Early done refused | `done` refused while a question is open | `report-done.test.ts` | works |
| Root check | Question lines parsed; prompt names template | `root-check.test.ts` | works |
| Spawn app path | Default `--app-start`; `inApp:false` leaves it to the supervisor | `spawn-child.test.ts` (4 tests) | works |
| Refusal trace | Engine refusal texts become `blocked` | `refusal.test.ts` (4 tests); live check not done (PR #115) | partial |
| `gh pr merge` deny | Deny in enabled sessions | transcript `2b788237` (2026-11-30) | works |
| `AskUserQuestion` deny | Deny, model writes question in text | Settings history; hook code | works (no unit test) |
| Live delivery | Idle app session gets envelope in about 2 s | `plan.md:538` | works |
| Stop latch | Retry every tick; `blocked` once | `know-how.md:12`; no unit test | untested in tests |
| Lease guard | No live delivery while a supervisor turn runs | review item 1 fix; no TS test of `mayTakeLease` | partial |
| Alias after new engine id | `orch whoami` finds the store id | P1-F11 fix; no TS test | partial |
| Hot reload | Skills reach an old session; tools do not | `know-how.md:28` | broken (engine limit) |
| Cloud worker | Hooks do not load in `claude -p` in the VM | G-0.2 (`plan.md:1692`) | broken (engine limit); off by design |
| Mod reload | State restarts from the store | `know-how.md:13`; `S.handled` is lost | partial |

## 6. Problems

| Problem | Effect on the user | Cause | Workaround today | Source |
|---|---|---|---|---|
| Hook budget about 10 s | A long check in a hook fails | Engine limit on `tool.call` hooks | Wait inside `$.process.run` (max 600 s); `ask_user` caps at 580 s | `know-how.md:9-10`, `state.ts:2` |
| Stop latch | After Stop, no envelope reaches the session until the user types | Engine refuses plugin submits | `blocked` trace; retry each tick | `know-how.md:12`, `deliver.ts:125-140` |
| Hot reload gives no tools | Old session has skills but no `mcp__orch__*` | Engine registers tools at activation only | Use the CLI | `know-how.md:28`, W1 |
| Sync only at start | New plugin version needs a new session | Account sync timing | Start a new session, `/reload-plugins` | P1-F13 |
| claude.ai did not list 0.3.0 | Plugin invisible on web | Not verified (author field or hooks module) | 0.3.1 adds `author` | `know-how.md:26` |
| Two plugin copies | Each tool registers two times | `CLAUDE_CODE_PLUGIN_DIRS` plus marketplace | `orch doctor` wants one `orch@` | P1-F6, P1-F14 |
| Hooks absent in cloud VM and Notion store | No push, lease, heartbeat (N1-3) | Engine rollout; no Notion backend in 10 s budget | Notice `cloud-worker` with `orch post` calls | G-0.2, N1-3 |
| Process killed by `orch stop` | `status.json` stays `running`, lease stays `supervisor` | `session.end` never runs | Supervisor stop path (W11, fix in C#, not verified) | `plan.md:631` |
| Host move of the app | Plugin can stop (W3) or restart (W4) | App moves engine host; `session.start` not always | Beat restarts watch; supervisor sets lease `none` after 15 s | `plan.md:623-624` |
| New engine session id | Plugin does not activate | App gives a new id | Alias by `ORCH_SESSION_ID` / `orch whoami` | P1-F11 |
| Remote Control turn refuses `start_session` | Child does not start | App rule | Model must pick `inApp:false` | `orch-brief`, `commands.md` Retry rules |
| Refusal detection by English text | A new engine text is not seen | Regex on result text | Worker prompt also lists the texts | `refusal.ts:7` |
| `AskUserQuestion` denied in all sessions with the plugin | Also in sessions that are not enabled | `register.ts:298` denies always (text differs) | None needed for this user; a design choice | `register.ts:296-298` |
| `S` lost on mod reload | `S.handled`, `S.shown` empty; the root can show a question again | In-memory state | Stream ack list is the truth for delivery | `know-how.md:13` |
| `tsc` TS2589 on `mcp__` tool names; `tsconfig` needs engine types | Type check fails | Type checker limit | Ignore; load once | `know-how.md:31-32` |
| Stale texts | Model and readers get wrong facts | Docs not updated | None | `state-checker.md` says `control.json` (now `lifecycle.phase`, `backend.ts:229`); `commands.md:58` says "as one turn" (now one prompt each); `plugin.json` description names 4 tools of 8 |
| `mod/orch-spike` dead code | None, but confusing | Frozen spike with old-computer path | Ignore | `mod/orch-spike/hooks/register.ts:3` |

## 7. Keep or change

Keep:

- One store-IO module behind a port, with an architecture test. It made the H5 and Notion switches small.
- Tool input schema = template schema; tool description = template `purpose`. One source for tool, check and card.
- Create-only envelope with body first, envelope as commit point, and one shared version hash with C#.
- Single writer of the registry: the plugin posts `meta.update`, it does not write the entry.
- The lease with holder, `pid`, `started`, and the supervisor-turn guard. Two writers break a session (S0).
- Deliver only when idle, one prompt per envelope, ack each, retry on drop.
- Code guards for user rules: deny `AskUserQuestion`, deny `gh pr merge`, refuse early `done`. Code is reliable; prompts are not.
- Chat answer only with a prefix and one open question (W5).
- Each tool handler has a fallback text that tells the model the next step.
- A plugin that stays inert unless the session is enabled, and with a store of another version.

Change or drop:

- Move prompt logic into code where the rule is mechanical:
  - `orch-reply` status block: the supervisor can render it from the store (questions, children, defaults) as a template.
  - `orch-stack` git steps per verdict: one `orch decision apply <verdict>` command can do them.
  - `orch-brief` spawn path table: the plugin can see the turn origin (not verified that the engine gives it) and pick `inApp` itself, and retry with `inApp:false` on a refusal.
  - `orch-report` rules "done only when doneWhen passes", "one report per state change", "last report wins": the hook can check repeats and the supervisor can check `doneWhen`.
  - `orchestrator` review and merge sequence: a workflow definition, not agent prose (open question in `plan.md:472`).
  - Archive steps and app-tool retry rules (`commands.md`): notice handling in code where the app allows it.
  - `worker` refusal rule: the hook already sees the refusal; it can post the question itself.
- Drop the double source of English refusal strings (regex and worker prompt). Keep one list.
- Drop `mod/orch-spike/` and the old field `decision` of `answer` in the new repository.
- Replace in-memory `S.handled` and `S.shown` with store state, so a reload loses nothing.
- Give each kind of session its own skill set; today all sessions load all of `plugin/` (`plan.md:474`).
- Fix stale texts (`state-checker` `control.json`, `commands.md` delivery, `plugin.json` description).
- Do not deny `AskUserQuestion` in sessions that are not enabled, or make it a user setting.

Open questions for the domain model:

1. Is the plugin an adapter of one provider (`IProvider` for Claude Code) only, with all rules in C#? Or does it keep checks (early done, kind check) that duplicate C#?
2. Which state is the truth for "idle": the plugin `status.json`, the lease, or the supervisor turn record?
3. Should a session question, plan and report be one "request" entity with a `needs` field, or separate types as today?
4. How does a remote session (cloud, Notion store) get push, lease and heartbeat without hooks?
5. Which rules of the skills and agents become workflow definitions, and which stay as model guidance?
