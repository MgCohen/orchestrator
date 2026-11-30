# Orchestrator

Read `docs/handover.md` before you change this repository. It gives the work order and the sources.

## Rules

- Design first. Write no runtime code before the user approves the domain model, the use cases and the API (V0 in `docs/versions.md`). A spike that answers one open question of the model is permitted.
- Each version starts only after the user uses the version before it in real runs.
- Keep each decision in the document it changes. Put open items under "Open questions" at the end of that document.
- Migration only: do not copy code from `MgCohen/playground`, folder `session-orchestrator/`. Copy rules and tests as specifications only. See "End of the migration" in `docs/handover.md`.

## Stack

| Part | Language | Tests |
|---|---|---|
| Supervisor, store, policy | C# on .NET 10 | NUnit |
| CLI `orch` | C# on .NET 10 | NUnit |
| Plugin hooks and tools | TypeScript | Open question |
| Message templates | JSON Schema | Through the C# and TypeScript tests |
| Docs | Markdown, Mermaid diagrams | None |

- Use TypeScript only for the plugin. Reason: the Claude Code engine runs only TypeScript hook modules.
- Put each rule in C#. The plugin calls `orch` for a rule, or reads a template schema.
- If a rule must run on both sides, give both sides the same test cases.

## Writing

Use the `writing` plugin for all text: replies, documents, commit messages and code comments.

## Open questions

- Test runner for the TypeScript plugin: `node --test` or a framework?
