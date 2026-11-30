# Orchestrator

Read `docs/handover.md` before you change this repository. It gives the work order and the sources.

## Rules

- Design first. Write no runtime code before the user approves the domain model, the use cases and the API (V0 in `docs/versions.md`). A spike that answers one open question of the model is permitted.
- Each version starts only after the user uses the version before it in real runs.
- Do not copy code from the old project (`MgCohen/playground`, folder `session-orchestrator/`). Copy rules and tests as specifications only.
- Keep each decision in the document it changes. Put open items under "Open questions" at the end of that document.

## Stack

C# on .NET 10, NUnit for the tests. The plugin hooks use TypeScript, because the Claude Code engine runs only TypeScript.

## Work with the user

- Write in ASD-STE100 Simplified Technical English. Keep replies short: the answer first.
- The user answers in free text or by voice. Never use a click question (`AskUserQuestion`, buttons).
- Ask each question in the full format: the question, the context, the options and your recommendation. Put all open questions at the end of the reply.
- Prefer a reversible default and a record over a stop.
- If an attempt fails 3 times, stop. Tell the user what you tried, and ask how to continue.
