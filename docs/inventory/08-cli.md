# CLI, install and setup

## 1. Purpose

The module gives the `orch` command, the install script, the supervisor host and the setup check (`orch doctor`). Sessions, the plugin, the tray and the user use it to read and write the store and to start and stop the supervisor. It exists because each party needs one shell entry to the store, and the user needs one repeatable install on a Windows profile.

## 2. History

| Date | PR or commit | What changed | Why |
|---|---|---|---|
| 2026-11-16 | `62acbbb` | First `orch` command, with the stack commands and decision versions | Sessions need a shell entry to the store (M1) |
| 2026-11-16 | `0c768e7` | `stop`, `resume`, `archive`, worktrees, the app import | Lifecycle from the shell |
| 2026-11-16 | `7598c1d` | `orch doctor` check `install` (stale build) | User review: keep a global .NET tool, but show a stale install (`decisions.md:63`) |
| 2026-11-16 | `ea6fcc4` | `orch enable` | A session joins from its own shell |
| 2026-11-17 | `1db5718`, PR #24 (G1) | `install.ps1`, published tray and supervisor, `SupervisorHost`, `orch supervisor start/stop/status` | One install for the user; the supervisor runs out of the tray process |
| 2026-11-18 | `5f7b7b8`, PR #37 (H4) | Default store moves to `%LOCALAPPDATA%\orch\store`; `orch store migrate` | A `git clean -fdx` deleted a store in the checkout (`decisions.md:86`) |
| 2026-11-18 | `ea1f53e` (P0) | Claude Code names move behind `IProvider` | Provider boundary rule 3 (`AGENTS.md`) |
| 2026-11-18 | `5c91887` (H5), PR #40 | HTTP mode: `ORCH_URL`, `ORCH_TOKEN` | Cloud workers reach the store through the API (`decisions.md:216`) |
| 2026-11-18 | `1cf4bd3`, `25add25` | `orch store upgrade` to store version 3 | Session registry `session.json` (S2) |
| 2026-11-18 | `e55b1b7` (C2) | `orch run` commands | Workflow runs |
| 2026-11-18 | `91530d2`, `423ebc9`, PR #54 | `orch new --app-start`, `orch join <start file>` | Start a child in the app with Remote Control (R-F8, R-F9) |
| 2026-11-18 | `b9b2a19` | Console start with `--remote-control` | Child of a parent outside the app (R-F7) |
| 2026-11-23 | `a3572db` | Templates ship with the tool; `orch home` | An installed tool must not need the checkout (P1-F1) |
| 2026-11-23 | PR #103, `f0b1819` | `docs/commands.md`, plugin publish script, `spawn_child` as the only spawn path | One list of all commands and tools |
| 2026-11-23 | PR #106 (`b63f055`) | Doctor check `plugin`: exactly one `orch` plugin | Two copies register each tool two times |
| 2026-11-25 | `c477bd8` | Notion store behind the store API calls | Remote store backend (other module) |
| 2026-11-29 | PR #114 (`bb6a333`) | `orch join` takes the live lease before the brief | O1-2: a second writer split the transcript |
| 2026-11-29 | PR #115 (`b0b2e4b`) | Supervisor `claude -p` turns get `--permission-mode auto`; doctor checks `claude.exe` | O1-1, O1-5: hidden turns in mode `default` failed each call |
| 2026-11-30 | install of `ea1a281` | `install.json` commit `ea1a2818`, installed 00:24 UTC | Real install of the O1 fixes |

Sessions and discussions that shaped the module:

- `C--Dev-playground` (2026-11-16 to 11-18, other computer, not all here): M1, G1, H4, H5. The user picked the global tool and the `%LOCALAPPDATA%` store.
- `C--Dev/3c8f9606` (2026-11-28/29): setup of this computer from `setup-guide.md`. The guide copied only the `env` lines of the settings, so no `permissions` block migrated (O2).
- `C--Dev/3d932b76` (2026-11-29, root "template review"): children R1, R2, R3 reported "cannot run gh, git or curl". The user asked for a fix session (O1).
- `C--Dev/be93fe96` (2026-11-29/30, child O1): diagnosis in `C:\Dev\cleanup-review\O1-orch.md`. It wrote the allow list and the `autoMode` block into the user settings.
- `C--Dev/20400990` (2026-11-30, child O2): compared the old and new setup (`C:\Dev\cleanup-review\O2-old-setup.md`). Added `defaultMode: auto` and the `AskUserQuestion` deny.
- `C--Dev/c7e4ec03` (2026-11-30, root "vsa-review"): found the supervisor down and started it with `orch supervisor start`. The user then trusted each repository folder by hand.

## 3. Decisions

| Decision | Reason | Source |
|---|---|---|
| `orch` is a global .NET tool, built with `dotnet pack` and installed with `dotnet tool update -g` | Sessions run `orch` in their own folders; `~/.dotnet/tools` is on the PATH | `decisions.md:24`, `:63` |
| Each pack needs a new version | `dotnet tool update` does not install the same version again | P1-F15, `know-how.md` "The orch tool" |
| The build embeds the source commit; doctor compares it with `git log <commit>..HEAD -- src/...` | Show a stale install | `Install.cs:209-235` |
| Templates and config ship next to the tool; the bundled copy comes before the embedded checkout | An embedded worktree can be deleted | `Home.cs:12-19`, P1-F1 |
| Store root: `ORCH_STORE`, else `%LOCALAPPDATA%\orch\store` | Out of the checkout | `decisions.md:86`, `Home.cs:71` |
| HTTP mode: `ORCH_URL` first; with no store folder and no `ORCH_STORE`, `http://127.0.0.1:<port>`. `supervisor`, `store`, `process` always local | Cloud workers; local commands make or manage the folder | `decisions.md:216`, `Home.cs:58-65`, `Program.cs:90` |
| `orch join` reads the store from the start file, not from the environment | An app child has no `ORCH_STORE` | R-F9, `Program.cs:87-89` |
| The supervisor runs in its own process (`cmd /c dotnet ... >> log`), one record for each port | A turn continues when the tray or `orch` exits | `SupervisorHost.cs:9-12`, `:63-92` |
| The published copy comes first; `dotnet run` of the source is the last choice | A source start builds and locks `bin/` | `SupervisorHost.cs:42-54` |
| `orch supervisor stop` stops only a supervisor with a record | Do not kill a supervisor that the user started by hand | `ToolCommands.cs:191-198`, G1-5 |
| The tray starts the supervisor only at its own start | Accepted limit | G1-4 (`plan.md:1717`) |
| `install.ps1` publishes to a staging folder, stops processes under the root with `taskkill /T /F`, then swaps | A failed build leaves the old install | `install.ps1:268-289`, G1-2 |
| Supervisor turns use `--setting-sources user` | Keeps the behavior of the TypeScript supervisor | `decisions.md:9` |
| Test supervisor (`ORCH_PLUGIN_DIR`): `--setting-sources project,local --permission-mode auto --plugin-dir` | Settings stay unchanged in a test; auto mode refused `bypassPermissions` | `decisions.md:30` |
| Supervisor turns use `--permission-mode auto` also in production | O1-1: a `-p` turn in mode `default` fails each call that needs approval | `ClaudeCodeProvider.cs:37-40`, PR #115 |
| App start call sets `permission_mode: "auto"` | A child with no mode showed `default` after its first turn (R-16, R-19) | `ClaudeCodeProvider.cs:205-219` |
| Session setting `permissions.mode` (`auto` or `bypass`), mapped to the engine flag | User: "I want it configurable". **Not done**: the setting is stored and checked, but no code reads it (see Problems) | `decisions.md:126`, `:180`, `SessionSettings.cs:90-91` |
| Cloud VM: `setup.sh` writes `defaultMode: auto` and an allow list, only if no settings file exists | C0-3 | `decisions.md:226`, `setup.sh:49-66` |
| No `CLAUDE_CODE_PLUGIN_DIRS` in the user settings while the marketplace copy is on | Two copies register each tool two times | `AGENTS.md`, `commands.md` "Non-goals" |
| Old settings: `defaultMode: auto`, `deny: ["AskUserQuestion"]`, allow for `set_remote_control` and `archive_session` | F13: auto mode gave no verdict on these calls | `know-how.md:122`, `plan.md:593` |

## 4. How it works

### Folder tree

```
src/Orchestrator.Cli/
  Program.cs            usage text, store choice, command switch, error to exit code (2 usage, 1 error)
  Args.cs               --name value, --name=value, flags, positional words
  Install.cs            source commit of the build; doctor checks install and app
  Usings.cs             global usings
  Commands/
    SessionCommands.cs  new, enable, whoami, join, send, tree, status
    LifecycleCommands.cs stop, resume, archive, open
    StoreCommands.cs    store root, migrate, upgrade
    ToolCommands.cs     template, doctor, supervisor, process
    EventCommands.cs    init, post, events, read, watch, nudge
    DecisionCommands.cs questions, answer, inbox, review, decision, stack, merge (other agent)
    RunCommands.cs      run start/show/list/step/stop (other agent)
  Git/                  StackOps, MergeGuard (other agent)
src/Orchestrator.Store/
  SupervisorHost.cs     start, find, stop the supervisor process; install record
  Shell.cs              run a program with no shell; git helpers
  Home.cs               home folder, store root, HTTP fallback, orch folder for turns
src/Orchestrator.Supervisor/Supervisor.cs   Tick: the reactors in one lock
src/Orchestrator.Web/Program.cs, TickService.cs   hosting of the supervisor, tick loop
install.ps1             publish tray and supervisor, swap, shortcuts, orch tool, start tray
```

### Commands

All commands read or write the store. `<session>` and `<run>` accept an id prefix.

| Command | Job | Store or side effect |
|---|---|---|
| `new --title --goal [...]` | Make a session; `--app-start` gives a start file and the app call | Writes the registry and the brief |
| `enable [--title] [--parent] [--id]` | Put the calling session under the orchestrator | Writes `meta.json`, `enabled` |
| `whoami` | Print the store id; record a new engine session id | Writes `engine.sessionId` |
| `join <start file>` | First command of an app-started child | Lease `live`, then the brief, parent link |
| `send <session> <text>` | Message to a session | Envelope |
| `tree`, `status` | Show sessions | Read only |
| `stop`, `resume` | Stop or continue turns | Lifecycle control |
| `archive [--force --tree --store-only --wait]` | Archive in the app, then in the store | App notice `archive-self`, removes `enabled`, worktree |
| `open [--dry-run]` | Import a session into the desktop app | `claude --desktop --resume` |
| `run start/show/list/step/stop` | Workflow runs | Other module |
| `questions`, `answer`, `chat-answer`, `inbox`, `review` | Questions | Other module |
| `decision start/pr/ready`, `stack rebase/close`, `merge` | PR stack | Other module, git and `gh` |
| `init`, `post`, `events`, `read`, `watch`, `nudge` | Stream | Envelopes |
| `template [list, <kind>, check, modes, workflows, add, remove]` | Templates | `<store>/templates` |
| `doctor` | Setup check | Read only (runs `git`, `claude`, `gh`, HTTP) |
| `home` | Print the home folder | No store |
| `store [root, migrate, upgrade]` | Store root, copy of the old store, version 3 | `migrate` deletes nothing |
| `supervisor start/stop/status [--port]` | Supervisor process | Record and log in `%LOCALAPPDATA%\Orchestrator` |
| `process` | Pid and start time of the parent process | The plugin writes them in `lease.json` |

Hidden options: `new --agent`, `--created-by`, `--goal-file`, `--app-id` (`commands.md`).

### Start and stop of the supervisor

```mermaid
sequenceDiagram
    participant U as User or session
    participant T as Tray or orch supervisor start
    participant H as SupervisorHost
    participant W as Orchestrator.Web
    participant S as Supervisor.Tick
    U->>T: start (store, port)
    T->>H: Start(store, port, 120 s)
    H->>H: Answers(port)? yes: return
    H->>W: cmd /c dotnet Orchestrator.Web.dll >> log (ORCH_STORE, ORCH_PORT)
    H->>H: write supervisor-PORT.json, poll /api/sessions
    W->>S: TickService: Tick, then wait for a stream push or 5 s
    S->>S: relay, policy, questions, watchdog, StartTurn (max 4)
    U->>H: orch supervisor stop
    H->>W: Kill(entireProcessTree), delete record
    W-->>S: next start: Recovery continues an interrupted turn
```

Main logic:

- Store choice (`Program.cs:87-90`): `join` uses the start file; `supervisor`, `process`, `store` use the local folder; others use `Home.CliStoreRoot`.
- Version check: each command except `doctor`, `template`, `process`, `supervisor`, `store` runs `Home.CheckVersion` (`Program.cs:92`).
- Supervisor process: binds `127.0.0.1:<ORCH_PORT or 7777>`; `ORCH_BIND` changes the host; `ORCH_TOKEN` adds sign-in (`Web/Program.cs:8-33`).
- Options (`Web/Program.cs:17-26`): `MaxRuns 4`, `MaxFailures 3`, `MaxChecks 2`. `ORCH_IMPORT` and `ORCH_CONSOLE` default to on only for the default store.
- Tick (`Supervisor.cs:64-84`): one lock; stop cancelled turns, relay, meta updates, codes, states, policy, question follow, watchdog, start turns.
- Stop: no graceful stop. `Kill(entireProcessTree: true)` ends running `claude` turns. A turn marker with no end lets `Recovery` resend at the next start (`Supervisor.cs:272-276`).
- Install (`install.ps1`): publish tray (single file) and supervisor to `<root>.new`; kill processes under `<root>`; swap; write `install.json`; desktop and Startup shortcuts (`--live <store> --port <port>`, Startup adds `--hidden`); `dotnet pack` and `dotnet tool update -g`; start the tray. The tray starts the supervisor if no supervisor answers.
- Data written outside the store: `%USERPROFILE%\Apps\Orchestrator\` (install), `%LOCALAPPDATA%\Orchestrator\supervisor-<port>.json` and `.log` (`ORCH_DATA` moves them), `~/.dotnet/tools`.

### Doctor checks (`ToolCommands.cs:130-177`)

| Check | Pass rule |
|---|---|
| `home` | `templates/` exists |
| `install` | No newer commit changes `src/Orchestrator.Cli`, `Store`, `Core` |
| `app` | No newer commit changes `src/` since `install.json` |
| `store` | Store exists; else hint for `orch store migrate` |
| `policy` | Policy loads; prints levels and timeouts |
| `templates` | Each example is valid |
| `claude` | `claude.exe --version` runs (no shell; the npm shim fails) |
| `gh` | `gh auth status` |
| `plugin` | Exactly one `orch` row in `claude plugin list` |
| `supervisor` | `GET http://127.0.0.1:<ORCH_PORT or 7777>/api/sessions` |

Doctor does not check: the user permission settings, folder trust, `autoMode`, `crossSessionInbound`.

### Permission and settings setup

| Layer | Where | What it sets today |
|---|---|---|
| User settings | `~/.claude/settings.json` (read 2026-11-30) | `defaultMode: auto`; `deny: AskUserQuestion`; 43 allow rules (`mcp__orch`, `orch *`, read-only `git`/`gh` for Bash and PowerShell, `Edit(//c/Dev/cleanup-review/**)`, sidebar tools, `set_remote_control`, `archive_session`); `autoMode.environment` and `autoMode.allow`; `crossSessionInbound: accept`; `remoteControlAtStartup: true`; `env.CLAUDE_CODE_PLUGIN_DIRS` |
| Supervisor `-p` turn | `ClaudeCodeProvider.SettingArguments` | `--setting-sources user --permission-mode auto` |
| Test supervisor | same, with `ORCH_PLUGIN_DIR` | `--setting-sources project,local --permission-mode auto --plugin-dir` |
| Console child | `ClaudeCodeProvider.cs:87` | Same setting arguments, plus `--remote-control` |
| App child (`start_session`) | `ClaudeCodeProvider.cs:219` | `permission_mode: "auto"` |
| Imported session (`orch open`, supervisor import) | `ClaudeCodeProvider.cs:163-167` | `claude --desktop --resume`: no mode flag (the app allows none, R-F1) |
| Docs and state checks | `ClaudeCodeProvider.cs:155-160` | `--allowedTools Read,Glob,Grep --disallowedTools Edit,Write,Bash,PowerShell` |
| Plugin hook | `register.ts` | Denies `gh pr merge` and `AskUserQuestion` |
| Cloud VM | `setup.sh:49-66` | `defaultMode: auto`, allow `orch`, `dotnet`, `git`, `node`; only if no file exists |

Settings history (`know-how.md:118-126`): old computer had `defaultMode: auto`, the deny and two allow rules. This computer started with no `permissions` block. O1 added the allow rules and `autoMode` on 2026-11-29; O2 added `defaultMode` and the deny. `know-how.md:123` still says "Not added: `defaultMode` and the `AskUserQuestion` deny". That line is out of date.

### Contracts

- Calls: `FileStore` and repositories (store module), `Messages`, `Lifecycle`, `IProvider` (doctor checks, open command, app id, caller session), `git` and `gh` through `Shell`, the supervisor HTTP port.
- Called by: the plugin (`orch` by name on the PATH, `orch home`, `orch process`, `orch watch`), sessions (shell), the supervisor (puts its own `orch` folder first on the turn PATH, `Home.OrchDir`, C3-F5), the tray (`SupervisorHost`), `install.ps1`.

## 5. Capabilities and expectations

| Capability | Expected behaviour | Proof | Status |
|---|---|---|---|
| Stale tool check | Doctor fails after a newer source commit | `InstallTests.A_newer_change_in_the_source_fails_and_counts_the_commits` | works |
| Stale app check | Doctor fails after a newer `src/` commit | `InstallTests.An_installed_app_fails_after_a_newer_change_anywhere_in_src` | works |
| Supervisor command | First published copy wins | `InstallTests.The_supervisor_command_takes_the_first_published_copy` | works |
| Supervisor start, stop, status | Start waits until it answers; stop needs a record | `c7e4ec03` 2026-11-30 10:33 (start from a session) | works |
| Supervisor restart after a crash | Restart by itself | None: tray starts it only at its start (G1-4) | broken |
| Graceful stop | Turns end cleanly | `Kill(entireProcessTree)`; recovery resends | partial |
| One plugin copy | Doctor fails on two copies | `The_doctor_wants_exactly_one_orch_plugin` | works |
| HTTP mode | Store commands call the API | `StoreApiTests.Orch_reports_a_missing_supervisor_in_HTTP_mode` | works |
| Store migrate and upgrade | Copy, check, delete nothing | `StoreMoveTests`, `StoreUpgradeTests` | works |
| `join` takes the lease first | No second writer | `Join_takes_the_live_lease_so_the_supervisor_runs_no_turn_of_its_own_on_the_brief` | works (live check by T1, `c7e4ec03`) |
| Supervisor turns in auto mode | No refusal for calls that auto mode allows | Arguments test `ConsoleStartTests:107`; no `default`-mode supervisor refusal in transcripts after 2026-11-30 00:35 | works |
| Per-session permission mode | `permissions.mode bypass` gives `bypassPermissions` | No code reads it | broken |
| Install update | One command updates tray, supervisor, tool | `install.json` commit `ea1a2818` | works |
| Tool update while a session runs | Update succeeds | Fails: `orch watch` locks `.store` (`know-how.md` "The orch tool") | broken |
| Doctor permission check | Shows missing allow rules or trust | Not implemented | untested |

## 6. Problems

### Why the user gets many permission prompts

| # | Cause | Effect on the user | Source | State |
|---|---|---|---|---|
| P1 | Supervisor `-p` turns ran in mode `default` (`--setting-sources user`, no mode, no `defaultMode` in the user settings). A `-p` turn has no prompt window | Each `git`, `gh`, `curl`, write failed; children asked "This session needs approval for read-only commands" | `O1-orch.md` §1 (18 refusals R1-R3); transcripts `C--Dev`, version 2.1.332, mode `default` | Fixed by PR #115, installed 2026-11-30 00:24 UTC |
| P2 | `set_remote_control` with `enabled: false` triggers an app hook: "A hook requires confirmation". An allow rule does not stop it | One prompt for each archive of a child with Remote Control on: each archive turns Remote Control off first | F15 (`plan.md:594`), `commands.md` "Archive a child" step 2; transcripts 2026-11-29T20:20 | Open (provider limit) |
| P3 | The app adds a `session` field to app tool input. Auto mode then gives "no verdict" ("a hook changed this call's input"), then a classifier refusal | Prompts or refusals for `archive_session`, `move_sessions`, `set_remote_control`, `bind_pr` | F13; `O1-orch.md` §1(b); 9 `archive_session`, 5 `move_sessions` refusals in `C--Dev` 2026-11-29 | Allow rules added; `bind_pr` has no rule |
| P4 | Auto mode classifier refuses risky shell calls: `orch merge 114` [Destructive], `Stop-Process`, edit of `policy.json` [Undermining Oversight], `rm` of a backup | The session stops and asks the user; the plugin posts a `blocked` trace | transcripts `C--Dev` 2026-11-29/30 (`refusals.py` scan) | By design of auto mode |
| P5 | Each new repository folder asks for folder trust. No session can answer | A console child or a cloud start waits; the user runs `claude` in each folder by hand | R-F12, `know-how.md:165`, `:197`; `O2-old-setup.md`; `c7e4ec03` 10:47 | Open; doctor does not check it |
| P6 | Cross-session messages wait for approval when the two sessions have different mode classes (root `bypassPermissions`, child `auto`) | The user approves each held nudge | `O1-orch.md` §4 line 191; transcript "was approved and released" 2026-11-29T23 | Fixed: `crossSessionInbound: accept` |
| P7 | The allow list holds only read-only `git` and `gh`. Rule match is per sub-command: `cd X && ...`, PowerShell `;` chains, `git -C <dir>` do not match | In a mode with prompts, each compound or `-C` command asks: "This Bash command contains multiple operations. The following part requires approval" | `O1-orch.md` "Limits of this block"; 16 such refusals in `C--Dev` 2026-11-29 | Open |
| P8 | Writes outside the session folder, and edits of plugin hook files, need approval | Prompts for shared report folders (`C:\Dev\cleanup-review`) and for `plugin/hooks/*.ts` | `plan.md:304`; "The user doesn't want to proceed" on Write of `O1-orch.md` and `refusal.ts` (2026-11-29T23:59, 11-30T00:04) | Open; one path rule exists |
| P9 | `permissions.mode` (`auto`/`bypass`) is stored and checked but never read. `SettingArguments` and the app call hard-code `auto` | The user cannot give a child `bypassPermissions`, also when the root runs in bypass. User: "it seems we cant create childa witj bypass" (`3d932b76` 2026-11-29T23:18) | `SessionSettings.cs:90-91`; `ClaudeCodeProvider.cs:40`, `:219`; `decisions.md:126`; R-24 shows bypass works in `start_session` | Open (decision not done) |
| P10 | `--setting-sources user` drops project and local settings of the repository. With `ORCH_PLUGIN_DIR`, `project,local` drops the user allow list and `autoMode` | Allow rules of a repository do not apply to supervisor turns; a test supervisor has no user allow rules | `ClaudeCodeProvider.cs:37-40`, `decisions.md:9`, `:30` | Open |
| P11 | An imported session gets no mode flag (`--desktop` takes only `--resume`); an app child in auto showed `default` after its first turn | Possible child in `default` mode that prompts for each call. Not checked with an Opus child (R-F11) | R-1 to R-19, R-F1, R-F11 | Not verified |
| P12 | Cloud sessions run in the default mode; `setup.sh` writes settings only when no file exists | The user approves each command of a cloud worker | G-0.3 (`plan.md:1693`), `know-how.md:166` | Open |

### Other problems

| Problem | Effect on the user | Cause | Workaround today | Source |
|---|---|---|---|---|
| Supervisor down after a stop or crash | No ticks: no relay, no defaults, no turns | Tray starts it only at its own start; no service | `orch supervisor start` | G1-4; `c7e4ec03` 10:33 |
| Install kills running turns | A running turn stops | `taskkill /T /F` on all processes under the root | Recovery resends at the next start | `install.ps1:275-285` |
| Tool update fails while sessions run | `Access to the path ... is denied` | A running `orch watch` locks the tool `.store` folder | Update with no live session | `know-how.md` "The orch tool" |
| Each pack needs a new version | Update does nothing silently | `dotnet tool update` skips the same version | `-p:Version=<new>` | P1-F15 |
| Two plugin copies possible | Each tool registers two times | User settings hold `CLAUDE_CODE_PLUGIN_DIRS` to `C:/Dev/playground/session-orchestrator/plugin`, and `~/.claude/plugins/synced/orch` exists | Doctor check `plugin` | `~/.claude/settings.json`; `AGENTS.md`. Double load not verified |
| Supervisor inherits the environment of its starter | A supervisor started from a session carries `CLAUDE_CODE_*` variables and the host app id | `Process.Start` copies the environment; only `ORCH_STORE`, `ORCH_PORT` set | Start from the tray | `SupervisorHost.cs:70-79`, `commands.md` "A new engine session" |
| `install.ps1` reads `gh auth token` | Needs `gh` sign-in for the Umpire feed | GitHub Packages | `GITHUB_TOKEN` | `install.ps1:257` |
| Docs out of date | Wrong guidance | `know-how.md:123` says no `defaultMode`; `know-how.md:142` says the store default is `store/` | Read the settings file | `know-how.md` |
| Windows only | No install on Linux or macOS | `install.ps1`, `cmd.exe`, `.lnk` | Cloud `setup.sh` | `install.ps1` |

Provider limits that touch this module: `--desktop` takes no mode, settings or Remote Control flag (R-F1); `-p` ignores `--remote-control` (R-F5); `claude -p --cloud` is refused; auto mode refuses `bypassPermissions` in tests; `start_session` refused in Remote Control turns (R-23); the app keeps a session that is open on screen (no archive).

## 7. Keep or change

Keep:

- One CLI as the shell entry to the store, with prefix ids and exit codes 0, 1, 2. All parties use it, also old sessions with no plugin.
- The store choice rules (`ORCH_STORE`, `ORCH_URL`, start file for `join`). They let local, app and cloud sessions find one store.
- The supervisor as its own process with a record and a log for each port. A turn survives the exit of the tray.
- Staging, swap and an install record with the commit. A failed build changes nothing, and doctor shows a stale install.
- Templates and config bundled with the tool. The tool does not need the checkout.
- `orch doctor` as one setup check with ok/FAIL lines.
- An explicit permission mode on each engine start. Mode `default` in a `-p` turn fails silently (P1).
- The rule against silent blocks: a refused call becomes a question to the user.

Change or drop:

- Make the permission mode one setting that the provider reads for each start (`-p`, console, app call). Today `permissions.mode` is dead code (P9).
- Add doctor checks for the engine setup: `defaultMode`, the allow list, `autoMode`, folder trust of each repository, `crossSessionInbound`, two plugin copies. Today these cause most prompts and doctor shows none.
- Ship the allow list as a versioned file of the project, merged by the install, not by hand. The O1 block lived only in a report.
- Broaden allow rules by intent, not by exact command text: compound commands and `git -C` break exact rules (P7).
- Do not turn Remote Control off before archive if the provider adds a confirmation hook; or archive from the root only (P2).
- Run the supervisor as a service or a watched process with restart. The tray-only start leaves it down.
- Add a graceful stop endpoint, so stop and install do not kill turns.
- Drop the `dotnet run` source fallback in production; it builds and locks `bin/`.
- Give the supervisor process a clean environment, not the environment of its starter.
- Pass `--setting-sources user,project,local` or document why project rules must not apply (P10).
- Split `Program.cs` usage text from the command list; one table drives help and docs.

Open questions for the domain model:

1. Is "permission mode" a property of a session, of a session type (root, child, check), or of the host? Who may change it, and is `bypass` allowed for a child?
2. Is the engine setup (allow list, trust, mode, plugin copy) part of the orchestrator domain, or a provider fact that only doctor reads?
3. Is the supervisor a long-running service with its own lifecycle states (starting, up, down, restarting), and who owns its restart?
4. Which actions count as "routine" for the orchestrator (archive, group, Remote Control off, merge), and how does the design state them to the provider classifier?
5. Does the CLI stay the one entry for all parties, or does the plugin call the store API directly, with the CLI only for people?
