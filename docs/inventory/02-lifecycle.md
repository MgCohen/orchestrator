# Sessions and lifecycle

Paths are relative to `session-orchestrator/`. "Real store" is `%LOCALAPPDATA%\orch\store` on 2026-11-30 (read only).

**Summary.** Archive and spawn are limited because the Claude Code app gives its session functions (start, archive, Remote Control) only as model tools in a live app turn. Code cannot call them. So each spawn and each app archive depends on a model call that the app, auto mode or the user can refuse. The store side works; the app side fails often (5 of 7 `orch archive` calls on 2026-11-29/30, section 6.1).

## 1. Purpose

The module gives each session an identity (registry entry), one writer at a time (lease), and one lifecycle state (state machine). It serves the supervisor, the `orch` CLI, the plugin hooks, the parent orchestrator session and the user. It exists because many Claude Code sessions run at the same time, and two writers on one session split its transcript (finding S0, `docs/know-how.md` "Engine limits").

## 2. History

| Date | PR or commit | What changed | Why |
|---|---|---|---|
| 2026-11-16 | `0c768e7`, PR #6 | Stop, resume, archive, worktrees, process tree kill, app import | M3: two code sessions in one repository |
| 2026-11-16 | `ea6fcc4` | `orch enable`: a running session joins the store | Probe tree F4: join with no typed command |
| 2026-11-16 | `46feabf` | Confirm each app import, store the app id | F6: store id is not the app id |
| 2026-11-16 | `4341326` | `orch archive` sends `archive-self` to a live app session | F8: store archive left the sidebar entry |
| 2026-11-17 | `2a2155c`, PR #14 | State machine (`Core/Lifecycle`), `state.json`, fallback agent | B1 design, `docs/lifecycle-design.html` |
| 2026-11-17 | `67bfbee` | Remote Control off before each app archive | F9, probe 2a: app refuses archive with RC on |
| 2026-11-17 | `81d4a4e` | Opening turn `open-in-app`, import before the brief | User wants to follow each child from its start |
| 2026-11-17 | `4d5746a` | Live process stays off the lease in a supervisor turn | Two writers (S0) |
| 2026-11-18 | `1cf4bd3`, PR #39 | Session registry, `session.json`, store version 3 | S1 design, `docs/session-design.html` |
| 2026-11-18 | `0cfb87c` | Set and Archive as adapter methods through a model | Decision S1: app tools exist only for a model |
| 2026-11-18 | `aab527a` | No app archive path with no import | C3-F6: notices with `ORCH_IMPORT=0` |
| 2026-11-18 | `91530d2`, `b9b2a19`, PR #54 | App start (`start_session` + `orch join`); console start | Spike R: R-F8, R-F4 |
| 2026-11-18 | `8f64065` | Stop a console with no lease, fall back to a print turn | R-20, R-F12: trust prompt |
| 2026-11-19 | `cf63f24` | No `cwd` in the app call for the parent folder | R-25, R-F14 |
| 2026-11-23 | `95be2d7`, PR #103 | `spawn_child` is the only spawn path; Workers group | P1-F3: `core:spawn` and own `start_session` failed |
| 2026-11-23 | `9cc3739` | `orch whoami` relinks a new engine session | P1-F11 |
| 2026-11-29 | `bb6a333`, PR #114 | `orch join` writes lease `live` before the brief | O1-2: second writer on an app child |
| 2026-11-29 | `b0b2e4b`, PR #115 | Input age from `lease.since`; supervisor turns in `auto` | O1-1, O1-3 |

Sessions and discussions:

- `C--Dev-playground` sessions, 2026-11-16: D2 stop and archive, the self archive (`docs/plan.md` "D2 result").
- `C--Dev-playground`, 2026-11-16: `docs/session-management.html` options A/B/C. Option A (supervisor first) chosen.
- `C--Dev-playground`, 2026-11-17: B1/B2 design and review of PR #14 (items 1 to 9 in `docs/plan.md`).
- `C--Dev-playground`, 2026-11-18: spike R (R-1 to R-26), Remote Control at the start.
- Root `ab9acae5`, 2026-11-20 (other computer): watch notes W8 to W11 about archive and stop.
- `C--Dev/3d932b76` (root "template review"), 2026-11-29: archives of R1 to R3 fail; root runs `orch resume` to "undo" them.
- `C--Dev/c7e4ec03` (root "vsa-review"), 2026-11-30: `start_session` refused over Remote Control; parent archive path works by hand.
- `C:\Dev\cleanup-review\O1-orch.md`, 2026-11-29: diagnosis of auto mode refusals of `archive_session`.

## 3. Decisions

| Decision | Reason | Source |
|---|---|---|
| Archive refuses open questions and open PRs, unless `--force` | Never archive work that waits for a person | `decisions.md` 2026-11-16 "Archive rules"; `Store/Lifecycle.cs:33` |
| Remove only a clean linked worktree; keep the branch | Never lose work | `decisions.md` 2026-11-16; `Lifecycle.cs:70` |
| Only code runs the state machine; agents write signals | A guess must not move a lease or delete a worktree | `lifecycle-design.html` "Code checks, agents act" |
| Requested transitions (stop, archive) commit on signals | Archive needs agent work in the app | `lifecycle-design.html` "Requested transitions"; `Machine.cs:366` |
| Fallback agent only names a state, starts no action | Same as above | `Supervisor.Lifecycle.cs:322`; `plugin/agents/state-checker.md` |
| Main path, stop and archive do not count for the loop rule | A normal session takes idle→running many times | `decisions.md` 2026-11-17 "B2: loop" |
| Lease carries the claude process id; no pid counts as gone | No engine process API; old plugins write no pid | `decisions.md` 2026-11-17; `lease.ts:6` |
| Stale lease released only when its process is gone | A `-p` turn next to a live process gives two writers | `Machine.cs:281`; `Supervisor.cs:259` |
| One start path, no `start_session` (S1) | F1: app attach only in a user turn | `decisions.md` 2026-11-18 "S1: how does a child start". **Reversed** by R-F8 the same day |
| App parent starts its child with `start_session` + `orch join` | R-F8: only the app gives sidebar and RC at start | `store.md` "A child that the app starts"; PR #54 |
| Parent outside the app: child as console with `--remote-control` | R-F7: RC from turn 1 | `Supervisor.cs:326`; `know-how.md` "Session lifecycle" |
| Import after a short opening turn | App imports only a session with a transcript | `decisions.md` 2026-11-17 "earliest point of the import" |
| Remote Control on by default; off only for `private` | User wants each child on the phone | `lifecycle-design.html` F4; `SessionEntry.cs:57` |
| Set and Archive through a model, confirmed by `Read` | App tools exist only for a model in a live app turn | `decisions.md` 2026-11-18 "S1: Set and Archive" |
| App archive path only for `engine.imported` | C3-F6: no app texts with no import | `decisions.md` 2026-11-18; `StateReader.cs:279` |
| Auto-archive off by default | Parent or user decides; open PRs need a person | `lifecycle-design.html` "Non-goals"; `Policy.cs:44` |
| `spawn_child` is the only spawn path of an orchestrator | `core:spawn` gives no entry, no brief, no archive | `commands.md` "Non-goals"; P1-F3 |
| `orch join` writes lease `live` before the brief | O1-2: supervisor ran a second writer | `SessionCommands.cs:82` |
| Registry is the only writer of `session.json` (except `/orch-enable`) | One writer, versioned save | `SessionRegistry.cs:216`; `decisions.md` 2026-11-18 "S2: /orch-enable" |

## 4. How it works

### Folder tree

```
src/Orchestrator.Core/
  Lifecycle/States.cs        9 states, wait reasons, faults, Snapshot, StateFile, Request
  Lifecycle/Machine.cs       globals, locals, detect checks, Step, requests, loop rule (no IO)
  Leases/LeaseRules.cs       IsLive (15 s window), Times parse/format
  Sessions/SessionEntry.cs   registry entry: code, engine refs, parent, role, work, settings, lifecycle
  Sessions/SessionRegistry.cs Create, Update (optimistic retry), SetPhase, Configure, codes, Chain
  Sessions/SessionSettings.cs tiers behavior/permissions, merge from parent at create
  Policy/Policy.cs           LifecycleTimers, AutoArchive (neighbour, read here)
src/Orchestrator.Store/
  Lifecycle.cs               Stop, Resume, Archive, ArchiveInApp, ArchiveTree, worktree, Enable, Import
  StateReader.cs             builds the Snapshot from store files and app records
  Failures.cs                one failure thread per session and reason
src/Orchestrator.Supervisor/
  Supervisor.Lifecycle.cs    StepStates, Act, Keep, Escalate, notices, fallback, report relay
  Supervisor.cs              Tick, CanRun, StartTurn, opening turn, console start, import (neighbour part)
  Recovery.cs                an interrupted turn after a supervisor restart
  StateChecker.cs            fallback model call with agent state-checker
  Runners.cs                 interfaces and SupervisorOptions (ConsoleStart, ImportWait, FallbackWait)
src/Orchestrator.Cli/Commands/
  SessionCommands.cs         new (--app-start), join, enable, whoami, status, tree
  LifecycleCommands.cs       stop, resume, archive (--tree, --force, --store-only, --wait), open
plugin/hooks/lease.ts        lease write, heartbeat every 3 s, release on session.end or no enabled
plugin/hooks/tools.ts        spawn_child tool (neighbour: tools module)
plugin/agents/state-checker.md read-only fallback agent
templates/notice/render/     archive-self, archive-child, open-in-app, console-start, remote-control-self
```

### Spawn paths (one tool, three engine paths)

```mermaid
flowchart TD
  A[spawn_child in parent] --> B{orch new --app-start}
  B -->|caller in app, not private, not cloud| C[start file + app call text]
  C --> D[parent calls start_session]
  D -->|refused| E[spawn_child inApp false]
  D -->|started| F[child runs orch join]
  F --> G[entry, lease live, brief]
  B -->|else| H[registry entry + brief]
  E --> H
  H --> I{parent imported?}
  I -->|no, child| J[console start, RC on]
  I -->|yes, or root| K[print turn open-in-app, then import]
  K --> L[remote-control-self notice]
```

Sources: `plugin/hooks/tools.ts:168`, `SessionCommands.cs:49` and `:70`, `Supervisor.cs:269` to `:347`, `:459`.

### Archive flow (`orch archive <id>`)

```mermaid
sequenceDiagram
  participant P as Parent or user
  participant O as orch archive
  participant C as Child (live in app)
  participant A as App
  participant S as Supervisor tick
  P->>O: orch archive id
  O->>O: blockers? refuse unless --force
  O->>C: notice archive-self (only if live and imported)
  C->>A: set_remote_control off, archive_session self
  O->>A: poll isArchived, up to --wait (120 s)
  O->>O: phase archived, delete enabled, stop console, remove worktree
  S->>S: request archived, waits for app archived
  S->>P: deadline: archive-child to parent, 10 min: user
```

Sources: `LifecycleCommands.cs:24`, `Store/Lifecycle.cs:43` and `:190`, `Machine.cs:366` and `:415`, `Supervisor.Lifecycle.cs:84` and `:132`.

### States and rules

| State | Detect check (no `state.json`) | Main exits |
|---|---|---|
| `start` | `lifecycle.started` not true, no turn | `first-turn` → running |
| `running` | Supervisor turn, or `status.json` running with fresh beat | `report-done` → done; `turn-end` → idle |
| `idle` | No turn | `input`, `report-done`, `forgotten` |
| `done` | Last report done, no input after it | `input`, `handled` → idle, `auto-archive` (requested) |
| `forgotten` | Idle 15 min, no done/blocked report, no wait reason | `nudge-turn`, `report-done`, `remembered` |
| `stale` | Lease `live`, beat older than 15 s, not hung | `beat-running`, `beat`, `process-gone`, `process-hangs` |
| `not-responding` | Fault: failed-turns, stop-latch, hung-process, input-not-taken, hung-turn, loop | `recovered-running`, `recovered` |
| `stopped` | `lifecycle.phase` stopped | `resume` → idle |
| `archived` | phase archived, or no `enabled`, or app `isArchived` | none (end state) |

Rules (`Machine.cs`):

1. Globals first, in order: archive (1), stop (2), stale (3), fault (4). A global applies only from a state with a higher rank (`Rank`, line 305).
2. Then the locals of the current state, by priority. Two with the same priority: conflict, state stays, fallback agent (line 361).
3. A requested transition (stop, archive, auto-archive) records `requested` with `waitsFor` and a deadline. Commit signals: stop needs phase stopped and no supervisor turn; archive needs no `enabled`, no supervisor turn, and app archived if in app (line 415).
4. **While a request is open, only a stronger global, a cancel, a commit or an escalation can happen** (line 332). Local transitions do not run.
5. Escalation: stop at 30 s tells the parent. Archive at 120 s sends `archive-child` to a live parent; at 10 min the user gets a sidebar message (line 430, `Supervisor.Lifecycle.cs:84`).
6. Loop rule: one counted transition 3 times in 60 min gives `not-responding` with fault `loop`.

Lease rules:

| Holder | Writer | Effect |
|---|---|---|
| `live` | Plugin of an app or console process; `orch join` | Supervisor runs no turn (`CanRun`, `Supervisor.cs:259`), also with an old beat |
| `supervisor` | Plugin in a `claude -p` turn (`ORCH_HOLDER`) | Live plugin may not take the lease or deliver for 120 s (`lease.ts:23`) |
| `none` | Plugin on `session.end` or no `enabled`; supervisor on `process-gone` | Supervisor delivers with a print turn |

Timers (`Policy.cs:26`, same in the real store): stale 15 s, stale process 120 s, forgotten 15 min, input 120 s, hung 30 min, stop 30 s, archive 120 s, archive user 10 min, reminder 60 min, Remote Control 120 s, loop 3 in 60 min. Auto-archive: off, 60 min.

Data:

| File | Writer | Reader |
|---|---|---|
| `sessions/<id>/session.json` | `SessionRegistry`, `/orch-enable` | All |
| `enabled` | `orch enable`, `/orch-enable`, `orch join`, create; deleted by archive | Plugin, `StateReader` |
| `lease.json`, `heartbeat.txt`, `status.json` | Plugin (supervisor writes only `none`) | `StateReader`, `CanRun` |
| `turn.json` | Supervisor | `Recovery`, `lease.ts`, `orch open` |
| `state.json`, `state-check.json`, `forgotten.json` | Supervisor | Supervisor, API, UI |
| App record `local_<id>.json` (`isArchived`) | Claude app | `IProvider.Read` → `StateReader` |

### Contracts

| Direction | Party | Contract |
|---|---|---|
| Calls out | `IProvider` | `OpenCommand`, `AppId`, `Read` (in app, archived), `AppTools`, `AppStartInstruction`, `Ask` (fallback), `Turn` |
| Calls out | Event stream | `session.start/stop/resume/archive/import/state`, `state.conflict`, `lease.release`, notices, `failure` |
| Calls out | Stack and decisions | `OpenDecisions`, `Stacks` for archive blockers and auto-archive |
| Called by | `orch` CLI | `new`, `join`, `enable`, `whoami`, `stop`, `resume`, `archive`, `open` |
| Called by | Supervisor tick | `StepStates`, `StartTurn`, `CanRun`, `Recovery` |
| Called by | Plugin | lease, heartbeat, `meta.update` (appId, remoteControl), `spawn_child` → `orch new` |
| Called by | HTTP API, UI | stop, resume, archive (`Orchestrator.Web`, not verified in detail) |

## 5. Capabilities and expectations

| Capability | Expected behaviour | Proof | Status |
|---|---|---|---|
| Spawn by supervisor (no app parent) | Entry, worktree, console with RC, lease live in seconds | R-22; `ConsoleStartTests` | works |
| Spawn by app parent | `start_session`, `orch join`, RC and sidebar at start | R-18; `AppStartTests`; real store C1 | works only in a user turn |
| Spawn from a Remote Control turn | Fall back to `inApp: false` | `c7e4ec03` 11:27:39 refusal, then fallback | works, but no app child |
| Join (`orch join`) | Lease live before brief; one writer | `Join_takes_the_live_lease_…`; O1-2 | works, live test pending |
| Enable (`orch enable`, `/orch-enable`) | Entry, enabled file, lease live | `EnableTests` (2 tests) | partial: `/orch-enable` sets no `imported` |
| Heartbeat and stale | Stale after 15 s; release only when process gone | `A_stale_lease_whose_process_is_gone…` | works |
| Stop | Cancel turn, kill descendants, no new turn | D2 live test; `LifecycleTests` | works; W11 status stuck, fix not verified |
| Resume | Phase active, inbox at next tick | `A_stop_is_requested_…_hear_stop_and_resume` | works for stopped; broken for archived |
| Archive, store side | Phase, enabled gone, worktree, console kill | `LifecycleTests`, `ConsoleStartTests`, real store | works |
| Archive, app side | Session archives itself in 120 s | real store: 2 of 7 in 2026-11-29/30 | broken in practice |
| Parent archive path | Parent turns RC off, archives child | Probe 2c; `c7e4ec03` 12:45:41 | works, needs parent model turn |
| Archive tree | Children first, then the parent | `ArchiveTree` code | untested |
| Auto-archive | Done child, no PR, no question, after 60 min | `Auto_archive_archives_a_done_child…`; live B2 run | untested live with app |
| Forgotten nudge | One nudge, then one parent notice | `A_forgotten_session_gets_one_nudge…` | works |
| Fallback agent | Names a state, no action | `A_state_file_that_is_not_valid…` | works, rarely used |
| Recovery after restart | Resend or mark sent | `docs/store.md` "Recovery" | works |
| Unarchive | Restore a store-archived session | none | missing |

## 6. Problems

### 6.1 Why archive is limited

Evidence: in roots `3d932b76` and `c7e4ec03` (2026-11-29/30), `orch archive` reported "did not archive itself" for `1de3bbd4`, `5d0bc94d`, `8cdd16e5`, `8e4baf4f` and `e4582dda`. Only `d57638e4` and `0e1995bc` archived themselves.

| # | Cause | Source |
|---|---|---|
| A1 | The app archive is only the model tool `archive_session`. The supervisor and `orch` have no app tool, so code can only post a notice and poll | `decisions.md` 2026-11-18 "Set and Archive"; `Lifecycle.cs:190` |
| A2 | Auto mode refuses `archive_session` ("Destructive or Unwanted Actions"). The first call always gets "a hook changed this call's input" | `O1-orch.md` §1; root `3d932b76` 23:55:13 |
| A3 | The app refuses while Remote Control is on, so RC off comes first. RC off can show a hook prompt | F9, probe 2a; F15 |
| A4 | The app keeps a pinned or open-on-screen session for the user. No tool archives it | P1-F5; `archive-self.md` |
| A5 | A session that is not live cannot archive itself. `ArchiveInApp` skips it; the parent path needs a live parent turn | `Lifecycle.cs:195`; `Supervisor.Lifecycle.cs:132` |
| A6 | A session with no `engine.imported` gets no app path. `/orch-enable` never sets `imported`, so such roots stay in the sidebar | `StateReader.cs:279`; `register.ts:177`; real store O2, O3 |
| A7 | `orch archive` archives the store side after the wait anyway. Store and app disagree | `LifecycleCommands.cs:33` |
| A8 | The archive request then waits for `app archived`. R2 waited from 23:47 to 10:29 the next day | real store `5d0bc94d` events |
| A9 | While the request is open, the machine runs no local transition, so `state.json` shows `running` | `Machine.cs:332`; real store bodies |
| A10 | No unarchive. `orch resume` sets phase active but does not write `enabled`. Real store R1–R3: phase active, no enabled, state archived | `Lifecycle.cs:27`; root `3d932b76` 00:03:32 |
| A11 | Worktree stays if a process holds it or it has changes; an app worktree (`use_worktree`) is never removed | W9; `Lifecycle.cs:76`; `SessionCommands.cs:79` |
| A12 | Cloud sessions: `archive_session` gives "not found" | R83-2 |
| A13 | `orch archive` blocks the caller up to 120 s for each session (sleep poll) | `Lifecycle.cs:200` |

### 6.2 Why spawn is limited

| # | Cause | Source |
|---|---|---|
| S1 | `start_session` works only in a turn that the user typed in the desktop app. A Remote Control turn is refused | R-F14, R-23; `c7e4ec03` 11:27:39 |
| S2 | In a turn that the app continued by itself, `start_session` accepts no other folder | R-25, R-26 |
| S3 | `cwd` must be in Windows spelling | R-17 |
| S4 | App path: no store entry until the child runs `orch join`. A child that skips the command is lost to the store | `store.md` "A child that the app starts" |
| S5 | App path: the app id is not the engine id (`local_52b781de` vs `0e1995bc`) | R-18; `SessionCommands.cs:81` |
| S6 | Supervisor path: no CLI flag imports with RC on. RC needs a model call, a 120 s wait, then a parent call | R-F1, R-F4; `Supervisor.Lifecycle.cs:165` |
| S7 | Supervisor path: an import takes the app focus; N children take it N times | F14; W10 |
| S8 | Console path: a folder that is not trusted waits at the trust prompt; fallback is a headless print turn | R-20, R-F12; `Supervisor.cs:441` |
| S9 | Console path is chosen by `parent.engine.imported`, not by "parent in app". An `/orch-enable` root in the app gets console children | `Supervisor.cs:330`; real store O3 children |
| S10 | No parent link in the app sidebar for supervisor children. Only the app sets it | F3, request #106214 |
| S11 | Only an enabled session with the plugin can call `spawn_child`. An old session needs `orch new --parent` | `commands.md` "Session types" |
| S12 | Supervisor turns ran in mode `default` with no prompt window, so calls failed silently | O1-1; PR #115 |
| S13 | `MaxRuns` limits parallel supervisor turns | `Supervisor.cs:79` |

### 6.3 Other problems

| Problem | Effect on the user | Cause | Workaround | Source |
|---|---|---|---|---|
| Two writers | Split transcript, lost brief | Supervisor turn beside a live process | Lease live in `orch join`; process check | S0, O1-2 |
| Stopped turn keeps `running` and lease `supervisor` | `orch open` refuses | `session.end` does not run after kill | Edit files by hand | W11; fix not verified |
| Plugin loss after host move | No delivery, done report lost | `session.start` not fired | `orch whoami`, re-enable | W3, W4, P1-F11 |
| Idle app process ends after ~3 h 45 min | Session needs a print turn | App limit | Supervisor resumes with `-p` | S11 in `lifecycle-design.html` |
| Stop latch | Every delivery refused | Engine refuses submit after Stop | A person types in the session | `know-how.md` "Engine limits" |
| Phase and `enabled` and state can disagree | Wrong tree status | Three sources of "archived" | None | `Machine.cs:252`; A10 |
| Supervisor as a session task stops on host move | All sessions stop | Process ownership | Run as own process | W4 |

## 7. Keep or change

Keep:

- The pure state machine with snapshot guards and a unit test for each guard. Reason: 23 machine tests prove each path with no IO.
- Requested transitions with commit signals and escalation. Reason: an archive needs external agents; the state must not lie.
- One writer per session through the lease, with the process id and the 15 s rule. Reason: S0 is the worst failure.
- The lease before the brief in each join. Reason: O1-2.
- Archive blockers (open questions, open PRs) and the clean-worktree rule. Reason: no lost work.
- The registry as the only writer of the entry, with optimistic retry. Reason: no lost updates.
- Settings copied from the parent at create. Reason: a child keeps its rules when the parent changes.
- The fallback agent that only names a state. Reason: a guess starts no action.
- Codes (`O1 C2`) and the app title `[code] title`. Reason: the user finds each session.

Change or drop:

- One "archived" fact. Drop the three sources (phase, `enabled`, app record); make the phase the source and derive the rest. Reason: A10, 6.3.
- Add unarchive as a real transition. Reason: A10; the app has `unarchive_session`.
- Split the store archive and the app archive into two visible results. Report "store archived, app pending" as a state, not as `running`. Reason: A7 to A9.
- Let local transitions run while an archive request is open, or show the request as its own state. Reason: A9.
- Model "in the app" as a provider fact (`Read`), not as `engine.imported`. Reason: A6, S9.
- Make app actions (archive, RC, group) a queue of provider jobs with a result (`done`, `waiting`, `failed`) and a retry owner. Reason: A1, A2, decision S1.
- Make the archive call asynchronous. Reason: A13.
- Treat auto mode and permission rules as a setup check (`orch doctor`), not as a runtime surprise. Reason: A2, S12.
- Drop the console path, or choose it by a provider fact. Reason: S8, S9; it adds a third spawn path.

Open questions:

1. Is the app session a part of the domain (an "engine view" with its own state), or only a side effect of the provider?
2. Must a store archive wait for the app archive, or are they two independent states?
3. Which party owns an app action when no model is live: the parent, the user, or a provider queue?
4. Is the "archived" state final, or is unarchive a normal transition?
5. Can spawn have one path when the app permits `start_session` only in a user turn (S1)?
