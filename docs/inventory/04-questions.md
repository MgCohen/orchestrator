# Questions, policy and decisions

## 1. Purpose

This module lets a session ask a question, gets an answer from the user, the docs or the policy, and records the result. It serves the sessions that need a choice, and the user who answers in free text, often from the phone. It exists so that work does not stop while the user is away, and so that each answer that the user did not give stays apart for a later review.

Terms in this file:

| Term | Meaning |
|---|---|
| question | The envelope `question` from a session. Its thread id is the question id (old name: decision id, `toolu_...`) |
| answer | The first envelope `answer` in the thread that is not a forward. `by` = `user`, `docs`, `policy` or `supervisor` |
| default answer | An answer `by: policy`: the `defaultOption` after the level timeout |
| docs answer | An answer `by: docs`: a read-only model call found the answer in the project docs |
| review | The verdict of the user on a default answer or a plan: `approve`, `change`, `refuse` |
| decision version | One branch and one PR of one default answer, in `stack/<question id>.json` |

## 2. History

| Date | PR or commit | What changed | Why |
|---|---|---|---|
| 2026-11-15 | spike (TS supervisor, `docs/plan.md` S4, S4b, S8) | `ask_user` in the mod: blocking wait, then non-blocking PENDING with the answer as an inbox turn | A tool cannot wait hours; no process must wait for the user |
| 2026-11-15 | spike, "no click questions" | `AskUserQuestion` redirect removed; deny rule in user settings; plugin refuses the tool | The user answers by voice and free text |
| 2026-11-15 | spike P3 (`docs/plan.md` lines 211-219) | Configurable policy: levels, timeouts, docs check, `onDefault`; stacked branch `orch/decision-<id>` | An unanswered low-risk question gets a default and a record |
| 2026-11-16 | `a2bab3c`, `e7b412a` | Port to .NET: `Policy`, `DefaultRule`, `DocsChecker`, seven templates and their renders | The C# port of the TS supervisor |
| 2026-11-16 | `62acbbb`, `f2c9a43` | `orch decision start/pr/ready`, `orch stack rebase/close`, decision versions `-v2` | The PR stack test (M1) runs on `orch` commands, not on prompts |
| 2026-11-16 | `63aad31` | `orch merge` refuses a merge that carries an unapproved default; hook denies `gh pr merge` | M5 run merged PR #3 with two unreviewed defaults (`docs/plan.md` line 382) |
| 2026-11-16 | `3aa7d18`, `4f4473b` | Relay of a child question to the parent; `question-closed` and `question-reminder` notices; skill `orch-reply` | F3, F11, F12: the root did not see child questions or their close |
| 2026-11-16 | commit `b967593` (F10) | `orch answer` refuses a question that has an answer | A user answer replaced a default answer and the record was lost |
| 2026-11-17 | `d642589` (A3-5) | `defaultAt` on each inbox card | The UI must show when the default applies |
| 2026-11-17 | `7ce3a91`, PR #19 (Q1) | Kinds `decision` and `query` join into one kind `question`. `dependentRequired: defaultOption → risk` | User decision A3-7: one message shape |
| 2026-11-17 | `d81ba6e`, PR #27 | A chat line answers only with the prefix `answer:` | W5: a new chat question closed an unrelated open question |
| 2026-11-17 | `9bc4d6b` | All communication moves to the Stream API; `answers/`, `decisions/`, `reviews/` folders removed | One event stream; the ledger is a query |
| 2026-11-18 | `35d759b` (F2) | Templates and modes on `IRepository`; mode presets `auto`, `ask`, `approve`, `chat` | S1/S2 mode design |
| 2026-11-18 | `a3ad183` (C3-F2) | A workflow run closes its stale questions (answer `by: supervisor`) | A stale question blocked a later done report |
| 2026-11-18 | `f56fa38` (C3-F4) | CLI and store texts say "question", not "decision" | C1 term decision: "decision" is not a separate term |
| 2026-11-23 | PRs #84 to #102 | A real run made a stack of 18 default decision PRs (low timeout 60 s) | First real use of `stacked-pr` |
| 2026-11-25 | user memory `question-queue-fifo.md` | Root shows child questions as one FIFO queue | The user never reached the P questions: each V2 answer made a new V2 question that went first |
| 2026-11-29 | PR #112 | The 18 default PRs merged in one batch, in about 2 minutes | Clean-up of old orchestrator branches |
| 2026-11-30 | real store `policy.json` | All `timeoutSeconds` set to `null` | The 60 s timer answered three questions of child C1 while the user read them |

Sessions and discussions:

- `C--Dev-playground` (2026-11-15 to 2026-11-18): build sessions. Spike P3, M1 stack test, F10 to F12, Q1, W5 and W6. Results are in `docs/plan.md`.
- `C--Dev/3d932b76...` and `C--Dev/20400990...` (2026-11-29): O2 restored the old timeouts (low 60 s, medium 600 s). Backup `policy.json.before-timeouts`.
- `C--Dev/c7e4ec03...` (2026-11-30): the user said "something is wrong here - i asked you for more context, and then you set it as closed?". Then "hold all timers now". The root set all timeouts to `null`. Backup `policy.json.bak-20261130`.
- `C--Dev/e4582dda...` (2026-11-30): a chat child goes through the policy with the user, one section at a time. Its brief proposes "a question that the user is reading should stop its timer".
- 2026-11-25 (transcript not on this computer): the FIFO rule for the root queue.

## 3. Decisions

| Decision | Reason | Source |
|---|---|---|
| No click questions. The options are suggestions; the user answers in free text | The user dictates by voice | `AGENTS.md` Rules; `docs/plan.md` "Change: no click questions" |
| `ask_user` is non-blocking by default (`waitSeconds: 0` returns PENDING) | No process waits for the user | `docs/plan.md` S4b |
| `waitSeconds` max 580 | Hook budget: `$.process.run` max 600 000 ms | `templates/question/schema.json`; `docs/plan.md` S4c |
| Levels are data: any number, ordered from least to most strict. An unknown level is the last level | The model picks a level from its `description` | `Policy.cs:55` (`LevelOf`); `docs/store.md` "Decision policy" |
| A question with no `risk` is a facts question (`query`) with level `high`: no docs check, no default | One kind for choice and facts (Q1) | `FileStore.cs:146` (`Risk = risk ?? "high"`); `docs/store.md` |
| `defaultOption` requires `risk` | A default with no level has no timeout rule | `question/schema.json` `dependentRequired` |
| `high` never times out and has no docs check | Hard to undo, or an effect outside the repository | `config/policy.default.json` |
| The docs check is one read-only `claude -p` call (Read, Glob, Grep, 12 turns, no session persistence) | Read-only; no new sessions in the app list | `docs/decisions.md` 2026-11-16; `ClaudeCodeProvider.cs:154` |
| A docs or policy answer gets a forward to the user with `needs: review` | The user reviews each answer that the user did not give | `Messages.cs:119` |
| The first answer wins. A second answer is refused | F10: a user answer erased the default record | `EventStream.cs:189-208` |
| `onDefault: stacked-pr` (default), `commit` or `none` | Keep each default apart, so the user can approve or refuse it alone | `answer/render/note-default-*.md` |
| One branch for each default: `orch/decision-<id>`, on top of the current branch. A refuse plans `-v2` | Each PR shows one decision | `Stack.cs`; `docs/decisions.md` "Where are the PR texts?" |
| Never delete a decision branch | A refused branch stays for reference | `orch-stack/SKILL.md` |
| `orch merge` enforces the review in code. `allowDefaults` on the session or a parent permits the merge; `spawn_child` cannot set it | User picked option 2: "a merge follows rules that we define, not the choice of an agent" | `docs/decisions.md` 2026-11-16; `MergeGuard.cs` |
| `orch merge` finds carried versions by `git merge-base --is-ancestor`, over all sessions | Works for decision PRs and work PRs on top, with no PR chain in the store | `docs/decisions.md` 2026-11-16 |
| Chat answer only with the prefix `answer:`, and only when one question is open | W5: a free chat line closed the wrong question | PR #27; `tools.ts:232-251`; `DecisionCommands.cs:37` |
| "decision" is not a separate term; it is a question | User decision C1 | `docs/decisions.md` 2026-11-17 |
| Reminders: first after 10 min, then each hour, only for a question with no default that will apply | F11 | `Runners.cs:46-47`; `Supervisor.cs:143` |
| Default timeouts 1800 s and 14400 s in the shipped policy | Long enough for a user who is away | `config/policy.default.json` |
| REVERSED in practice: real store now has `timeoutSeconds: null` on all levels | The timer runs while the user reads or asks for more context | Real store `policy.json`, 2026-11-30 |
| Root shows child questions as one FIFO queue, oldest first | The user never reached old questions | User memory only, not in a skill or code |

## 4. How it works

### Folder tree

```
templates/
├─ question/            the question template
│  ├─ schema.json       fields; question required; defaultOption needs risk; waitSeconds 0..580
│  ├─ meta.json         from session, to user or session; needs answer; card accept = defaultOption
│  ├─ view.json         card look: risk pill, default, options as chips
│  ├─ render.md         the question text
│  └─ render/           parent.md (relay to the parent), pr-title.md, pr-body.md, pr-close.md, pr-close-above.md
├─ answer/
│  ├─ schema.json       decision, text, by (user, docs, policy, supervisor), source, reason, onDefault
│  ├─ meta.json         needs review; card accept = review approve
│  └─ render/           session.md ("Answer to question ..."), tool.md ("ANSWER: ..."), note-docs.md, note-default-{stacked-pr,commit,none}.md
├─ review/
│  ├─ schema.json       decision, verdict, text, version, branch, base, nextBranch, target (decision or plan)
│  └─ render/           approve.md, change.md, refuse.md, plan.md: the git steps for the session
└─ modes/               approve, ask, auto, chat: mode.json presets (interaction, autonomy, route, visibility)
config/
├─ policy.default.json  copied to <store>/policy.json at the first start
└─ policy.test.json     short timers for tests (low 120 s, medium 30 s)
src/Orchestrator.Core/Policy/
├─ Policy.cs            Level, OnDefault, Delivery, LifecycleTimers, AutoArchive, Policy.Parse, LevelOf
├─ DefaultRule.cs       At (asked + timeout), IsDue, Reason
└─ Texts.cs             AnswerNote, DefaultText, Notice check, Verdict.IsValid
src/Orchestrator.Core/Stack/Stack.cs      StackEntry, StackVersion, VersionStates, StackNames (branch names, version ids)
src/Orchestrator.Supervisor/DocsChecker.cs  prompt for the docs check, ParseReply of the JSON
src/Orchestrator.Cli/Git/
├─ StackOps.cs          decision start, pr, ready; stack rebase, close
└─ MergeGuard.cs        orch merge: carried versions, blockers, merge.block, pr.merge
src/Orchestrator.Cli/Commands/DecisionCommands.cs  decisions, answer, chat-answer, review, inbox, decision, stack, merge
plugin/hooks/tools.ts   askUser, answerChild, listQuestions, chatAnswer, answerFromChat, report (EARLY_DONE)
plugin/skills/orch-ask/SKILL.md    when to ask, how to fill the template, what to do after the call
plugin/skills/orch-stack/SKILL.md  git and PR steps of a default and of each verdict
plugin/agents/docs-checker.md      agent text of the docs check (the C# path does not use it; see Problems)
```

Code outside the module paths that the module needs: `Supervisor.cs:100-200` (relay, follow, policy, docs check), `Messages.cs:111-141` (Answer, Review), `FileStore.cs:117-185` (Decision, OpenDecisions, DefaultAt, Answer), `Inbox.cs` (cards), `Lifecycle.cs:32` (archive blockers).

### Flow

```mermaid
sequenceDiagram
  participant C as Child session
  participant P as Plugin (tools.ts)
  participant S as Store stream
  participant V as Supervisor tick
  participant R as Root (parent)
  participant U as User
  C->>P: ask_user(question, risk, defaultOption)
  P->>S: post question to=user, thread=tool id
  P-->>C: PENDING (end the turn)
  V->>S: Relay: forward question to parent
  S-->>R: "Question from child ..." (parent.md)
  R->>U: status block, Question template
  V->>V: ApplyPolicy: docs check (once), then default when due
  U->>R: free text answer
  R->>S: mcp__orch__answer (orch answer --via root)
  S-->>C: "Answer to question <id> ...: <text>" + note
  V->>R: question-closed notice
  C->>C: if default: orch decision start, commit, orch decision pr
  U->>S: orch review <id> approve|change|refuse
  S-->>C: review render: git steps
  C->>S: orch merge <pr> (guard checks reviews)
```

### Question states

| State | Rule | Code |
|---|---|---|
| open | The thread has no answer that is not a forward | `FileStore.cs:127` (`IsAnswered`), `StreamQuery.OpenDecisions` |
| answered by user | `orch answer`, `mcp__orch__answer`, `orch chat-answer`, inbox accept or refuse | `DecisionCommands.cs:24-53`, `Inbox.cs` |
| answered by docs | Docs check says `answered: true` | `Supervisor.cs:183-202` |
| answered by policy | `now >= asked + timeoutSeconds`, with a `defaultOption` | `DefaultRule.cs`, `Supervisor.cs:160-171` |
| answered by supervisor | A workflow run moved on or stopped (stale run question) | `WorkflowHost.cs` (C3-F2) |

The answer goes to the session. The plugin delivers it as a turn (`answer/render/session.md`), or as the tool result in wait mode (`tool.md`). A policy answer adds the note of `onDefault`. A docs answer adds `note-docs.md`.

### Policy rules

| Rule | Code |
|---|---|
| Only `Decision.Kind == ask_user` (has a risk or a default) gets the policy | `Supervisor.cs:164` |
| `checkDocs` true: one docs check for each question. The result goes to `docs-checks/<id>` and is never run again | `Supervisor.cs:174-179` |
| At most `MaxChecks` docs checks at one time | `Runners.cs:35` |
| A docs check error counts as "not answered" and records the error | `Supervisor.cs:186-195` |
| Default due: `asked + timeoutSeconds`. No default, or `timeoutSeconds: null`: never | `DefaultRule.At` |
| The policy runs only for sessions that are not stopped or archived | `Supervisor.cs:75-76`, `Lifecycle.cs:19` |
| The supervisor reads `policy.json` at start. A change needs a restart | `Home.LoadPolicy`; transcripts 2026-11-29, 2026-11-30 |

### Stack rules (decision versions)

| Command | Effect | State after |
|---|---|---|
| `orch decision start <id>` | Branch `orch/decision-<id>[-vN]` on top of the current branch; event `branch.create` | `started` |
| `orch decision pr <id>` | Push, `gh pr create --draft` with `pr-title.md` and `pr-body.md`; event `pr.open`. No GitHub remote: branch stays local | `open` |
| `orch decision ready <id>` | `gh pr ready`; event `pr.ready` | `ready` |
| `orch stack rebase <id>` | Rebase each branch above it, push those with a PR. Conflict: abort and stop | no change |
| `orch stack close <id>` | Close the PR and each PR above it with a comment, keep branches, plan `-vN+1` of each | `closed`, new `planned` |
| `orch merge <pr>` | Merge if no carried version blocks; event `pr.merge` | `merged` |

A version id is the question id for version 1, else `<id>-v<n>` (`StackNames.VersionId`). A review applies to the newest version that is not `planned`.

### Merge guard

`CarriedDecision.Blocks = IsDefault && Verdict != approve && !Allowed` (`MergeGuard.cs:13`).

- `IsDefault`: the answer is `by: policy`. A docs answer does not block.
- `Verdict`: the newest review of that version id. `change` blocks; only `approve` clears.
- `Allowed`: `permissions.allowDefaults` on the session or on any parent (`MergeGuard.cs:89-94`).
- A block writes one `merge.block` envelope for each blocker and returns exit 1.

### Review verdicts

| Verdict | Text to the session | Session does |
|---|---|---|
| approve | `review/render/approve.md` | `orch decision ready <id>`. No merge unless the user asks |
| change | `review/render/change.md` | Change the branch, commit, `orch stack rebase <id>`, report done |
| refuse | `review/render/refuse.md` | `orch stack close <id>`, `orch decision start` for each closed decision (lowest first), cherry-pick, `orch decision pr`, report done |

The review card comes from the forward of the docs or policy answer (`needs: review`). Inbox accept posts `approve`; refuse posts `refuse` with the text (`Inbox.cs`). `change` is only in `orch review` and the UI.

### Order and presentation to the user

| Place | Order | Source |
|---|---|---|
| `orch decisions` / `mcp__orch__questions` | Oldest first (stream order), enabled sessions only | `DecisionCommands.cs:13`, `FileStore.cs:134` |
| User inbox (`orch inbox`, UI, tray) | Query `Inbox`: to user, open, newest of each thread. Card has `defaultAt` | `StreamQuery.cs:94`, `Inbox.cs` |
| Root chat | Each "Question from child" message is one turn. The root writes the question at once with the `orch-reply` "Question" template, then a numbered status block "Waits for you" | `question/render/parent.md`, `orch-reply/SKILL.md` |
| Child chat | The child writes the question in its reply; the user answers with `answer:` | `tools.ts:263`, `orch-ask/SKILL.md` |

The FIFO rule (one queue for all children, a new or revised question goes to the end) is only in the user memory of the root. No skill, agent text or code holds it. Each question also arrives at the root as its own turn, so the root sees questions in arrival order, not in a queue.

### Open questions after a child finishes

| Event | What happens to an open question | Code |
|---|---|---|
| Child calls `report` with `done` | Refused: "This session has an open question, so the work is not done" | `tools.ts:122-128` (`EARLY_DONE`) |
| Workflow run moves on or stops | The run closes its stale question: answer `by: supervisor`, `question-closed` to the asker | `WorkflowHost.cs` (C3-F2) |
| `orch archive` | Refused while a question is open, unless `--force` | `Lifecycle.cs:32-46` |
| `orch stop` or `archive --force` | The question stays open. The policy no longer runs for the session, so no default applies | `Supervisor.cs:75-76` |
| After stop or archive | `orch decisions` hides it (not enabled). The user inbox still shows the card. `FollowQuestions` still sends reminders to the parent | `DecisionCommands.cs:12`, `StreamQuery.Inbox`, `Supervisor.cs:127-152` (no stopped check; runtime not verified) |
| Auto-archive | Waits while `OpenDecisions > 0` | `Machine.cs:68` |

No command closes a question with no answer for a normal session. The only close is an answer.

### Contracts

| Direction | Other module | Contract |
|---|---|---|
| Calls | Event stream | `Post`, `Forward`, `FirstAnswer`, claim of the first answer, `Thread`, queries `OpenDecisions`, `Inbox`, `Ledger` |
| Calls | Provider (`IProvider.Ask`) | Docs check model call |
| Calls | Template system | Validate question, answer, review, notice; render notes, PR texts, verdict texts |
| Calls | Session registry | Parent, title, enabled, `allowDefaults` setting |
| Calls | git and `gh` (`Shell`) | Branch, push, PR create, ready, close, merge |
| Called by | Plugin tools | `ask_user`, `answer`, `questions`, `report`, chat prompt hook |
| Called by | Supervisor tick | Relay, `ApplyPolicy`, `FollowQuestions` |
| Called by | Web API, tray, UI | `GET /api/decisions`, inbox accept and refuse, review |
| Called by | Lifecycle | Archive blockers, auto-archive, state snapshot (`WaitReasons.Decision`) |

## 5. Capabilities and expectations

| Capability | Expected behaviour | Proof | Status |
|---|---|---|---|
| Ask, pending | PENDING at once; answer arrives as a turn | `docs/plan.md` T1 LIME | works |
| Ask, wait | Block up to `waitSeconds`; then PENDING | T2 CASHEW, T4 FLAX | works |
| Field rule | Default with no risk is refused, no envelope | Q1 live test; `A_question_needs_only_its_text_and_a_risk_with_a_default` | works |
| Default after timeout | Default at `asked + timeout`, not before, with a note | `A_medium_decision_gets_its_default_after_its_timeout_not_before...` | works |
| No default for high or no option | Never | `A_high_decision_and_a_decision_with_no_default_never_get_a_default` | works |
| Unknown level | Counts as strictest | `An_unknown_level_counts_as_the_strictest_level` | works |
| Docs check | Low question answered at once with source | `A_low_decision_that_the_docs_answer...`; live LIME in about 20 s | works (live only in the TS spike) |
| First answer wins | Second answer refused with the first | `A_second_answer_in_one_thread_is_refused_with_the_first_answer`, `Two_stores_on_one_folder_post_only_one_answer` | works |
| Relay to parent | Once; not for a root | `An_open_question_of_a_child_goes_to_the_parent_once`, `A_question_of_a_root_session_is_not_forwarded` | works |
| Close notice | One `question-closed` to the parent | `A_closed_question_sends_one_close_notice_to_the_parent` | works |
| Reminders | 10 min, then 1 h; none if a default will apply | `An_open_question_with_no_default_gets_reminders_at_the_set_times` | works; times not configurable (W6) |
| Chat answer | Only with `answer:` and one open question | `A_chat_line_answers_only_when_one_decision_is_open...` | works |
| Inbox cards | Card until answer, then review card for a default; `defaultAt` | `The_inbox_shows_a_decision_until_the_answer...`, `An_inbox_card_has_the_time...` | works |
| Stack commands | Branches, rebase, close with `-v2` | `CliTests` stack tests; M1 live test (`orch-m0-stack-test`) | works |
| Merge guard | Block unreviewed default, change review; pass approve, user answer, `allowDefaults`, default in base | `MergeGuardTests` (six tests) | works |
| `gh pr merge` deny | Plugin denies it in orchestrator sessions | `register.ts:294` | works (not live-tested here) |
| Stale run question | Run closes it | `A_run_that_moves_on_closes_its_stale_stuck_question` | works |
| Review from phone | "Change: use SMALL" reaches the session | `docs/plan.md` session `29e75a65` | works |
| Real use of `stacked-pr` | User reviews each default alone | PRs #84-#102 merged as one batch on 2026-11-29 | partial |
| Timer during reading | Timer pauses while the user reads or asks | none | broken (no such rule) |
| Mode axes `autonomy`, `route` | Change who gets questions and which questions are asked | No code reads them (`grep .Autonomy .Route`) | untested (text only) |
| FIFO queue | One queue, oldest first, across children | User memory only | partial |

## 6. Problems

| Problem | Effect on the user | Cause | Workaround today | Source |
|---|---|---|---|---|
| Timer runs while the user reads or asks for context | Three C1 questions got defaults while the user read them | `DefaultRule.At` uses only `asked + timeout` | All timeouts `null` in the real store | Transcript `c7e4ec03`, 2026-11-30 |
| With all timeouts `null`, `onDefault` and the stack have no effect | The default and stack flow is not in use now | Policy reverted | None | Real store `policy.json` |
| Policy read only at start | A change of `policy.json` needs a supervisor restart | `Home.LoadPolicy` at composition | `orch supervisor stop/start` | Transcripts 2026-11-29, 2026-11-30 |
| Default PR stack grows long | 18 stacked draft PRs; the user merged them in one batch, not one by one | One branch for each default, each on the one before | Bulk merge | PRs #84-#102, #112 |
| Merge guard only sees `orch merge` | A merge in the GitHub UI or by `git` skips the check | Guard is in the CLI; hook blocks only `gh pr merge` text in shell | None | `MergeGuard.cs`, `register.ts:294` |
| A docs answer never blocks a merge | A wrong docs answer can merge with no review | `IsDefault` = `by == policy` only | Review card still shows | `MergeGuard.cs:28` |
| Questions of a stopped or archived child stay open | Card stays in the inbox; reminders continue to the parent; no default applies | No close on stop or archive for normal sessions; `FollowQuestions` has no stopped check | `archive` refuses without `--force` | `Lifecycle.cs`, `Supervisor.cs:127` |
| No FIFO rule in code or skill | New questions of one child jump ahead of old ones | Each question is one turn to the root; order is in the root prompt | User memory rule | `question-queue-fifo.md` |
| Reminder times are fixed | Hourly reminders that the user did not want | `FirstReminder`, `NextReminder` in `Runners.cs`, not in policy | Root wrote `remindedAt` in 2027 by hand | W6 |
| Chat answer is prefix-based | A user who forgets `answer:` does not close the question; two open questions block the chat path | W5 fix; `ChatAnswer` needs exactly one open | Answer in the root, or `orch answer` | `tools.ts:232`, `DecisionCommands.cs:43` |
| Chat answer text can hold app noise | Store answer has a 19 KB app reminder block | `promptText` joins all text parts | Fixed later: `REMINDER` regex removes `<system-reminder>` | W2, `tools.ts:231` |
| Docs check has no session context | It reads docs of the session folder only; it cannot see the brief | `DocsRequest` has question and options only | None | `DocsChecker.cs` |
| `docs-checker` agent file is not used by the C# path | Two copies of one prompt can differ | `DocsChecker` passes no agent to `Ask` | None | `DocsChecker.cs:19`, `plugin/agents/docs-checker.md` |
| Mode axes `autonomy` and `route` are text only | `auto` mode does not stop low questions; `route: user` does not stop the relay | No code reads them | Prompt text of the mode | `Definitions.cs:62` |
| `refuse` asks the model to rebuild each closed decision | Many git steps by the model; cherry-pick conflicts | Design of `stack close` | `orch stack close` prints the order | `review/render/refuse.md` |
| Name drift: "decision" in ids, commands and files | Readers mix "decision" and "question" | Old names kept (`orch decision`, `toolu_` ids, `Decision` type) | None | `docs/decisions.md` C1; `docs/store.md` says "Answer to decision", render says "Answer to question" |
| Provider: `AskUserQuestion` cannot be removed by the plugin | A session may still try it | Engine tool | `permissions.deny` in user settings, plugin deny fallback | `docs/store.md` "Questions to the user" |
| Provider: a tool can block only up to 600 s | Long waits must be PENDING turns | Hook `$.process.run` limit | `waitSeconds` max 580 | `docs/plan.md` S4c |
| Provider: the app shows plugin prompts as "The orch plugin sent a message" | The user cannot see who sent an answer or a notice | App header | Text names the sender | W7 |
| Provider: auto mode, Remote Control | A phone answer must go through the session chat or the UI; the docs check runs `claude -p` with tool limits only | App and CLI limits | `answer:` prefix in the child chat | `docs/plan.md` S10, P0 |

## 7. Keep or change

Keep:

- Free-text answers; options are suggestions only. The user dictates.
- One question kind. The target gives the direction. A choice has a risk and a default; facts have neither.
- Policy as data: ordered levels with a description that the model reads, a timeout and a docs-check flag. An unknown level is the strictest.
- The first answer wins, with a claim. It keeps the record of each default (F10).
- `by` on each answer (`user`, `docs`, `policy`, `supervisor`), and a review card for each answer that the user did not give.
- The review as a separate envelope with three verdicts, and one render for each verdict that tells the session the exact steps.
- A merge rule in code, not in a prompt. Find carried decisions by git ancestry, not by a PR chain.
- The close notice and the parent relay: the root must always know when a question closes.
- Refuse an early `done` while a question is open.
- Templates for each message text, so the UI and the chat show the same fields.

Change or drop:

- The timer: add a "seen" or "reading" state that pauses or resets the default, or an explicit "decide later" answer. The pure time rule failed in real use.
- Move the reminder times and the docs-check scope into the policy (W6). Reload the policy with no restart.
- A queue as a domain object: one ordered queue of open questions for the user, FIFO, with an explicit priority. Do not leave the order to the root prompt.
- A lifecycle rule for open questions when a session stops, archives or finishes: close with `by: supervisor`, or move to the parent. Stop reminders for a stopped asker.
- Review the `stacked-pr` shape: one branch for each default made a stack of 18 PRs that the user merged in bulk. Consider one decision record and one commit for each default inside the work PR, with a review list, or a batch review.
- Make the merge guard independent of the CLI (for example a required status check), or accept that it is advice.
- Decide if a docs answer can block a merge.
- Drop the duplicate `docs-checker` agent text, or use it from the C# path.
- Make the mode axes `autonomy` and `route` real rules in the policy, or drop them.
- Rename to one term: question id, not decision id, in commands, types and branch names.

Open questions for the domain model:

1. Is "decision" an entity apart from "question" (a question with an answer that changes code and needs a review), or only an answer with `by != user`?
2. Which events stop or reset a default timer: the card shown, the user reads it, the user asks a follow-up?
3. Who owns the order of the user queue: the store (a queue entity) or the root session? Which questions can jump the queue?
4. What is the state of an open question when its asker stops, finishes or archives: closed, moved to the parent, or kept open?
5. Is the review unit one default answer, one PR, or one batch of answers of a session?
