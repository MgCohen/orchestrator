# Providers and app integration

## 1. Purpose

The module is the one boundary between the orchestrator and a session engine: Claude Code CLI, the Claude desktop app and cloud sessions. It gives the supervisor, the `orch` CLI and the store one interface (`IProvider`) for a turn, a model call, an app fact, an app start instruction and the setup checks. It exists so that only one folder (`Providers/ClaudeCode/`) knows the executable, the flags, the app tools, the app files and the `CLAUDE_CODE_*` variables, and so that a second engine can come later.

## 2. History

| Date | PR or commit | What changed | Why |
|---|---|---|---|
| 2026-11-16 | `a2bab3c` | .NET port: `Supervisor/ClaudeRunner.cs` runs `claude -p --output-format stream-json`, `--setting-sources user` | Keep the behavior of the TypeScript SDK runner (`docs/decisions.md:9`) |
| 2026-11-16 | `a2bab3c`, decisions row 30 | Test supervisor with `ORCH_PLUGIN_DIR`: `--setting-sources project,local --permission-mode auto --plugin-dir` | Tests must not change the user settings. Auto mode refused `bypassPermissions` |
| 2026-11-17 | decisions row 122 | Design `IEngineAdapter` (create, attach, open, turn, read, set, archive) | User: other providers and models can come later |
| 2026-11-18 | `ea1f53e` (PR #35, merged in #53) | P0: `IProvider`, `ProviderFactory`, `Providers/ClaudeCode`, `Processes/` move. `ProviderBoundaryTests` | Replace `IEngineAdapter` with vertical slices and one boundary (`docs/decisions.md:130`) |
| 2026-11-18 | `663a4e8` | G-3: cloud children through `IProvider.Turn` with `Where = cloud` | Cloud plan Q6a: cloud workers, supervisor on this PC |
| 2026-11-18 | `1f71676` | G-4: `Cloud/setup.sh`, `Cloud/environment.env`; cloud start is `claude --cloud`, not `-p` | `claude -p --cloud` refuses ("cannot be combined with --print") |
| 2026-11-18 | `99e8e42` | C3-F5: `ProviderOptions.OrchDir` first on `PATH` of each turn | The plugin calls `orch` by name; the installed tool was older |
| 2026-11-18 | `b1d206f` | `FakeProvider`, `ORCH_PROVIDER=fake`, `ORCH_FAKE` | Demos and tests with no model (stream D, L) |
| 2026-11-18 | `91530d2` (PR #54) | R-F8: `CallerInApp`, `AppStartInstruction`, `AppStartFile`, `orch join` | Only `start_session` gives sidebar and Remote Control from the start |
| 2026-11-18 | `423ebc9` | R-17 to R-19: Windows folder form, `CallerAppId` from `CLAUDE_CODE_HOST_SESSION_ID`, explicit `permission_mode` | The app refused `C:/`; CLI id differs from app id |
| 2026-11-18 | `b9b2a19` | Console start: `ConsoleArguments`, `Claude.Console`, `ParentVariables` | R-F4, R-F7: a child of a parent outside the app needs Remote Control |
| 2026-11-19 | `cf63f24` | No `cwd` in the app call for a child in the folder of the parent | R-23 to R-26: the app refuses an explicit folder in a turn that it continued by itself |
| 2026-11-23 | `95be2d7` (PR #103) | `spawn_child` is the only spawn path; retry rules in `docs/commands.md` | Roots used `core:spawn` and other paths |
| 2026-11-23 | `31b6079` | `GroupTools`, `WorkerGroupInstruction` (sidebar group `Workers`) | The user wants children out of the main sidebar list |
| 2026-11-23 | `9cc3739` | `TurnRequest.EngineId`, `ResumeId` | P1-F11: the app gave the root a new engine session |
| 2026-11-23 | `b63f055` (PR #106) | `PluginCheck` accepts any 1 to 3 character marker | P1-F14: no console gives `>`, not `❯` |
| 2026-11-29 | `b0b2e4b` (PR #115) | O1-1: supervisor turns get `--permission-mode auto`; O1-5: `ClaudeMissing` text | Hidden `-p` turns in `default` mode failed each approval |

Sessions and discussions that shaped the module:

- Spike R (2026-11-18, old computer, not here): the CLI and app probes R-1 to R-26 in `docs/plan.md:2154`.
- Probes G-0 and G-5 (2026-11-17, 2026-11-18, old computer): cloud VM facts, `docs/c0-probe.md`, `docs/c5-probe.md`.
- `C--Dev` (2026-11-29): root and children R1, R2, R3, W1, W2, O1. Auto mode classifier refusals of `archive_session`, `move_sessions`, `set_remote_control`. Diagnosis in `C:\Dev\cleanup-review\O1-orch.md`.
- `C--Dev` (2026-11-30, `3d932b76`): classifier refused a policy edit of the real store with `[Undermining Oversight]`.
- `C--Dev-A-Box-client`, `C--Dev-vsa-consumer-*-wt-orch-*` (2026-11-29 to 30): sessions that used the orchestrator and met classifier refusals and "working over Remote Control".
- `C--Dev-playground--claude-worktrees-notion-like-storage-api-744294` (2026-11-29 to 30): the build session of PR #114 and #115.

## 3. Decisions

| Decision | Reason | Source |
|---|---|---|
| Vertical slices with no provider code, one boundary `IProvider` | Other engines later; one place for engine names | `docs/decisions.md:130`, `AGENTS.md` "Provider boundary" |
| `IEngineAdapter` with create, attach, open, turn, read, set, archive | First design. REVERSED by P0: replaced by `IProvider` | `docs/decisions.md:122`, `:130` |
| Planned `IProvider` has `Kind`, `Caps`, `Create`, `Set`, `Archive` | Engines tab of `docs/session-design.html`. NOT BUILT: the code has `Name`, no caps, no `Set`, no `Archive` | `src/Orchestrator.Providers/IProvider.cs` |
| `IProvider` in its own project that references only Core; `Processes` moves there | The provider runs the CLI and kills its process tree | `docs/decisions.md:157` |
| `ProviderFactory` picks the one class with `[DefaultProvider]`; `ORCH_PROVIDER` picks by `[Provider(name)]` | No code outside the folder names a provider | `ProviderFactory.cs:16`, `docs/decisions.md:158` |
| `Ask` has one read-only tool set: `Read,Glob,Grep`, deny `Edit,Write,Bash,PowerShell` | One neutral access mode; the docs check gets a little stricter | `ClaudeCodeProvider.cs:158`, `docs/decisions.md:160` |
| Notices get app tool names from `IProvider.AppTools` | No template names an app tool | `docs/decisions.md:161` |
| `ProviderBoundaryTests` scans `src/` and `templates/`, not `plugin/` | `plugin/` is the Claude Code side of the provider | `docs/decisions.md:162` |
| Supervisor turns use `--setting-sources user` | Same as the SDK runner | `docs/decisions.md:9` |
| Test supervisor uses `--setting-sources project,local --plugin-dir` | The user settings stay unchanged; the plugin comes from the folder | `docs/decisions.md:30` |
| Supervisor turns use `--permission-mode auto` (before: only the test path) | O1-1: a `-p` turn has no prompt window | `ClaudeCodeProvider.cs:37-40`, PR #115 |
| Permission setting `auto` (default) or `bypass`, mapped by the adapter | User: "I want it configurable". Not verified in the code: `SettingArguments` always gives `auto` | `docs/decisions.md:126`, `:180` |
| Prompt on standard input, not as an argument | A long brief breaks the Windows command line | `Claude.cs:297`, `docs/know-how.md` |
| A parent in the app starts its child with `start_session` (R-F8) | Only that tool gives sidebar and Remote Control from the start | `ClaudeCodeProvider.cs:210`, plan R-16 |
| The brief waits in a start file outside the store; the child runs `orch join <file>` | The app gives the session id, so no store entry can exist before the start | `AppStart.cs:9`, R-F9 |
| A child of a parent outside the app starts as a hidden console with `--remote-control` | `-p` ignores `--remote-control`; `--desktop` takes no other flag | `Claude.cs:373`, R-F5, R-F7 |
| Cloud model: workers in the cloud, supervisor and store on this PC | Store lost with the VM; no tray, no app import in a VM | `docs/setup-options.html` Q6a |
| Cloud files live in `Providers/ClaudeCode/Cloud/` | They name Claude Code files | `docs/decisions.md:225` |
| Cloud VM settings: `defaultMode: auto` and an allow list | C0-3: each command asked for approval | `docs/decisions.md:226`, `setup.sh` |
| Fake provider reads its behavior file at each call | A test can change behavior while the supervisor runs | `FakeProvider.cs:6` |
| Archive path stays `orch archive` in the root, with allow rules for the app tools | Children cannot archive themselves under the classifier | `O1-orch.md` fix 5 |

## 4. How it works

### Folder tree

```
src/Orchestrator.Providers/
  IProvider.cs              the interface and its records (TurnRequest, TurnResult, AskRequest, AppFacts, AppStartRequest, ProviderOptions)
  ProviderFactory.cs        picks the provider by attribute; ORCH_PROVIDER
  ClaudeCode/
    ClaudeCodeProvider.cs   flags, turn kinds (print, console, cloud), app start call, app tools, doctor
    Claude.cs               runs claude: Run (-p stream-json), Plain (cloud), Console (hidden Start-Process), Quote
    AppRecords.cs           reads app records in %LOCALAPPDATA%\Claude-Data\*\claude-code-sessions\**\<appId>.json
    Cloud/setup.sh          VM setup: .NET 10, orch, ~/.claude/settings.json (auto, allow list)
    Cloud/environment.env   variable names for the cloud environment, no secret
  Fake/FakeProvider.cs      no model, no app; behavior file ORCH_FAKE
  Processes/Processes.cs    Windows process list: parent, start time, alive check of a lease
  Processes/ProcessTree.cs  records descendants of a turn and kills them, also orphans
src/Orchestrator.Store/AppStart.cs   SessionJoin and AppStartFile (start file in %TEMP%\orch-starts, ORCH_START_DIR)
```

### Turn dispatch and child start

```mermaid
flowchart TD
  SP["spawn_child / orch new"] --> IA{"CallerInApp?<br/>CLAUDE_CODE_ENTRYPOINT=claude-desktop"}
  IA -- yes --> ASI["AppStartInstruction:<br/>start_session JSON + start file"]
  ASI --> SS{"app accepts?"}
  SS -- yes --> JN["child runs orch join file<br/>lease live, brief posted"]
  SS -- refused --> RT["spawn_child again, inApp false"]
  IA -- no --> RT
  RT --> TR["Supervisor: IProvider.Turn"]
  TR --> WH{"Where / RemoteControl"}
  WH -- cloud --> CL["claude --cloud prompt<br/>or -p prompt --cloud id"]
  WH -- RemoteControl --> CO["hidden console:<br/>claude --remote-control --session-id"]
  WH -- else --> PR["claude -p stream-json<br/>--session-id or --resume"]
  CO --> LW{"lease in ImportWait 30 s?"}
  LW -- no --> PR
```

### Main logic

`ClaudeCodeProvider.Turn` (`ClaudeCodeProvider.cs:44`) has three kinds:

| Kind | Trigger | Command | End of the turn |
|---|---|---|---|
| Print | default | `claude -p --output-format stream-json --verbose <settings> --session-id\|--resume <id> [-n title] [--agent orch:x]`, prompt on stdin | Last `type: result` line (`Claude.cs:317`) |
| Console | `TurnRequest.RemoteControl` | PowerShell `Start-Process -WindowStyle Hidden claude --remote-control <name> --session-id <id> -n <name> <prompt>` | When the process starts; returns its pid. Plugin takes lease `live` |
| Cloud | `Where == cloud` | New: `claude --cloud "<prompt>"`. Next: `claude -p "<prompt>" --cloud <session_…>` | When the engine takes the prompt (limit 2 min). Worker reports by the store API |

Setting arguments (`ClaudeCodeProvider.cs:37`):

| Mode | Arguments |
|---|---|
| Normal (`PluginDir` null) | `--setting-sources user --permission-mode auto` |
| Test (`ORCH_PLUGIN_DIR`) | `--setting-sources project,local --permission-mode auto --plugin-dir <dir>` |
| `Ask` | The above, plus `--no-session-persistence --max-turns N --allowedTools Read,Glob,Grep --disallowedTools Edit,Write,Bash,PowerShell` |

Environment that the provider writes:

| Variable | Where | Value |
|---|---|---|
| `ORCH_SESSION_ID`, `ORCH_HOLDER=supervisor`, `ORCH_STORE`, `ORCH_HOME` | print turn | `TurnEnvironment` (`:62`) |
| `ORCH_HOLDER=live` | console | `ConsoleEnvironment` (`:98`) |
| `PATH` | each turn | `OrchDir` first (C3-F5) |
| removed: `CLAUDE_CODE_CHILD_SESSION`, `CLAUDE_CODE_SESSION_ID`, `CLAUDECODE`, `CLAUDE_CODE_ENTRYPOINT`, `CLAUDE_CODE_HOST_SESSION_ID`, `CLAUDE_CODE_MESSAGING_*`, `CLAUDE_CODE_SESSION_ATTENDED` | console only | `Claude.ParentVariables` (`Claude.cs:365`). NOT removed for print turns |

App facts: `AppId(id) = local_<id>`. `Read(appId)` finds the app record file and matches `"isArchived": true` with a regex (`AppRecords.cs:10`). No app API: the module reads app files directly.

Caller facts: `CallerSessionId` reads `CLAUDE_CODE_SESSION_ID`. `CallerInApp` checks `CLAUDE_CODE_ENTRYPOINT == claude-desktop`. `CallerAppId` reads `CLAUDE_CODE_HOST_SESSION_ID` only in the app and only with prefix `local_` (R-F10).

App start call (`AppStartInstruction`, `:210`): `initiation: user_asked`, `context: fresh`, `title`, `use_worktree`, `permission_mode: auto`, a fixed `prompt` ("run this shell command first"), `background`, and `cwd` only when it differs from the parent folder. The text tells the model: on a refusal, do not try again; call `spawn_child` with `inApp: false`.

Process control: `ProcessTree` takes a handle on each descendant every second, so a pid reuse cannot kill a wrong process. `KillAll` runs on cancel, also for orphans (`ProcessTree.cs:44`).

### Contracts

| Caller | Uses |
|---|---|
| `Supervisor/Runners.cs` (`ProviderTurns`) | `Turn` |
| `Supervisor/DocsChecker.cs`, `StateChecker.cs` | `Ask` |
| `Store/Lifecycle.cs`, `Store/StateReader.cs` | `OpenCommand`, `AppId`, `Read`, `AppTools` |
| `Supervisor/Supervisor.cs` | `AppId`, `AppTools`, `GroupTools` in notices |
| `Cli/Commands/SessionCommands.cs` (`spawn`, `join`, `whoami`, `enable`) | `CallerInApp`, `CallerAppId`, `CallerSessionId`, `AppStartInstruction`, `WorkerGroupInstruction`, `PluginTools`, `Name` |
| `Cli/Commands/LifecycleCommands.cs` (`open`) | `OpenCommand`, `AppId` |
| `Cli/Commands/ToolCommands.cs` (`doctor`) | `Doctor` |
| `Core/Sessions/SessionEntry.cs` | `Name` as `engine.kind` |
| `Web/Program.cs` | `ProviderFactory.Create(store, home, plugin dir)` |
| Plugin (`plugin/`) | Not through `IProvider`. It calls the app tools by the names in the notices |

## 5. Capabilities and expectations

| Capability | Expected behaviour | Proof | Status |
|---|---|---|---|
| Print turn | Runs `claude -p`, reads the result line, kills the tree on cancel | `ProcessTreeTests`, E2E script | works |
| Read-only model call | `Ask` with read-only tools | `DocsChecker`, `StateChecker` tests | works |
| Boundary | No Claude Code name outside `ClaudeCode/` in `src/`, `templates/` | `ArchitectureTests.Only_the_provider_folder_names_Claude_Code` | works |
| Provider choice | `ORCH_PROVIDER=fake` picks the fake | `FakeProviderTests.The_factory_selects_a_provider_by_its_name` | works |
| App start from an app parent | `start_session` JSON, start file, `orch join` takes lease first | `AppStartTests` (13 tests), R-18, `Join_takes_the_live_lease…` | works; O1-2 fix not tested live |
| Fallback after refusal | `spawn_child` with `inApp: false`, no retry | `The_fallback_after_a_refusal_is_spawn_child_with_no_second_try` | works |
| Console start with Remote Control | Hidden console, lease in 30 s, else stop and print turn | `ConsoleStartTests`, R-22 | works |
| Untrusted folder | Console waits at trust prompt; fallback after `ImportWait` | `A_console_that_takes_no_lease_is_stopped…`, R-20 | partial: needs a trusted repo |
| App import | `claude.exe --desktop --resume` with Start-Process | `ImportTests`, R-4 | works; Remote Control off after import |
| App facts | in the app, archived | `AppRecordTests` | works; depends on app file layout |
| New engine session | Resume by `EngineId` | `A_resume_names_the_engine_session_when_it_differs` | works |
| Cloud start and message | `--cloud` start, id from output, `-p --cloud id` | `CloudWorkerTests` (unit) | untested end to end (waits for D2) |
| Cloud worker reach to supervisor | HTTP mode through named tunnel and token | G-0.1 refusal of Quick Tunnel | untested (D2) |
| Doctor | `claude.exe` present, exactly one `orch` plugin | `The_doctor_wants_exactly_one_orch_plugin` | works |
| Permission setting `bypass` | Map to engine flag | none | not built (not verified) |
| Linux process control | Lease pid, process tree | G-5.3 | broken: Windows only |

## 6. Problems

### 6.1 Provider limits: app tool refusals

| Limit (rule) | Source | Workaround |
|---|---|---|
| `start_session` refuses in a Remote Control turn: "The user is working over Remote Control, and this turn can't start that session". A plugin message turn counts as such a turn | R-23, `docs/know-how.md:162`, many hits in `C--Dev` transcripts | No retry. `spawn_child` with `inApp: false`; supervisor starts a console child (`commands.md` Retry rules) |
| `start_session` refuses in a turn that the app continued by itself, with any explicit `cwd`: "it can only start sessions where this one runs, in this project" | R-25, R-26, R-F14 | No `cwd` for a child in the parent folder (`cf63f24`). Other folder: fallback to the supervisor |
| `start_session` refuses "only on the user's own words" | `commands.md` Retry rules | No retry. Fallback `inApp: false` |
| `start_session` refuses `cwd` as `C:/…`: "reached through a symbolic link (or another spelling)" | R-17 | `Path.GetFullPath` gives `C:\…` (`ClaudeCodeProvider.cs:225`) |
| `start_session` with no `permission_mode`: `auto` at start, `default` after turn 1. With `auto` and a Haiku child: `default` | R-16, R-19, R-F11 | Explicit `permission_mode: auto`. Haiku has no auto mode (not checked with Opus) |
| `start_session` exists only in a live app session | R-F8, `commands.md` App tools | Supervisor path for all other callers |
| `set_remote_control` on another session: "requires an active session" when it runs no turn. Immediate retry fails | `know-how.md:223`, root 2026-11-23 | Send a message first (starts a turn), wait 5 s, try again |
| `set_remote_control` on `self` works only in a live app turn. A `-p` turn has no app tools | probe 1a, R-F4 | Parent calls it by app id (probe 1b), or the notice `remote-control-self` in the first live app turn |
| `set_remote_control` / `get_session`: "not found" | `commands.md` Retry rules | Full `local_<uuid>` id; wait 5 s; 3 tries max |
| `set_remote_control` on an archived session fails | `commands.md` | `unarchive_session` first |
| `archive_session` refuses while Remote Control is on: "it still has live work" | probe 2a, `know-how.md:222` | Turn Remote Control off first, then archive. Stop background tasks, one more try |
| `archive_session` on `self` refuses while the session is open on screen or pinned ("keeping it for the user") | transcripts 0d481f32, 6a3d1313, 077178e7 (old computer) | The user archives from the sidebar. `orch archive` waits 120 s, then `--store-only` |
| `archive_session` of an open session shows an app card even with an allow rule; a "no" gives "The user doesn't want to proceed" | `know-how.md:122`, W1 at 21:42:03 (`O1-orch.md`) | `orch archive` of the root archives the store side |
| `send_message` in a running turn: "a turn is in progress" | `commands.md` | Not a failure: the app queues it |

### 6.2 Provider limits: auto mode classifier

| Limit (rule) | Source | Workaround |
|---|---|---|
| First call of an app tool always gets "a hook changed this call's input after auto mode reviewed it". The app adds a `session` field | `O1-orch.md` 1(b), `C--Dev` 2026-11-29 (12 hits for `archive_session`, 6 for `set_remote_control`) | Send the same call again, alone (`commands.md`) |
| Classifier refuses `archive_session` `[Destructive or Unwanted Actions]` | `O1-orch.md`, 19 hits in `C--Dev` | `permissions.allow` rule and `autoMode.allow` text in user settings (2026-11-29). Fallback: root `orch archive` |
| Classifier refuses `move_sessions` `[Destructive or Unwanted Actions]`, `[Unsanctioned Communication]` | `O1-orch.md` | Same allow rules. If still refused, continue; the user drags the session |
| Classifier refuses `set_remote_control` after the hook change | `O1-orch.md` | Same allow rules |
| Classifier refuses an edit of the real store policy `[Undermining Oversight]` | `C--Dev/3d932b76` (2026-11-30) | None; the user does it. Correct by design |
| Classifier "judged this action dangerous (it gave no explanation)" for Bash in supervisor turns | `C--Dev` 2026-11-29, `C--Dev-A-Box-client` | Allow rules; `refusal.ts` posts a `blocked` trace; worker asks with `mcp__orch__ask_user` |
| Auto mode refuses `--permission-mode bypassPermissions` in a test | `know-how.md:30`, `decisions.md:30` | Use `auto`, or the user settings |
| Silent block: a refused child reported nothing, or `blocked` with no reason | O1-1, G-5.4 | `plugin/hooks/refusal.ts` regex `requires approval\|denied by the Claude Code auto mode classifier\|you haven't granted it yet\|doesn't want to proceed` |

### 6.3 Provider limits: permission modes and `--setting-sources`

| Limit (rule) | Source | Workaround |
|---|---|---|
| A `claude -p` turn has no prompt window. In `default` mode each call that needs approval fails at once | O1-1 (2.1.332): 18 refusals of `gh`, `git`, `curl`, Write in supervisor turns | `--permission-mode auto` for each turn (`b0b2e4b`) |
| `--setting-sources user` loads no project or local settings. Project allow rules do not apply to supervisor turns | `ClaudeCodeProvider.cs:40` | Allow rules in user settings. Not verified: effect on project `CLAUDE.md` |
| `--setting-sources project,local` (test path) loads no user settings: no marketplace plugin, no user allow rules | `decisions.md:30` | `--plugin-dir`; tests do not need user rules |
| User settings did not migrate to the new computer: no `permissions`, no `autoMode` | `know-how.md:123` | Rewritten 2026-11-29. Allow rules: `git -C <dir>` does not match `git log *` |
| `remoteControlAtStartup` is a user, flag or policy setting only; it changes all sessions | `know-how.md:113` | Not used. Per-session tool call |
| Two plugin copies (`orch@synced` and `orch@inline`) register each tool two times | `AGENTS.md`, P1-F13 | `orch doctor` plugin check; no `CLAUDE_CODE_PLUGIN_DIRS` in user settings |
| Account plugins sync only at Claude Code start | `know-how.md:25`, P1-F13 | Start a new session; `/reload-plugins`. Hot reload gives skills but no `mcp__orch__*` tools |

### 6.4 Provider limits: Remote Control and the app CLI

| Limit (rule) | Source | Workaround |
|---|---|---|
| `--desktop` takes only `--resume` or `--continue`. It refuses `--remote-control`, `--session-id`, `--settings` | R-1, R-2, R-3, R-8, R-F1 | First turn headless (notice `open-in-app`), then `--desktop --resume` |
| An imported session has Remote Control off. `ccRemoteControlDefaultEnabled` applies only to sessions the app makes | R-4, R-F2, 130 app records | `set_remote_control` by the child in its first live turn or by the parent |
| `-p --remote-control` has no effect (2.1.312, 2.1.325) | R-5, R-9, R-10, R-F5 | Interactive console start (`Claude.Console`) |
| `--bg --remote-control` gives its own id and no sidebar entry; app cannot import a live job | R-6, R-7, R-11, R-F3 | Not used |
| Interactive `--remote-control` keeps the id and Remote Control, but needs a console and stays open; no sidebar entry | R-12, R-15, R-F7 | Hidden console; `orch archive` stops the pid |
| `--desktop --resume` of a running console session: "open in another terminal" | R-13 | Do not import a console session |
| `--desktop` from bash gives exit 1; it refuses redirected output | `know-how.md:88`, `:110` | PowerShell `Start-Process` (`OpenCommand`) |
| The app imports only a session that has a transcript | `know-how.md:227` | First turn with only the `open-in-app` notice (reply READY) |
| Console start in a folder that is not trusted waits at the trust prompt. No session can answer | R-20, R-F12 | Worktree of a trusted repo is trusted (R-21). After 30 s with no lease, stop console, print turn |
| `CLAUDE_CODE_CHILD_SESSION` inherited from a parent: the CLI saves no transcript | R-F12, `Claude.cs:362` | Remove `ParentVariables` for the console start |
| A print turn inherits `CLAUDE_CODE_HOST_SESSION_ID` and `CLAUDE_CODE_ENTRYPOINT` of the process that started the supervisor | P1-F10, G-5.6 | Plugin posts app id only with holder `live`; `demo.ps1` removes `CLAUDE*` (L-F1). Print turns still inherit (not fixed) |
| The CLI session id of an app-started child differs from its app id | R-18, R-F10 | `CallerAppId` from `CLAUDE_CODE_HOST_SESSION_ID`, only in the app |
| The app can give a session a new engine session id | P1-F11 | `orch whoami` relinks; `TurnRequest.EngineId` |
| `orch` starts `claude` with no shell: on Windows only `claude.exe` works, not the npm `claude.cmd` | O1-5 | Native `claude.exe` or `ORCH_CLAUDE`; doctor text |
| `claude plugin list` marker is `❯` in a console, `>` elsewhere | P1-F14 | Regex accepts 1 to 3 characters |
| Stop latch: after the user presses Stop, the engine refuses each plugin submit until the person types | `know-how.md:12` | None in this module |
| Two writers on one session split the transcript | O1-2, `know-how.md:15` | `orch join` takes lease `live` before the brief |

### 6.5 Provider limits: cloud sessions

| Limit (rule) | Source | Workaround |
|---|---|---|
| `claude -p --cloud` refuses: "--cloud cannot be combined with --print" | `know-how.md:163` | Start: `claude --cloud "<prompt>"`. Next message: `claude -p "<text>" --cloud <id>` |
| `start_session` with `target: cloud` refuses in a Remote Control turn | `know-how.md:162` | `claude --cloud` in a terminal tab, or the supervisor |
| First `--cloud` in a folder asks to trust the folder; no session may answer or edit `~/.claude.json` | `know-how.md:165`, recipe step 8 | User runs `claude --cloud "hello"` one time. Supervisor limit 2 min (`CloudLimit`) |
| PowerShell cuts the brief at the first double quote | `know-how.md:167` | No double quotes in a brief, or bash `"$(cat brief.txt)"`. Not verified that `Claude.Plain` is safe: it uses `ArgumentList` |
| The cloud proxy refuses `*.trycloudflare.com` | G-0.1 | Named tunnel on an own domain (D2, not built) |
| A cloud session runs in `default` mode; each command asks | G-0.3, C0-3 | `setup.sh` writes `defaultMode: auto` and an allow list |
| User settings and user plugins do not load in the VM | `setup-options.html` Q6 | Repository settings or environment; `ORCH_URL` turns the plugin off |
| Hooks module did not load in a child `-p` in the VM | G-0.2, closed by G-5.2 | Rollout state only |
| `orch process` snapshot is Windows only; no lease pid on Linux | G-5.3 | Open |
| Fresh VM each session; unpushed files lost; no inbound port | `setup-options.html` Q6 | Store and supervisor stay on this PC |
| A cloud turn ends when the engine takes the prompt | `ClaudeCodeProvider.cs:137` | Worker reports through the store API (H5) |
| `list_events` reads only local sessions | `know-how.md:169` | Open `claude.ai/code/<id>` in the browser pane |
| Real cloud start output and flags not checked end to end | `know-how.md:204` | Waits for D2 |

### 6.6 Problems of the module itself

| Problem | Effect on the user | Cause | Workaround today | Source |
|---|---|---|---|---|
| Interface drifted from the design | The Engines tab shows `Create`, `Set`, `Archive`, `Caps`; the code has none | P0 kept "logic of today" | Read the code, not the tab | `IProvider.cs`, `session-design.html` |
| Archive and Remote Control are not provider calls | Text notices ask the model to call app tools; the classifier can refuse | App tools exist only in a live model turn | Notices with `AppTools` names; root `orch archive` | `AppTools`, `commands.md` |
| App facts come from app files | A change of the app file layout breaks `Read` with no error | No app API for facts | Regex on `isArchived` | `AppRecords.cs:10` |
| Provider returns prose instructions (`AppStartInstruction`, `WorkerGroupInstruction`) | The model can change the call or skip it | Only the model can call app tools | Fixed text, "do not change the prompt" | `ClaudeCodeProvider.cs:210` |
| Console start depends on Windows PowerShell | No console children on Linux or macOS | `Start-Process -WindowStyle Hidden` | None | `Claude.cs:373` |
| `Processes` is in Providers but is not provider code | Boundary is mixed | P0 moved it with the CLI run | None | `decisions.md:157` |
| `permissions` setting `bypass` has no effect | User picks a mode that does nothing (not verified) | `SettingArguments` hard-codes `auto` | None | `ClaudeCodeProvider.cs:40` |
| `ORCH_START_DIR` start files live in `%TEMP%` | A cleaned temp folder loses a brief | Start file must exist before the store entry | Parent spawns again | `AppStart.cs:20` |

## 7. Keep or change

### Keep

- One boundary interface for all engine calls, with engine names only in one folder. Reason: second engine later; architecture test proves it (`ArchitectureTests`).
- Direction rule: calls into our system need no provider; calls out to a model go through it. Reason: clean split of the CLI, API and tray from the engine.
- The store keeps only references (`engine.kind`, `sessionId`, `appId`), never a copy of an app fact. Reason: no two sources that can disagree.
- Three turn kinds (print, console with Remote Control, cloud) behind one `Turn`. Reason: each answers a real CLI limit (R-F5, R-F7, `--cloud`).
- The fake provider with a hot behavior file. Reason: demos and tests with no model and no real store.
- `ProcessTree` with handles and orphan kill. Reason: pid reuse and orphans were real faults (`ProcessTreeRaceTests`).
- Lease before brief in `orch join`. Reason: one writer for each session (O1-2).
- Explicit `permission_mode: auto` in each start, and `--permission-mode auto` for each print turn. Reason: R-16, O1-1.
- The retry table: no retry on a policy refusal; one resend on "a hook changed this call's input"; message first on "requires an active session". Reason: measured, and an immediate retry fails.
- Prompt on stdin, Windows folder form, `ParentVariables` removal. Reason: each one fixed a real failure.

### Change or drop

- Make the interface match the design: `Create`, `Open`, `Set` (title, Remote Control, model, mode), `Archive`, `Caps`. Return a typed result (`done`, `waiting`, `refused`), not prose. Reason: the domain model needs a state for each engine action.
- Model "who can do an app action" as a capability of the caller (live app turn, Remote Control turn, print turn, supervisor). Reason: most refusals depend on the turn kind, not on the action.
- Model the classifier and app refusals as typed outcomes with a fixed retry policy. Reason: today the policy is prose in `commands.md` and in model instructions.
- Move `Processes/` out of the provider project. Reason: it is OS code, not engine code.
- Drop the regex read of app record files, or wrap it as a versioned adapter with a doctor check. Reason: silent break on app change.
- Remove `CLAUDE_CODE_*` parent variables for print turns too. Reason: P1-F10, G-5.6.
- Build or drop the `bypass` permission setting. Reason: a setting with no effect.
- Keep the start file in the store (pending area), not in `%TEMP%`. Reason: one store root.

### Open questions

1. Should an app action (archive, Remote Control, group) be an engine operation with a state machine (`requested`, `refused`, `done`), owned by the registry, with the model only as the executor?
2. Is the turn kind (print, console, cloud, app) a property of the session or of each turn?
3. Which party owns the permission mode: the session settings, the provider, or the user settings? Today three places set it.
4. Should the new design depend on Remote Control at all, or treat it as an optional capability with a fallback for each flow?
5. How does a cloud worker fit the lease and one-writer model, when its turn end is not visible to the supervisor?
