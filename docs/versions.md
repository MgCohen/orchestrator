# Versions

Version 1 is a local core that the user can use every day. It must fix the problems that real runs showed. Each later version adds one area, and each version starts only after the user uses the version before it in real runs. The domain model can move items between versions; this file is the proposal for that work.

## Versions at a glance

```mermaid
flowchart LR
  V0["V0 Design"] --> V1["V1 Local core"]
  V1 --> V2["V2 Decisions and review"]
  V2 --> V3["V3 API and inbox"]
  V3 --> V4["V4 Workflows"]
  V3 --> V5["V5 Remote and cloud"]
  V3 --> V6["V6 Rich UI"]
```

| Version | Goal | Done when |
|---|---|---|
| V0 Design | Model, use cases, API on paper | The user approves the three documents |
| V1 Local core | Daily use, quiet, reliable archive | One real review run with no manual repair |
| V2 Decisions and review | Defaults the user can trust | A default decision reviewed and merged |
| V3 API and inbox | One inbox outside the chat | The user answers from the web inbox |
| V4 Workflows | Repeatable multi-step processes | One workflow runs from start to done |
| V5 Remote and cloud | Sessions on other machines | A cloud worker finishes a task |
| V6 Rich UI | Tray, motion, voice, phone | The user selects the V6 items |

## V0 Design

- Domain model: aggregates, states, rules and events, from the inventory.
- Use cases: one page for each, with actor, rules and result.
- API: commands, events and queries for the plugin, the CLI and later the UI.
- Provider limits: a list of the refusals of the Claude Code app and CLI, each with a source.
- A test plan: contract tests for the store and a fake provider.

No runtime code in V0, except spikes that answer an open question of the model.

## V1 Local core

| Area | Contents |
|---|---|
| Store | Local files behind one store interface. All state changes go through the event stream |
| Sessions | Spawn, join, lease, heartbeat, stop, resume |
| Archive | The parent archives in code; a retry list for sessions the app keeps |
| Questions | A question queue in code: order, presentation, a closed state |
| Policy | Policy for each run, presets, a short setup at start |
| Delivery | Only messages with a new fact. A digest for each turn. Notify levels |
| Permissions | One allow list for each role, given to each child. A setup check |
| Provider | Claude Code only: app sessions and CLI turns |
| Plugin | Tools spawn, ask, answer, report. Hooks for delivery and lease |
| CLI | `orch` for setup, status, questions, archive, doctor |
| Status | Status and questions in the root chat and in the CLI |

The V1 policy has no default answers by timeout. Each question waits for the user.

## V2 Decisions and review

- Default answers by timeout, with a timer that stops while the user reads.
- Docs check: a read-only check answers a question from the project docs.
- The default modes: `commit` and `stacked-pr`, and one review for a batch of defaults.
- Merge guard in code, not only for the text `gh pr merge`.

## V3 API and inbox

- HTTP API over the V1 and V2 use cases.
- A minimal web inbox: open questions, status tree, answer in free text.
- The template system for message kinds: schema, render and example for each kind.

## V4 Workflows

- Workflow definitions with steps, conditions and owners.
- The supervisor moves a run after an answer or a verdict. A run keeps its definition version.
- Run views in the inbox.

## V5 Remote and cloud

- Remote store backends: HTTP and Notion, with the same contract tests as the local store.
- Cloud workers, with their own permission setup.
- One writer or many writers: the domain model decides.

## V6 Rich UI

- Tray, motion and navigation, from the V2 visual restart plan of the old project.
- Voice dictation and the Android app.

## Non-goals of V1

- No Notion store. Reason: no real remote session needs it before V5.
- No web UI. Reason: the chat and the CLI cover the daily use.
- No workflow runs. Reason: the workflows never ran in real use.
- No code copied from the old project. Reason: the new design starts from the model. Rules and tests may be copied as specifications.

## Open questions

- Does V1 need default answers, or can they wait for V2 as proposed?
- Does the template system come in V1, because each message kind needs one form?
