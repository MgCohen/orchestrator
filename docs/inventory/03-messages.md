# Messages and delivery

## 1. Purpose

This module moves typed envelopes (brief, question, plan, answer, review, report, update, message, notice, ack, failure) between the user, the supervisor and the sessions, through one event stream. It serves the root orchestrator session, its child sessions and the user inbox, and makes sure that each envelope gets an ack or an alarm. It exists because sessions cannot talk to each other directly, and a model turn is the only way to give a session new input.

**Main result for the domain model:** each deliverable envelope to a live session is one prompt, so one model turn (`plugin/hooks/deliver.ts:86-95`). The real store shows about **9 envelopes to the root for each child**, and about **6 envelopes to each child**. About half of the root envelopes carry a fact that the root already knows or that needs no act.

### 1.1 Message kinds: who sends, who gets, when, turn or not

"Turn" = the receiver starts a model turn. Live path: one prompt for each envelope. Not-live path: all open envelopes joined into one `claude -p` turn (`Supervisor.cs:280-300`). The rule is `FileStore.IsDeliverable` (`src/Orchestrator.Store/FileStore.cs:245`) and `EventKinds.Deliverable` (`src/Orchestrator.Core/Events/EventKinds.cs:53`).

| Kind | Sender | Receiver | When | Turn? | Value to receiver |
|---|---|---|---|---|---|
| `brief` | user (`orch new`), parent (`spawn_child`), supervisor (workflow) | the new session | Session start (`Messages.cs:74`) | Yes, child | High: the task |
| `question` | session (`ask_user`) | user (card) | Each question (`tools.ts:askUser`) | No (user card) | High |
| `question` forward | supervisor relay | parent | At once (`Supervisor.cs:103-123`) | Yes, parent | Medium: the user also sees a card for it |
| `plan` + forward | session (`plan`) | user card + parent forward | Each plan | Yes, parent | Medium |
| `answer` | user, parent (`mcp__orch__answer`), docs, policy, supervisor | the asking session | Each answer (`Messages.cs:111`) | Yes, child (unless `waitSeconds` or chat `answer:`) | High |
| `answer` forward | docs or policy answer | user (card, needs review) | Docs or default answer | No | Medium |
| `review` | user | session | Verdict on plan or default | Yes, child | High |
| `report` done/blocked | session (`report`) | user card (needs ack) | State change | No (user card) | High |
| `report` forward | supervisor relay | parent | End of the child turn, last report only (`Supervisor.Lifecycle.cs:244-267`) | Yes, parent | High |
| `report` working | session | user | Branch ready | No (not deliverable without needs) | Low |
| `update` | session (`update`) | user | Each step start or end | No (`EventKinds.cs:52`) | Low, UI tree only |
| `message` | user, parent, child, supervisor | session or user | `mcp__orch__send`, `orch send` | Yes if to a session | Varies |
| `message` lifecycle | supervisor (`ToUser`) | user (card, needs ack) | A parent notice for a root, or no live parent (`Supervisor.Lifecycle.cs:297`) | No | Low; one card for each session, newer one supersedes |
| `notice` | supervisor | session | See table 1.2 | **Yes** | Mostly low |
| `ack` | receiver | sender | Each delivery, user read, superseded | No | None to a model |
| `failure` | supervisor | user | Failed turns, no ack (`Failures.Report`) | No | Medium |
| `delivery.blocked` | supervisor | user + sender session | No ack after nudge (`Supervisor.cs:242-252`) | No: a trace kind with no template, so `IsDeliverable` is false | Low |
| `blocked` | plugin | user | Submit dropped, tool refused (`deliver.ts:51`) | No | Medium |
| traces (`session.*`, `turn.*`, `session.state`, `lease.*`) | plugin, supervisor | user, supervisor | Each row, turn, state step | No | None to a model |
| root check prompt | plugin (`check.ts`) | the root itself | Each 5 min, when a question is not shown yet | Yes, root | Low: the forward already gave the question |

Note on `delivery.blocked` to a sender: the kind is a trace, so `IsDeliverable` returns false. The sender gets no turn. The real store has 6 of them to children with no turn record (not verified in transcripts).

### 1.2 Notices (all start a turn in the receiver)

| Notice | Receiver | Trigger (code) | Value |
|---|---|---|---|
| `open-in-app` | new imported session | First turn, before the import (`Supervisor.cs:308`) | Technical: makes the transcript |
| `console-start` | new console child | First turn of a console child (`Supervisor.cs:337`) | Technical: the process prompt |
| `cloud-worker` | cloud child | First turn (`Supervisor.cs:349`) | High for a cloud child |
| `remote-control-self` | imported session | After the import (`Supervisor.cs:470`) | Technical: tool call only |
| `remote-control-child` | parent | 120 s with no Remote Control record (`Supervisor.Lifecycle.cs:165`) | Low |
| `question-closed` | parent | The child question has an answer, **also when the parent itself sent it** (`Supervisor.cs:137-141`) | Low: the parent often knows |
| `question-reminder` | parent | No default, 10 min then each hour (`Supervisor.cs:143-151`, `Runners.cs:46-47`) | Low to medium |
| `report-missing` | session | Enter forgotten (`Supervisor.Lifecycle.cs:154`) | Medium |
| `child-forgotten` | parent | Still forgotten after 15 min | Medium |
| `child-not-responding`, `child-responding` | parent | Enter and leave the state (`Supervisor.Lifecycle.cs:67-68`) | Low; the pair often comes together |
| `child-stopped`, `child-resumed` | parent | Enter and leave stopped | Low: the user or parent did it |
| `child-archived` | parent | Archive committed (`Supervisor.Lifecycle.cs:71`) | Low: the parent usually ran the archive |
| `child-archived-in-app` | parent | App archive, store not archived | Medium |
| `archive-reminder` | parent | Done 60 min, no PR, one time (`Supervisor.Lifecycle.cs:119-124`) | Low |
| `archive-child` | parent | App still shows an archived child (`Supervisor.Lifecycle.cs:96,137`) | Technical: app tool call |
| `archive-self` | session | Auto-archive request, live, in app (`Supervisor.Lifecycle.cs:79`) | Technical |
| `restart` | session | After the backoff of failed turns (`Supervisor.cs:263`) | Medium |
| `state-inferred` | parent | The fallback agent set a state (`Supervisor.Lifecycle.cs:366`) | Low |

A root has no parent. Each "parent" notice of a root goes to the user as a lifecycle `message` card, with the render `render/user-<kind>.md` (`Supervisor.Lifecycle.cs:273-280`).

### 1.3 Measured volume (real store, read-only)

Source: `%LOCALAPPDATA%\orch\store`, 2026-11-29 and 2026-11-30, 4089 events, 3 roots, 16 children. Script: scratchpad `inv03/count.py`.

| Flow | Count | For each child |
|---|---|---|
| Question forward to root | 26 | 1.6 |
| `question-closed` to root | 26 | 1.6 |
| Report forward to root (done 20, blocked 7, direct 1) | 28 | 1.75 |
| Message child to root | 11 | 0.7 |
| Plan forward to root | 3 | 0.2 |
| Other child notices to root (archived 11, not-responding 7, responding 7, reminder 7, archive-reminder 7, archive-child 3, archived-in-app 3, stopped 2, forgotten 1, resumed 1) | 49 | 3.1 |
| **All envelopes to the root, caused by a child** | **143** | **8.9** |
| Brief to child | 16 | 1.0 |
| Message root to child | 31 | 1.9 |
| Answer to child (user 23, policy 3) | 26 | 1.6 |
| Notices to child (archive-self 7, console-start 7, report-missing 4) | 18 | 1.1 |
| **All envelopes to children** | **91** | **5.7** |
| Lifecycle `message` cards to user | 30 | |
| `failure` to user | 21 | |
| `delivery.blocked` (user 13, child 6) | 19 | |
| `update` from children (no turn) | 18 | 1.1 |
| `restart` notices to roots | 7 | |

`session.input` rows (each row = one model prompt): roots 252 (user 81, other 171), children 105 (user 36, other 69). The plugin acked 72 notices with `by: live`, so the model saw each of them.

### 1.4 Turns for each child task (estimate)

Typical child: one question, one done report, archive by the root. Live path, one prompt for each envelope.

| Step | Child turns | Root turns |
|---|---|---|
| Opening notice (`console-start` or `open-in-app`) | 1 | 0 |
| Brief | 1 | 0 (the root spawned it in its own turn) |
| Child asks a question | 0 (in its own turn) | 1 (forward) |
| Root shows it, user answers in root, root calls `answer` | 0 | 1 (user turn) |
| Answer reaches child | 1 | 0 |
| `question-closed` to root | 0 | 1 (no new fact) |
| Root check (question not marked shown) | 0 | 0 to 1 |
| Report done, forward at turn end | 0 | 1 |
| Root archives the child; `child-archived` to root | 0 to 1 (`archive-self`) | 1 (no new fact) |
| Extra messages root to child (measured 1.9) | about 2 | about 1 (child replies) |
| Not-responding pair, reminders, archive-reminder (measured 1.3) | 0 | about 1.3 |
| **Total** | **about 5 to 6** | **about 7 to 9** |

With the measured counts: a child gets about 6 input turns (6.6 `session.input` rows, 2.3 of them typed by the user). The root gets about 9 turns for each child, and at least 3.5 of them carry a fact the root already knew or needs no act (`question-closed`, `child-archived`, `child-responding`, `archive-reminder`, `question-reminder`).

## 2. History

| Date | PR or commit | What changed | Why |
|---|---|---|---|
| 2026-11-16 | `e7b412a` | Seven message templates, session renders | One fixed text for each input |
| 2026-11-16 | `3aa7d18` | Question relay of a child to its parent and to the chat | The root must see child questions |
| 2026-11-16 | `4f4473b` | Reply templates, question reminders, close notices | The root lost track of open and closed questions |
| 2026-11-17 | `9bc4d6b` (PR #11) | All communication on the Stream API; deliverer joins envelopes into one prompt | One transport, nudge and ack (A1, A2) |
| 2026-11-17 | `8f30c27` | Report relay by subscription, at the real end of a turn (F5) | A child sent extra step reports in the middle of a turn |
| 2026-11-17 | `2a2155c` (PR #14) | Lifecycle state machine and its parent notices | Parent must know stop, archive, not responding |
| 2026-11-17 | `81d4a4e` | Opening turn `open-in-app` before the brief | The app imports only a session with a transcript |
| 2026-11-17 | `7ce3a91` | `decision` and `query` join into `question` | One question kind |
| 2026-11-18 | `ab25339` | User renders for parent notices of a root | A root is not a child (D, problem 2) |
| 2026-11-18 | `4066d19` (PR #48) | One `failure` thread for each session and reason | Too many failure cards (D, problem 4) |
| 2026-11-18 | `b9b2a19` (PR #54) | Console start with Remote Control, notice `console-start` | Child visible on web and phone |
| 2026-11-23 | `9cc3739` | Root check each 5 min (`check.ts`) | P1-F12: a root made its own cron to see child questions |
| 2026-11-23 | `95be2d7`, `31b6079` (PR #103) | `spawn_child` only spawn path; Workers sidebar group | One start path |
| 2026-11-29 | `b0b2e4b` (PR #115) | One prompt for each envelope (O1-4); `blocked` trace for refused tools | A joined batch reached the root as one message with many blocks |

Sessions that shaped it:

- `C--Dev-playground*` 2026-11-16 to 11-17: A1 communication design, A2 Stream API, B2 lifecycle (PRs #9, #11, #14).
- `C--Dev-playground*` 2026-11-18: D (problems 2 and 4: notice texts for a root, failure noise), C5 (`question-closed` for run-closed questions).
- `C--Dev-playground*` 2026-11-23: P1 policy review (P1-F12 root check).
- `C--Dev-playground*` 2026-11-29: O1 child limits and fixes (O1-4 batches, silent child blocks).
- `vsa*` and `wt-orch*` folders: real use with U1, U2, U3, D1, C1 to C3 children; these give the store counts above.

## 3. Decisions

| Decision | Reason | Source |
|---|---|---|
| One event stream; every party only posts, subscribes, queries, reads, nudges | One transport; a party never writes a file of another party | `docs/communication-design.html` (A1) |
| Each delivery gets an ack, or the watchdog alarms | No silent loss | A1, `docs/store.md` Watchdog |
| The ack is the truth; the cursor only marks the scan start | Cursor never passes an open envelope | `FileStore.cs:250-260` |
| A question and a plan go to the parent at once | The root must show them to the user | `3aa7d18`, `Supervisor.cs:101` |
| A report goes to the parent at the end of the turn, last one only | F5: extra step reports | `8f30c27`, finding F5 |
| A step end is an `update`, not a report; `update` is not a turn | Less noise to the parent | `orch-report` skill, `EventKinds.cs:52` |
| `report` refuses `done` while a question is open | Early done reports | `tools.ts:EARLY_DONE`, F5 refusal |
| Parent notices to a root become user `message` cards with `needs: ack` | Notice type goes only to a session | `decisions.md` 2026-11-17 B2 |
| One lifecycle card for each session; a new one supersedes | One card per change was noise | D, `Supervisor.Lifecycle.cs:297` |
| One `failure` thread for each session and reason | Failure noise | D, problem 4; PR #48 |
| Joined prompt for all envelopes (live path) | Fewer turns | `9bc4d6b`. **Reversed** in O1-4 (`b0b2e4b`): one prompt for each envelope |
| Not-live path still joins envelopes into one `claude -p` turn | Cost of a process start | `store.md` Subscriptions and delivery |
| Root check each 5 min | P1-F12 | `check.ts`, `9cc3739` |
| `question-closed` notice when a question closes; the supervisor also closes stale questions | The root status block must move the item | `4f4473b`; `decisions.md` C5 C3-F2 |
| Chat answer only with prefix `answer:` | A chat question must not close a question | PR #27, W2 |
| No click questions; free text only | User preference | `AGENTS.md`, store.md "Questions to the user" |

## 4. How it works

### Folder tree

```
templates/
  _spec/                 schemas for meta, view, mode, workflow; looks.json
  brief/ message/ question/ plan/ answer/ review/ report/ update/ notice/ ack/ failure/
    meta.json            purpose, from, to, needs, replies, card accept/refuse
    schema.json          body fields (required, dependentRequired)
    view.json            UI fields and looks
    render/*.md          text for a session: session.md, parent.md, <notice kind>.md, user-<kind>.md
src/Orchestrator.Supervisor/
  Supervisor.cs          Tick: question relay, question follow, docs check, default, watchdog, turn runner
  Supervisor.Lifecycle.cs state steps, parent notices, report relay, meta writer, ToUser
  Runners.cs             SupervisorOptions timers (reminders, retry, import wait)
  Recovery.cs            interrupted supervisor turns
src/Orchestrator.Store/
  Messages.cs            one post method for each user-side type (brief, send, answer, review, ack)
  Inbox.cs               user cards: accept and refuse post the reply type
plugin/hooks/
  deliver.ts             live deliverer: orch watch push, one prompt and one ack for each envelope
  stream.ts              TS post, ack, peer nudge, kind check
  events.ts              session.input, session.output, session.tool traces
  check.ts               root check each 5 min
plugin/skills/
  orch-messages          which tool for which type
  orch-report            when to report and when to update
  orch-reply             root reply formats: status block, question, reminder, closed
```

### Flow: one child task (live path)

```mermaid
sequenceDiagram
  participant R as Root
  participant S as Supervisor
  participant C as Child
  participant U as User inbox
  R->>S: spawn_child (brief)
  S->>C: console-start notice (turn 1)
  S->>C: brief via plugin (turn 2)
  C->>U: question card
  S->>R: question forward (root turn)
  R->>C: answer (child turn 3)
  S->>R: question-closed (root turn, no new fact)
  C->>U: report done card
  S->>R: report forward at turn end (root turn)
  R->>S: orch archive
  S->>C: archive-self (child turn 4)
  S->>R: child-archived (root turn, no new fact)
```

### Main logic

- **Tick** (`Supervisor.cs:64-84`), on a stream push or a timer: stop turns, `Relay`, meta updates, codes, `StepStates` (includes `RelayReports`), `ApplyPolicy`, `FollowQuestions`, then for each session `Watchdog` and `StartTurn`.
- **Deliverable** = brief, message, question, plan, answer, review, notice, and a report with `needs` or as a forward. An added kind is deliverable when its `meta.json` says it is a turn (`FileStore.cs:245`).
- **Live delivery** (`deliver.ts:65-103`): when idle, active, and no supervisor turn, list the open envelopes, submit one prompt each, ack each with `by: live`. A dropped submit posts one `blocked` to the user and tries again on the beat.
- **Not-live delivery** (`Supervisor.cs:269-422`): one `claude -p` turn with all open envelopes joined; ack `by: supervisor` after a good turn. Failures: backoff 5, 10, 20 min, then `restart` notice.
- **Watchdog** (`Supervisor.cs:210-236`): live, idle, no ack after `nudgeSeconds` (15): nudge. After `peerSeconds` (60) more: `delivery.blocked` and one `failure` `no-ack`.
- **Question follow** (`Supervisor.cs:127-153`): for each forwarded question, a `question-closed` notice when any answer exists; else reminders at 10 min and then each hour, only with no default timeout.
- **User inbox** (`Inbox.cs`, `store.md` User inbox): envelopes to the user with needs, minus replied or acked, newest of each thread. A child report card closes when the parent acks the forward.

Data written: `events/<day>/*.json`, `bodies/<day>/*.json`, `subscriptions/<party>/<name>.json`, `nudges/`, `claims/answer/<thread>`, `sessions/<id>/turn.json`, `forgotten.json`, `docs-checks/`.

### Contracts

| Calls | What |
|---|---|
| Lifecycle state machine (`Machine.Step`) | Gives state changes; this module turns them into notices |
| `ITurnRunner` / `IProvider` | Runs the `claude -p` turn |
| `IDocsChecker` | Docs check answer |
| `orch watch`, `orch decisions`, `orch answer`, `orch post` | Plugin side calls into the store |
| Engine `$.prompt.submit`, `$.session.send` | Plugin delivery and peer nudge |

| Called by | What |
|---|---|
| Plugin tools (`ask_user`, `plan`, `report`, `update`, `send`, `answer`, `spawn_child`) | Post envelopes |
| Web UI, tray, `orch inbox` | Read cards, accept, refuse |
| Workflow runner | Posts briefs, messages, questions |

## 5. Capabilities and expectations

| Capability | Expected behaviour | Proof | Status |
|---|---|---|---|
| Question relay | Child question to parent once, at once | `A_closed_question_sends_one_close_notice_to_the_parent` | works |
| Report relay | Last report of a turn to parent, at turn end | `Two_reports_in_one_turn_give_one_forward_to_the_parent_at_the_end_of_the_turn`, `A_done_report_of_a_child_goes_to_the_parent_once` | works |
| Report waits for live turn end | No forward mid-turn | `A_report_of_a_live_turn_waits_while_the_heartbeat_is_old_and_goes_when_the_lease_is_released` | works |
| Update is no turn | Update and working report not delivered | `An_update_to_the_user_and_a_working_report_are_not_deliveries` | works |
| Reminders | 10 min, then each hour, not with a default | `An_open_question_with_no_default_gets_reminders_at_the_set_times`, `A_question_that_the_policy_answers_later_gets_no_reminder` | works |
| Watchdog | Nudge, then one failure | `The_watchdog_nudges_a_live_idle_session_and_then_posts_one_failure` | works |
| Forgotten nudge | One nudge, then one parent notice | `A_forgotten_session_gets_one_nudge_then_its_parent_gets_one_notice` | works |
| Archive reminder | One reminder after one hour done | `A_done_child_that_is_not_archived_after_one_hour_gets_one_reminder_to_the_parent` | works |
| One prompt for each envelope | No joined batch at the root | O1-4, plugin 0.3.3 | works (live only) |
| Root check | Unshown question becomes a turn | `plugin/hooks/test/root-check.test.ts` | works; adds turns |
| Suppress notices the receiver caused | No `question-closed` when the parent answered; no `child-archived` when the parent archived | none | **missing** |
| Turn budget per child | Bounded, known turns | none | **untested** |
| `delivery.blocked` to sender | Sender learns of the block | Trace kind, not deliverable | partial (not verified) |

## 6. Problems

| Problem | Effect on the user | Cause | Workaround today | Source |
|---|---|---|---|---|
| Each envelope is one model turn | Root runs about 9 turns for each child; cost and screen noise | `deliver.ts:89` one prompt each (O1-4) | None | O1-4, store counts |
| `question-closed` after the parent itself answered | One empty root turn for each question (26 of 26 measured) | `FollowQuestions` ignores `by` and `via` (`Supervisor.cs:137`) | None | code |
| `child-archived` after the parent ran the archive | One empty root turn for each archive | `Act` notifies on every archive (`Supervisor.Lifecycle.cs:71`) | None | code |
| `child-not-responding` and `child-responding` pairs | Two root turns for a short fault (7 + 7 measured) | No debounce on the state edge | None | store counts |
| Question seen twice: forward to root and user card | User sees it in root chat and inbox; root turn to repeat it | Relay to parent plus card to user | User answers in either place | `store.md` Types |
| Root check adds turns | A root turn each 5 min while a question is unshown | `check.ts` | None | P1-F12 |
| Reminders to the root | Root turn at 10 min, then each hour, with no new fact | `FollowQuestions` | Give a default | `Runners.cs:46-47` |
| Technical notices as model turns | `open-in-app`, `console-start`, `remote-control-self`, `archive-self` spend a turn for one tool call | Engine needs a model for app tools | None | `decisions.md` S1 (Set, Archive through a model) |
| Two delivery paths with two batch rules | Live: one turn each; not live: one joined turn | History of O1-4 | None | `store.md` |
| Lifecycle cards for roots | 30 user cards, 21 failure cards in two days | Every parent notice of a root becomes a card | Superseded in the same thread | store counts |
| Provider: the engine queues later prompts | Turns run one after another; order with user typing not verified | `$.prompt.submit` | None | `deliver.ts:87` comment |
| Provider: stop latch | Engine refuses delivery until a person types | Claude Code app | `blocked` trace, user types | `FaultText` StopLatch |
| Provider: `-p` ignores `--remote-control` | Console start needs an extra opening turn | CLI 2.1.312, 2.1.325 | `console-start` notice | R-F5 |
| Provider: app tools only in a live model | Archive and Remote Control need a model turn | Claude Code app | Notices `archive-self`, `archive-child` | P1-F5 |
| Subscription late window 120 s | An envelope that arrives later than 120 s after its id time can be missed | Scan window | Sweep | `store.md` Subscriptions |

## 7. Keep or change

### Keep

- One stream, post plus ack, with a watchdog: no silent loss, and a full record.
- Typed envelopes from templates (`meta.json` from, to, needs, replies): one place for rules and UI cards.
- Report relay at turn end, last report only (F5): a proven noise filter.
- `update` is never a turn: the right split between progress and act.
- One card for each session and failure thread, with superseded acks: the user inbox stays small.
- First answer wins with a claim: safe between processes.
- `done` refused while a question is open.

### Change or drop

- Add a **turn budget**: a receiver gets a turn only when it must act. Make "starts a turn" a field of each kind or notice in `meta.json`, not a code list.
- **Drop** `question-closed` when the receiver itself sent the answer; else send it only when the receiver must update the user.
- **Drop** `child-archived`, `child-stopped`, `child-resumed` when the receiver caused them. Fold them into the next real turn as status data.
- **Debounce** `child-not-responding` and `child-responding`; send nothing when the fault clears in a short time.
- **Batch** low-value notices into one digest at the next real turn, on both paths. Use one rule for live and not-live delivery.
- **Drop** the root check, or make it read state only, with no turn, when the forward already reached the root.
- Move technical notices (`open-in-app`, `console-start`, `remote-control-*`, `archive-*`) behind the provider, so that they are not domain messages.
- Pick one place where the user sees a question: the root chat or the inbox, not both by default.

### Open questions

1. Must the root be a model at all for relay work, or can a status view replace most root turns?
2. Which events need a model act, and which are only status? Make this a domain rule for each kind.
3. Does a parent need to know facts that it caused (answer, archive, stop)?
4. Must live and not-live delivery batch in the same way?
5. What is the target turn budget for each child task (for example 3 child turns and 2 root turns)?
