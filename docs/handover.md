# Handover

This repository rebuilds the session orchestrator from a domain model. The old orchestrator works, but real runs show too many low-value messages, an unreliable archive, permission refusals and default answers that the user did not trust. Start with the domain model (V0 in `versions.md`), not with code.

## The product in one paragraph

A user runs one root Claude Code session. The root splits a goal into child sessions. Each child does one task, asks the user questions through the root, and reports when it is done or blocked. A local supervisor keeps the state of all sessions, delivers messages between them, applies a decision policy and archives finished sessions.

## Goals

V1 is better than the old orchestrator when a real review run meets these targets. The "Today" values come from `docs/inventory/00-evidence.md`.

| Goal | Today | Target |
|---|---|---|
| Root prompts with no new fact | 30 % (46 of 153) | Below 5 % |
| Archive done on the first try | 5 of 13 | All, or one retry list item |
| Permission prompts in a run | 1 after the settings fix | 0 |
| Store and app disagree on archive | 5 sessions | 0 |
| Defaults against the user choice | 3 of 3 | 0 (no defaults in V1) |
| Open questions after a done item | Short list, no context | Next question in full |

## Sources

| Source | Content |
|---|---|
| `docs/inventory/overview.md` | Module map, the 8 user concerns with evidence, cross-cutting findings |
| `docs/inventory/00-evidence.md` | Measured facts of two real runs |
| `docs/inventory/01-…10-*.md` | One file for each module of the old project |
| `docs/versions.md` | What goes into each version |
| [Orchestrator Inventory](https://claude.ai/artifact/2yWbXLTBCmk2UwHDRFW8eL) | The same inventory as a page with tabs |
| `MgCohen/playground`, folder `session-orchestrator/` | The old project: code, docs, tests, history |
| [`decisions.md`](https://github.com/MgCohen/playground/blob/main/session-orchestrator/docs/decisions.md) | Old decisions and their reasons |
| [`know-how.md`](https://github.com/MgCohen/playground/blob/main/session-orchestrator/docs/know-how.md) | Engine limits, settings history, test recipes |
| [`store.md`](https://github.com/MgCohen/playground/blob/main/session-orchestrator/docs/store.md) | Old store contract and policy |
| [`plan.md`](https://github.com/MgCohen/playground/blob/main/session-orchestrator/docs/plan.md) | Old findings and test results |

Each module file has the same 7 sections: purpose, history, decisions, how it works, capabilities, problems, keep or change. Section 7 of each file ends with open questions for the domain model.

## Work order

```mermaid
flowchart LR
  A["Read inventory"] --> B["Domain model"]
  B --> C["Use cases"]
  C --> D["API"]
  D --> E["V1 first slice"]
```

1. Read `overview.md` and section 7 of each module file.
2. Write `docs/domain-model.md`: aggregates, states, rules, events. The user reviews it.
3. Write `docs/use-cases/`: one file for each use case. The user reviews them.
4. Write `docs/api.md`: commands, events, queries. The user reviews it.
5. Build the first slice of V1: spawn, ask, answer, done, archive.

## Facts the model must respect

The core does not depend on one provider. Most facts below are limits of the Claude Code provider. The model keeps them behind a provider port.

| Fact | Source |
|---|---|
| App archive exists only as a model tool | `02-lifecycle.md`, `07-providers.md` |
| `start_session` refuses in Remote Control turns | `07-providers.md` |
| Auto mode refuses some app calls | `07-providers.md`, `08-cli.md` |
| A `claude -p` turn cannot show a prompt | `08-cli.md` |
| Each envelope to a live session starts a turn | `03-messages.md` |
| Plugin hooks stop after about 10 s | `06-plugin.md` |
| The user answers in free text or by voice | Old `AGENTS.md` |

## Parked questions

The review of the old orchestrator raised these questions. The domain model and the use cases decide them.

| # | Question | Where |
|---|---|---|
| 1 | Which policy presets, and which one is the default? | Use case "Policy setup" |
| 2 | Question order: FIFO, priority, or one for each session? | Question rules |
| 3 | Policy setup at start: in the brief, a command, or both? | Use case "Policy setup" |
| 4 | One allow list for all sessions, or one for each role? | Permissions |
| 5 | Who archives a child: the parent, the child, or both in turn? | Use case "Archive" |
| 6 | Do the PRs of default decisions block an archive? | Use case "Archive" |
| 7 | After a done item, show the next question, all questions, or ask? | Use case "Present questions" |
| 8 | Notify levels: which messages reach the root at each level? | Delivery rules |

## End of the migration

The references to the old project help only during the migration. The migration ends when V1 is done: the app runs again in daily use. Then remove the references:

| File | Remove |
|---|---|
| `AGENTS.md` | The "Migration only" rule |
| `README.md` | "rebuilds the orchestrator of `MgCohen/playground`" |
| `docs/handover.md` | This file. Move live facts to the domain model |
| `docs/versions.md` | The non-goal "No code copied from the old project" |
| `docs/inventory/` | Keep as an archive, or delete. The user decides |

## Open questions

- The scope of each version in `versions.md` is a proposal. The user confirms it after the domain model.
- One writer or many writers for remote stores (`09-notion-api.md`).
