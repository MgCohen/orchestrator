# Orchestrator

A local supervisor for many Claude Code sessions. A root session splits a goal into child sessions. The children ask the user through the root and report when they are done. This repository rebuilds the orchestrator of `MgCohen/playground` from a domain model.

| File | Content |
|---|---|
| `docs/handover.md` | Start here: work order, sources, parked questions |
| `docs/versions.md` | What goes into each version |
| `docs/inventory/` | The inventory of the old orchestrator, one file for each module |

State: V0 Design. No runtime code yet.
