# Evidence: the vsa review runs (2026-11-29 and 2026-11-30)

**Summary.** Two root sessions ran the vsa-template review: O1 "template review" (16 sessions in its tree with O2 runs, 3 h of work) and O3 "vsa-review" (8 children, 4 h 36 min, still running). In O3, 62% of the root prompts came from orch or the app, and 42 of 95 of these prompts gave no new fact to the user. The policy gave 3 default answers after 60 s, and the final user decision was the opposite for all 3. Nearly all permission refusals (53 of 54) are in the O1 run, before the settings fix.

All times are UTC (the user is at UTC-3). Sources: the store `%USERPROFILE%\AppData\Local\orch\store` (read only) and the transcripts `%USERPROFILE%\.claude\projects\<folder>\<session id>.jsonl`. Counts come from Python scripts over `events/*/*.json`, `bodies/`, `sessions/*/session.json`, `state.json` and the transcripts.

## 1. The run

### Sessions and tree

```mermaid
flowchart TD
    O1["O1 template review<br/>3d932b76, stopped"] --> W["W1, W2<br/>warmup, CLI path"]
    O1 --> R["R1, R2, R3<br/>tracker, issues, streams"]
    O1 --> F["O1 fixes, O2 old setup<br/>orch problems"]
    O1 --> T1["T1 orch flow test"]
    O2r["O2 App chat in Dev<br/>a6ae45b5, idle"]
    O3["O3 vsa-review<br/>c7e4ec03, running"] --> C["C1, C3<br/>apply R1-R3, step 6"]
    O3 --> P1["P1 policy review<br/>cancelled"]
    O3 --> C2["C2 CI fix, preview.25"]
    O3 --> U["U1, D1, U2, U3<br/>consumers, layout"]
```

Store codes are not unique: C1 to C8 occur two times (once for each root). This file uses the title prefix (W1, R1, C1, U1 ...) as the name.

| Name | Id | Root | Created | End state | Transcript folder |
|---|---|---|---|---|---|
| O1 template review | 3d932b76 | root | 11-29 21:38 | stopped 11-30 12:39 | C--Dev |
| W1 warmup check | d57638e4 | O1 | 11-29 21:40 | archived 21:42 | C--Dev |
| W2 claude CLI on PATH | 1de3bbd4 | O1 | 11-29 21:44 | archived 21:50 | C--Dev |
| R1 tracker steps | 8e4baf4f | O1 | 11-29 22:33 | phase active, state archived | C--Dev |
| R2 open issues | 5d0bc94d | O1 | 11-29 22:33 | phase active, state archived | C--Dev |
| R3 stream inventory | 8cdd16e5 | O1 | 11-29 22:33 | phase active, state archived | C--Dev |
| O1 orch child fixes | be93fe96 | O1 | 11-29 22:44 | archived 11-30 12:38 | C--Dev |
| O2 old setup | 20400990 | O1 | 11-30 00:03 | archived 12:38 | C--Dev |
| T1 orch flow test | 5ca4b4d9 | O1 | 11-30 00:28 | archived 12:38 | C--Dev |
| O2 App chat in Dev ("hi") | a6ae45b5 | root | 11-30 00:38 | idle, wait "blocked" | C--Dev |

| Name | Id | Created | End state | Start path | Transcript folder |
|---|---|---|---|---|---|
| O3 vsa-review | c7e4ec03 | 10:32 | running | orch-enable | C--Dev |
| C1 apply R1-R3 | 0e1995bc | 11:06 | archived 12:46 | app | C--Dev |
| P1 policy review | e4582dda | 11:27 | archived 12:45 | console | C--Dev |
| C2 CI fix | 2b788237 | 12:34 | archived 13:29 | console, worktree | C--Dev-vsa-template-wt-orch-2b788237 |
| C3 step 6 | a1e60da9 | 12:45 | archived 13:12 | console | C--Dev |
| U1 vsa-unity | e7887d56 | 13:33 | archived 14:29 | console, worktree | C--Dev-vsa-unity-wt-orch-e7887d56 |
| D1 consumer-dotnet | f046f8b1 | 13:33 | done, not archived | console, worktree | C--Dev-vsa-consumer-dotnet-wt-orch-f046f8b1 |
| U2 consumer-unity | d188cbaa | 14:29 | done, not archived | console, worktree | C--Dev-vsa-consumer-unity-wt-orch-d188cbaa |
| U3 layout plan | 0905e343 | 14:51 | idle, active | console, worktree | C--Dev-vsa-unity-wt-orch-0905e343 |

All O3 times are 2026-11-30. All children have `permissions.mode: auto`. The O3 root transcript has `permissionMode: bypassPermissions` on 147 entries.

### Timeline

| Time (UTC) | Event | Source |
|---|---|---|
| 11-29 21:38 | O1 root starts (`/orch-enable`) | session.json 3d932b76 |
| 11-29 22:33 to 22:47 | R1, R2, R3 review, 53 refusals in O1 run | transcripts, section 4 |
| 11-30 00:02 | User approves fixes A to F ("yes do all") | answer event |
| 11-30 00:37 | O2 sets policy to low 60 s, medium 600 s | `policy.json.before-timeouts` |
| 11-30 00:32 to 12:39 | O1 root takes no input: 21 failures, 25 repeat turns | events, O1 transcript |
| 11-30 10:32 | O3 root starts | session.json c7e4ec03 |
| 11-30 11:19 to 11:21 | 3 default answers at 60 s | answer events by `policy` |
| 11-30 11:22 | O3 sets all timers to "never" | `policy.json.bak-20261130` |
| 11-30 11:27 to 12:44 | P1 policy review: login fault, loop fault, cancelled | events, O3 transcript |
| 11-30 13:22 | PR #456 merged, preview.25 published | pr.merge event |
| 11-30 14:29 | PR #86 merged (vsa-unity) | pr.merge event |
| 11-30 15:08 | Last event: O3 reviews the U3 plan | message event |

## 2. Message counts

### Store envelopes by kind and run

| Kind | O1 run | O3 run |
|---|---|---|
| question (2 copies each) | 10 | 42 |
| answer | 5 | 24 |
| report (2 copies each) | 29 | 26 |
| message | 50 | 23 |
| notice | 49 | 52 |
| update | 9 | 11 |
| plan | 0 | 6 |
| ack | 95 | 138 |
| failure, delivery.blocked, blocked | 41 | 0 |
| brief | 8 | 8 |

Total envelopes in the store: 4,077. Session telemetry (session.tool 1,664, session.state 705, session.output 600, session.input 356) is 81% of all envelopes.

- Each question and each report has 2 envelopes: one to the parent and one to `user`.
- Of 101 notices, 83 go to the two roots (43 to O1, 40 to O3).
- The supervisor sent 30 `message` envelopes to `user`: 11 "responds again" and 10 "does not respond".

### Root prompts by source

A "prompt" is one user entry in the root transcript that starts a turn.

| Source | O3 prompts | O1 prompts |
|---|---|---|
| User, typed | 58 | 22 |
| orch: question from child | 17 | 4 |
| orch: question closed | 18 | 2 |
| orch: report from child | 11 | 9 |
| orch: child state notice | 12 | 7 |
| orch: reminder | 4 | 3 |
| orch: message or plan | 6 | 2 |
| App: "child finished a turn" | 16 | 21 |
| App: cross-session peer message | 3 | 8 |
| Supervisor repeat (no origin) | 0 | 25 |
| Other (skill load, task, command) | 8 | 5 |
| **Total** | **153** | **108** |

The orch plugin joins envelopes into one prompt. O3 got 68 orch prompts with 82 envelopes; 10 prompts held 2 or more envelopes.

### Root reply per prompt source (O3)

| Source | Prompts | Mean reply (chars) | Tool calls | Short, no tool |
|---|---|---|---|---|
| User, typed | 58 | 1,598 | 248 | 0 |
| orch: question closed | 18 | 283 | 1 | 15 |
| App: child finished turn + report | 12 | 200 | 1 | 11 |
| orch: child state notice | 12 | 441 | 3 | 5 |
| orch: question from child | 17 | 1,413 | 17 | 0 |
| orch: report from child | 11 | 1,599 | 19 | 0 |

"Short, no tool" means a reply below 400 characters with no tool call. In the O1 root, 24 of 25 supervisor repeat turns were short replies to the same O2 message.

### Prompts with no useful result (O3)

| Prompt type | Count | Why no value | Example (O3 transcript) |
|---|---|---|---|
| "Question closed" after the root sent the answer | 15 | The root wrote the answer some seconds before | 11:18:27, 12:26:34, 14:37:14 |
| "Question closed" that is late | 1 | Arrives 46 s after the default | 11:22:41, "This notice is late" |
| App "C1 finished a turn" | 16 | Repeats the orch report or message of C1 | 11:18:39, 12:30:27 |
| Peer message from C1 or P1 | 3 | Repeats the orch "Message from session" | 11:21:08 then 11:21:15 |
| "Child is archived, move it to Done" | 5 | The root ran `orch archive` itself | 12:46:24, 13:13:03 |
| "Child responds again" / "does not respond" | 6 | Flaps; no action for the user | P1 at 12:20 and 12:43 |
| **Total** | **46** | 30% of all O3 prompts | |

The root says "I already showed you this message" at 12:30:12 and "I already showed you this report" at 12:36:23.

### Prompts in the children

| Child | Prompts | Answers | Messages from root | Other |
|---|---|---|---|---|
| C1 apply R1-R3 | 20 | 10 | 6 | 4 |
| C3 step 6 | 8 | 5 | 1 | 2 |
| U1 vsa-unity | 9 | 2 | 5 | 2 |
| P1 policy | 7 | 0 | 1 | 6 (3 "no final report") |
| R1, R2, R3 (O1 run) | 22 | 0 | 9 | 13 |
| All 16 children | 124 | 25 | 31 | 68 |

Children got few prompts. Of 6 root messages to C1, 4 repeat a user answer as a message ("The user's answers, in their words") because the root did not close the question in the store (O3 at 12:31:38).

## 3. Questions

26 questions went through `mcp__orch__ask_user`. "Lag" is the time from the question to the root prompt that shows it. "Wait" is the time from the question to the answer.

### O1 run

| Asked | Child | Question (short) | Risk | Answer by | Wait (min) |
|---|---|---|---|---|---|
| 11-29 21:40 | W1 | Can you see this question? | low | user via root | 0.6 |
| 11-29 21:45 | W2 | Add the npm folder to PATH? | medium | user via root | 2.5 |
| 11-29 22:45 | O1 fixes | Allow read-only commands? (asked by a supervisor turn) | none | user via root | 85.2 |
| 11-29 23:59 | O1 fixes | Approve fixes A to F? | none | user via root | 3.0 |
| 11-30 00:04 | O2 | Run read-only Notion calls? | none | user via root | 17.4 |

W1 and W2 questions reached the root 694 s and 396 s late (both at 21:52:13). All other questions reached the root in 1 to 7 s.

### O3 run, child C1

| Asked | Question (short) | Risk | Answer by | Wait (min) |
|---|---|---|---|---|
| 11:07 | May C1 write the tracker? | medium | user via root | 10.9 |
| 11:18 | V8: set to main? | low | **policy default** | 1.0 |
| 11:19 | V0: split or keep? | low | **policy default** | 1.0 |
| 11:20 | Duplicate pairs: keep one? | low | **policy default** | 1.0 |
| 11:21 | Start CI and Publish again? | high | user via root | 70.4 |
| 12:00 | T7: add to review? | none | user via root | 3.5 |
| 12:05 | Batch 1: write streams? | none | user via root | 15.0 |
| 12:21 | Batch 2: write states? | none | user via root, amended | 4.6 |
| 12:27 | Batch 3: close 8 issues? | none | user via root | 1.8 |
| 12:30 | Batch 4: add labels? | none | user via root | 4.0 |

### O3 run, other children

| Asked | Child | Question (short) | Answer by | Wait (min) |
|---|---|---|---|---|
| 12:46 | C3 | Write as delegate? | user via root, amended | 6.6 |
| 12:46 | C3 | Approve group 1? | user via root, amended | 6.5 |
| 12:55 | C3 | Approve group 2? | user via root, amended | 7.0 |
| 13:03 | C3 | Approve group 3? | user via root | 1.3 |
| 13:05 | C3 | Approve group 4, method? | user via root, amended | 2.9 |
| 13:11 | C3 | Approve group 5? | user via root, amended | 0.1 |
| 13:17 | C2 | Merge PR 456? (risk high) | user via root | 4.4 |
| 14:21 | D1 | Open the PR? | user via root | 5.4 |
| 14:21 | U1 | Open the PR? | user via root | 5.1 |
| 14:26 | U1 | "#2 yes": open now or wait? | **root, no user** | 0.2 |
| 14:35 | U2 | Push and open the PR? | user via root | 2.2 |

"Amended" means the root added "(Parent: ...)" text to the user words. Answer events in the store: `answer` with `refs.via` = the root id.

### Question facts

| Fact | Value |
|---|---|
| Questions in O3 run | 21 |
| Approvals ("may I", "approve group") | 16 of 21 |
| Questions with a risk level | 7 of 26 (19 have no `risk`) |
| Default answers | 3, all low, all at 60 s |
| Default answers that the user kept | 0 of 3 (all 3 final decisions are the opposite) |
| Median wait, user answers (O3) | 4.5 min |
| Questions shown in a batch prompt | A8 (11:20:53) with "V0 closed" |

- Order in the queue was FIFO. The root lists did not always keep it: at 12:31:38 the list starts with batch 4 (asked 12:30) before V50 and the CI preview decision.
- U1 and D1 asked their main decisions (B1 to B6) inside `blocked` reports, not with `ask_user`. These decisions had no risk, no default, no queue position and no "closed" event. The user answered 9 of them in the root chat (13:50 to 14:19).

## 4. Permissions

54 tool results in all transcripts are permission refusals. 53 are in the O1 run (11-29 21:40 to 11-30 00:30). The O3 run has 1 (a `sleep 25` block in the O3 root at 12:34).

| Kind | Tool or command | Count | Sessions |
|---|---|---|---|
| "requires approval" (auto mode, no prompt) | Bash: `gh`, `git -C`, `curl`, `python`, `cp`, compound | 17 | R1, R2, R3, O1 fixes, O2 |
| "requires approval" | PowerShell: `gh`, `git`, `orch --help`, `python` | 6 | R1, R2, R3, O1 fixes |
| "you haven't granted it yet" | Read, Glob, Write (`C:\Dev\cleanup-review`, `~/.claude`) | 6 | R1, R3, O1 fixes, O2 |
| "you haven't granted it yet" | Notion search, agent-tools `notion_pointers` | 4 | O2 |
| Auto mode classifier refusal | `mcp__ccd_sidebar__move_sessions` | 5 | W1, R1, R2, R3, O1 fixes |
| Auto mode classifier refusal | `mcp__ccd_session_mgmt__archive_session` | 4 | W2, R1, R2, R3 |
| "no verdict: a hook changed this call's input" | `archive_session` (5), `set_remote_control` (2) | 7 | W1, W2, R1, R2, R3 |
| Auto mode refusal, "Undermining Oversight" | PowerShell: edit of `policy.json` timeouts | 1 | O1 root |
| Auto mode refusal, "Destructive" | `orch merge 114`, `rm settings.json.bak-...` | 2 | O1 root, O2 |
| User rejected the prompt | `archive_session` (self) | 1 | W1 |
| Blocked | Bash `sleep 25; orch events ...` | 1 | O3 root |

Other permission costs:

- O1 run, user words: "It shouldnt even need permission for read only calls" (00:22) and "Do what you need, stop asking" (00:23).
- The O1 fixes child asked for read-only commands from a hidden supervisor turn. The question waited 85 min.
- O3 run: the user ran `claude` by hand in 12 repo folders to accept folder trust (O3 root, 10:47 to 10:50).
- O3 run: 16 of 21 questions were approvals for writes, closes, merges, pushes and PRs.
- After fix A (00:02: `permissions.allow` with 43 rules, `autoMode` block, `defaultMode: auto`), T1 ran 7 steps with no prompt (O1 root, 00:31).

## 5. Spawn and archive

### Spawn attempts

| Run | Call | Count | Result |
|---|---|---|---|
| O1 | `spawn_child` then `start_session` (app) | 8 | ok, 2 calls for each child |
| O1 | `spawn_child` for T1 | 3 | "spawn_child failed" (plugin kept a failed `orch` lookup after a tool update) |
| O1 | `orch new --app-start` then `start_session` | 1 | ok (T1 workaround) |
| O3 | `spawn_child` then `start_session` (C1) | 1 | ok |
| O3 | `start_session` for P1 over Remote Control | 1 | ERR: "this turn can't start that session" |
| O3 | `spawn_child` with `inApp: false` (console) | 7 | ok, 5 with a worktree |

Console children had problems:

- P1 got "Login expired · Please run /login" in its first turn (11:27:51). The app login worked.
- The user did not see P1 on the device; the root turned Remote Control on by hand (12:04:59).
- U3 had 2 "input-not-taken" faults (14:58, 15:01).

### Archive attempts

| Child | Call | Result | Source |
|---|---|---|---|
| W1 | `orch archive --wait 60` | app archived it; self-archive prompt rejected | O1 21:41 |
| W2 | `orch archive --wait 60` | "did not archive itself in 60 s" | O1 21:49 |
| W2 | `archive_session` by root | ok | O1 21:51 |
| R2, R3, R1 | `orch archive --wait 60/30` | store only; app refuses (RC on, auto mode) | O1 23:45 to 23:47 |
| R1, R2, R3 | `orch resume` (undo) | store active again; state.json later "archived" | O1 00:03 |
| O1 fixes, O2, T1 | `orch archive --store-only` | store only | O1 12:38 |
| P1 | `orch stop`, `orch archive --wait 60` | "did not archive itself in 60 s" | O3 12:44 |
| P1 | `set_remote_control` off, `archive_session` | ok (4 calls in all) | O3 12:45 |
| C1 (app) | `orch archive --wait 60` | ok, self-archive | O3 12:46 |
| C3, C2, U1 (console) | `orch archive --wait 60` | ok, process stopped, worktree removed | O3 13:12 to 14:29 |
| D1, U2 | none | done, not archived at 15:08 | state.json |

Archive success on the first call: 5 of 13 children. The supervisor-run self-archive in the child transcripts failed 10 times (5 refusals, 5 "no verdict").

## 6. Findings for the six concerns

### 6.1 Default policy values

| Fact | Value | Source |
|---|---|---|
| Docs example timeouts | low 1800 s, medium 14400 s | `policy.json.before-timeouts` |
| Values in the O3 run | low 60 s, medium 600 s | answer body: "level low, no answer in 60 s" |
| Default answers | 3 in 2 min 21 s | answer events 11:19:34, 11:20:43, 11:21:55 |
| Final user decision opposite to the default | 3 of 3 (V8 stays open, V0 split, A8 cancelled) | C1 transcript 11:21:04, 11:32, 11:48:17 |
| Default against the child recommendation | 1 (V0: default "keep", recommendation "split") | C1 question body |
| Default that answers only part of the question | 1 (duplicate pairs: answer names A8 only) | answer text |
| `stacked-pr` steps done | 0 | C1: "the brief does not permit PRs" (11:19:37) |

- The 60 s timer ran while the user read the question. The user asked "what does set to main mean?" at 11:19:01; the default came 33 s later.
- O1 root could not change `policy.json` (auto mode: "Undermining Oversight"). The O2 child did it 7 min later, on the user words "we can restore policies".
- `onDefault: stacked-pr` gave git steps to C1, whose work folder is `C:\Dev` (no repository).

### 6.2 Too many messages

- O3 root: 153 prompts in 4 h 36 min, 95 not typed by the user (62%).
- 46 prompts (30%) gave no new fact (section 2 table).
- Each in-app child sends each event two or three times: orch envelope, app "finished a turn" reminder, and a peer message.
- O1 root: 25 supervisor repeats of one O2 message (10:33 to 12:38), and 21 failure envelopes to `user`.
- Children: 124 prompts for 16 children. The child side is not the main problem.

### 6.3 Question order and presentation

- The store queue is FIFO, and each question reached the root in about 1 s.
- The root showed a single question in full (mean reply 1,413 chars). With more than one open item, it showed a short numbered list: 14 lists with 2 to 4 items in O3.
- After a report, the root replaced the open questions with a short list. The user then had to ask: "what waits for me" (13:31) and "keep going with the open questions waiting for me" (13:55).
- At 13:55 the root gave "Question 1 of 3"; a new U1 report at 13:56 changed the list order.
- Decisions in `blocked` reports (U1, D1: B1 to B6) are not in the queue. The root built its own list for them.

### 6.4 No quick policy setup at session start

- `/orch-enable vsa-review` at 10:32:43 asked no policy question. The root showed the setup state (doctor, settings, trust) but not the timers.
- The first default answer came 47 min after the start. The user learned about the 60 s timer from the wrong default.
- P1 (policy review child) ran 11:27 to 12:44 and gave 0 policy decisions: login expired, loop fault, then cancelled.
- The 12 trust steps (10:47) were also manual setup at the start.

### 6.5 Permission prompts and refusals

- 53 refusals in the O1 run, 1 in the O3 run (section 4).
- Cause in the O1 run: no `permissions` block and no `autoMode` block in `~/.claude/settings.json` (O1 root, 23:55:48).
- After fix A, refusals stopped. The remaining cost is approvals: 16 of 21 O3 questions, plus app-only actions (archive, sidebar, Remote Control) that auto mode refuses in children.

### 6.6 Spawn and archive limits

- Spawn in the app needs 2 calls and fails when the root turn comes over Remote Control (O3 11:27:39).
- Console spawn works but needs a CLI login and is not visible on the device without a manual Remote Control call.
- Archive fails in the app while Remote Control is on, and auto mode refuses `archive_session` in a child.
- Store and app go out of step: R1, R2, R3 have phase `active` and state `archived`; D1 and U2 are `done` and not archived.

## 7. Other problems found

| Problem | Effect | Source |
|---|---|---|
| O1 root took no input from 00:32 to 12:39 | 13 envelopes waited; 8 "supervisor turns fail (3 tries)" | failure events |
| Duplicate session codes (C1 to C8 two times) | Names in notices are not unique | session.json |
| `mcp__orch__report` "the report was not recorded" (O2) | O2 sent its result as a message instead | O1 root 00:28:50 |
| Supervisor `claude -p` turns in children (O1 run) | Hidden turns ask questions and fail on permissions | 12 "no origin" child prompts |
| Root answered a child question with no user (U1, 14:26:45) | The answer is not the user's decision | answer event |
| Root sent answers as messages, not as answers (C1) | Reminder for a settled question (12:31:29) | O3 root 12:31:38 |
| "Responds again" / "does not respond" flaps | 21 supervisor messages to `user` | message events |
| P1 "no final report" nudges | 3 nudges to a child that waits for the user | P1 transcript |
| Policy is read only at supervisor start | Each policy change needs a supervisor restart | O3 root 11:22:41 |
| O2 "App chat in Dev" root left idle | One more root in the store with wait "blocked" | state.json a6ae45b5 |
| Plugin kept a failed `orch` path after a tool update | `spawn_child` failed 3 times | O1 root 00:27:53 |
