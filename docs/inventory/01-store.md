# Store and event stream

All paths are relative to `session-orchestrator/`. The code was read at commit `ea1a281` (branch `claude/orch-plugin-review-139537`).

## 1. Purpose

The module holds all shared state of the orchestrator: one append-only event stream of envelopes and bodies, and the run state files of each session.
The supervisor, the `orch` CLI, the Web API, the tray and the plugin hooks (through `orch` and `backend.ts`) read and write it.
It exists so that each party communicates through one stream with post, subscribe, query, read and nudge, and no message gets lost between sessions.

## 2. History

| Date | PR or commit | What changed | Why |
|---|---|---|---|
| 2026-11-16 | `7d16f4b`, `69639e7` | Spike: each message is an event with a subject and a body file | Trace each message in each direction |
| 2026-11-16 | `a2bab3c` | .NET port: `FileStore`, `EventStream`, Core contract records | Supervisor in C# |
| 2026-11-16 | `8bbe577` (M6) | `version.json` version 1, crash recovery | A newer store must stop the supervisor |
| 2026-11-17 | PR #11 (A2), `9bc4d6b` | Stream API: post, forward, ack, subscribe, query, read, nudge. Store version 2. `inbox/`, `answers/`, `reports/` and other message files deleted | One communication path |
| 2026-11-17 | PR #11 review, `ced2b16` | Answer claims (`claims/answer/<thread>`), delivery cursor rule, grace 30 s to 120 s | First answer must win between processes; late writers |
| 2026-11-17 | PR #13 (A3), `14db170` | `StreamQuery`, named queries, text form, cursor lock file | One typed query for each reader |
| 2026-11-17 | PR #19 (Q1), `7ce3a91` | Kinds `decision` and `query` become `question`, read-time map | One question kind, no store change |
| 2026-11-18 | PR #26 (H1) | Storage plan: VSA `IRepository` for each data kind | Swappable storage (local, Notion) |
| 2026-11-18 | PR #32 (H2), `eef2273` | `IRepositories`, `Doc<T>`, `Local/`, contract suite, architecture test | No store IO outside the implementations |
| 2026-11-18 | PR #37 (H4), `fadc26a`, `5f7b7b8` | Index by session, day cache, `IAppendFeed`, store root `%LOCALAPPDATA%\orch\store`, `orch store migrate` | Tick cost (B2-9); `git clean` deleted stores |
| 2026-11-18 | PR #36 (F2), `35d759b` | Definitions (templates, modes, workflows) on `IRepository` | One shape for each definition |
| 2026-11-18 | PR #39 (S2), `1cf4bd3` | `SessionEntries`, store version 3, `orch store upgrade` from 2 | One registry entry for each session |
| 2026-11-18 | PR #40 (G2/H5), `5c91887` | `http(s)` root: `HttpRepositories` | Cloud workers and HTTP mode |
| 2026-11-18 | PR #43 (C4), `6e9519d` | `stream` field on each envelope, from the registry | Filter by work stream |
| 2026-11-18 | PR #48 (D), `25add25` | Upgrade from version 1 with a history mark | The user wants the old history |
| 2026-11-23 | W audit (no code) | 14 bypass groups, fix tasks W1 to W12 | Session state lives outside the stream |
| 2026-11-25 | PR #110 (N1), `c477bd8` | `notion:` root in `StoreBackends` | Notion as the store (other module) |
| 2026-11-29 | PRs #84 to #102 | Default decisions of the audit and of K | Rules for the next design |

Sessions and discussions that shaped the module:

- Sessions A2, A3 and the PR #11 review (2026-11-17): Stream API, claims, grace window. Transcripts are on the first computer only. Source: `docs/plan.md` "A2 result", "Review of PR #11".
- Session H1 (2026-11-17, 2026-11-18): the user chose the VSA `IRepository` and the store location. Source: `docs/decisions.md` rows "H1 (user)".
- Session H4 (2026-11-18): benchmark 52.3 ms to 16.1 ms for each tick. Source: `docs/plan.md` "H4 result".
- Session D (2026-11-18): the user asked for the version 1 history in the new store. Source: `docs/decisions.md` row "D1".
- Session W (2026-11-23): stream audit, `docs/stream-audit.html`, `docs/handover/W.md`.
- Session K (2026-11-23): architecture rules A1 to A9, finding C2 (feature logic in `Orchestrator.Store`). Source: `docs/plan.md` "K result".
- Session N (2026-11-23): event store product research, deferred by the user. Source: `docs/handover/N.md`.
- The local transcript folders (`C--Dev-playground--claude-worktrees-notion-like-storage-api-744294`, `vsa`, `wt-orch`) have no store discussion. Not verified for older sessions.

## 3. Decisions

| Decision | Reason | Source |
|---|---|---|
| The event first, then the state file | The stream is the proof | `decisions.md` 2026-11-16 |
| Body first, then envelope; the envelope is the commit point | A body with no envelope is ignored | `store.md` "Post rules" 1; `EventStream.cs:90-102` |
| Envelopes and bodies never change | A correction is a new post | `store.md` "Post rules" 2 |
| One file for each envelope, `events/<day>/<id>.json` | Atomic create, no shared file | `LocalEventRepository.cs` |
| Id `<ms>-<8 hex>-<writer>`, natural sort | Ids of one writer always grow | `Names.cs:9`, `EventStream.cs:211-217` |
| First answer wins with an exclusive create of a claim | Works between processes | PR #11 R2; `EventStream.cs:200-209` |
| Subscription cursor with 120 s grace and `recent` ids | A late writer must not lose an envelope | PR #11 R5 (was 30 s, A2-3) |
| The ack is the truth; the cursor only marks the scan start | A lost cursor update costs only a scan | PR #11 low items |
| Cursor merge under `<name>.json.lock` | Two writers lose no done id | A3; H2 "Questions" |
| Push has no content; a 60 s sweep covers lost pushes | A file watcher can drop events | `IStreamSignal.cs`; `StreamWatcher.cs` |
| One typed query `StreamQuery` for each reader | CLI, HTTP and C# use the same keys | A3; `StreamQuery.cs` |
| Ledger is a query, `ledger.jsonl` deleted | No second record | `decisions.md` 2026-11-16 |
| Old kinds map at read time (`EventKinds.Current`) | No store migration for a rename | Q1; `EventKinds.cs:62` |
| VSA `IRepository<T,TId>` for each data kind, copied into the project | User choice; no shared files | H1 (user). Reversed: `IEventLog` and `IDocStore` proposal |
| One generic `Doc<T>`; version = FNV-1a hash of the file text | File format stays; hooks use the same rule | H2; `LocalFileRepository.cs:141-153` |
| Store code stays synchronous over async ports | Local tasks complete at once | H2; `RepositoryExtensions.cs` |
| No configuration to select a backend; root prefix selects it | One code change for a new backend | `StoreBackends.cs:439` |
| Logs use `ILogSink`, not `IRepository` | Logs are not entities | `decisions.md` H1 |
| Store root `%LOCALAPPDATA%\orch\store` | `git clean -fdx` deleted the store in the checkout | H1 (user), H4 |
| Day cache with a 2 s settle time; a day closes after two newer days | List only changed folders | H4 |
| `IAppendFeed` is an optional port | The `IRepository` copy stays the VSA contract | H4 |
| No migration of old stores | Store rule 4 | A2. Reversed by D1: upgrade from 1 and 2 |
| HTTP mode has no push: 2 s poll | SSE is more code | G2/H5 |
| UI reloads each 2 s | The store had no change events | 2026-11-16. Reversed: `StreamHub` push plus 10 s timer |
| Never a Notion mirror | Notion is the store or is not used | H1 (user) |
| Mixed rule: lifecycle facts are envelopes, plumbing stays in files | Cursors, claims, nudges are stream mechanics | W Q1, PR #89 (default, not built) |
| Heartbeat stays a file; a sweep posts changes | 28,800 envelopes for each session each day | W Q7, PR #102 (default, not built) |

## 4. How it works

### Folder tree

```
src/Orchestrator.Core/
  Storage/
    IRepository.cs           VSA port: Get, List, Add, Remove, SaveChanges
    Entity.cs                Id and Version (0 = not stored)
    Doc.cs                   generic entity; a Value change enlists it for the next save
    IRepositories.cs         one repository for each data kind; StoreIds
    IAppendFeed.cs           optional ordered read from a position
    IStreamSignal.cs         push with no content; 60 s default sweep
    ILogSink.cs              append-only log text
    RepositoryExtensions.cs  sync Read, Put (last writer wins), TryCreate, Delete
    StoreConflictException.cs  Exists or Stale
    Definition.cs            files of one definition; Catalog (templates, modes, workflows)
  Events/
    Event.cs                 envelope record; RefKeys, Needs, Parties, Subjects rule
    EventKinds.cs            all kinds; Messages, Deliverable, Questions sets
    StreamQuery.cs           typed query; StreamQueries (inbox, decisions, timeline, thread, ledger)
  Contract/
    Records.cs               Lease, Decision, Answer, Report, Review, CursorState, StoreVersion (3)
    StoreFiles.cs            names of the store files and folders
    StoreJson.cs             JSON options (web case, no nulls, indented); Line form
  Ordering/Names.cs          natural id comparer; NewEventId
src/Orchestrator.Store/
  EventStream.cs             Stream API; in-memory indexes; StreamSubscription
  EventQuery.cs              runs StreamQuery; IsOpen rule; StreamQueryText
  FileStore.cs               facade: stream, registry, run state files, decision and report views
  Messages.cs                typed posts: new session, send, answer, review, ack
  Renderer.cs                text of an envelope for its receiver (templates)
  Home.cs                    home, store root, policy load, version check, definitions
  StoreBackends.cs           the only backend selection
  StoreUpgrade.cs            version 1 or 2 to 3; history mark
  Local/
    LocalRepositories.cs     the folder layout; session folders; log sink
    LocalFileRepository.cs   one file for each document; codecs; Versions (FNV-1a)
    LocalEventRepository.cs  envelopes; day cache; append feed
    LocalDefinitionRepository.cs  one folder for each definition; .removed/ keeps old folders
    Files.cs                 temp file and move; exclusive create; retries
    StreamWatcher.cs         FileSystemWatcher on events/ and nudges/
    StoreMigration.cs        copy of a store folder with a SHA-256 check
docs/store.md                the store contract
```

### Post and delivery flow

```mermaid
sequenceDiagram
    participant W as Writer (orch, supervisor, UI)
    participant S as EventStream
    participant R as Repositories
    participant F as StreamWatcher
    participant D as Subscriber
    W->>S: Post(kind, from, to, body)
    S->>S: Check template, meta, reply, first answer
    S->>R: Claims.TryCreate(answer/thread) if answer
    S->>R: Bodies.Add + Save
    S->>R: Events.Add + Save (commit point)
    R-->>F: file create
    F-->>D: push (no content)
    D->>S: Next() from cursor minus 120 s
    D->>S: Ack(envelope)
    D->>R: Cursors merge under lock
```

### Main logic

**Envelope fields** (`Event.cs:11`): `id`, `at`, `session`, `stream`, `kind`, `from`, `to`, `subject`, `body`, `thread`, `needs`, `refs`. The `refs` keys are `reply`, `of` and `via`, plus trace keys. Computed helpers (`Of`, `Reply`, `IsForward`) are not in the file (`JsonIgnore`).

**Parties** (`Event.cs:52-71`): `user`, `supervisor`, `docs`, `policy`, `session:<id>`. A file name uses `-` in place of `:`.

**Post rules** (`EventStream.cs:80-209`):

1. Null body fields are dropped. An old kind `decision` or `query` becomes `question`.
2. A message kind must match `templates/<kind>/schema.json` and the `from` and `to` classes of `meta.json`.
3. A `refs.reply` must name a known envelope whose type accepts this reply kind.
4. A second answer in a thread fails in memory, then the claim fails between processes.
5. A question or a plan with no thread gets its own id as the thread.
6. The `stream` comes from the registry entry of the session, of `from`, or of `to`.
7. A forward copies the original with a new id, `to`, `needs` and `refs.of`. It writes no body.

**In-memory cache** (`EventStream.cs:38-50`): each process keeps all envelopes in a list in id order, with seven indexes. Each query calls `Refresh()`, which reads only new envelopes through `IAppendFeed`. Bodies are cached on the first read.

**Day cache** (`LocalEventRepository.cs:385-417`): a day folder lists again only when its write time changed or is newer than 2 s. A day with two newer days is closed and never listed again in this process.

**Subscription** (`EventStream.cs:411-506`): a cursor document `subscriptions/<party>/<name>.json` holds `cursor` and `recent`. `Next()` scans from the cursor minus 120 s and skips `recent` ids. `Done()` merges under a process lock and a file lock, and retries a `Stale` save up to 50 times.

**Delivery** (`FileStore.cs:238-278`): the `deliver` subscription of a session filters deliverable kinds to it. `Undelivered` gives the envelopes with no ack. The cursor moves only over acked envelopes before the first open one.

**Open rule** (`EventQuery.cs:371-378`):

| Envelope | Open while |
|---|---|
| `failure` | `Failures.IsOpen` is true |
| `question` (not a forward) | Its thread has no answer |
| Any envelope with `needs` | No reply and no ack |
| `needs: ack` report | Also: no forward of it has an ack |

**Store versions** (`Records.cs:139`, `Home.cs:349-363`, `StoreUpgrade.cs`):

```mermaid
flowchart LR
    V1[Version 1: message files] -->|A2 code, no migration| V2[Version 2: Stream API]
    V2 -->|orch store upgrade| V3[Version 3: session.json]
    V1 -->|orch store upgrade + history mark| V3
    V3 -->|newer version| X[Refuse: update orch]
```

The version check writes version 3 into an empty store. It refuses an older or a newer version. The upgrade writes `version.json` last, keeps `meta.json` and `control.json`, and refuses a heartbeat newer than 30 s.

**Store files that the module reads and writes** (`docs/store.md` "Layout"):

| Path | Kind | Writers |
|---|---|---|
| `events/<day>/<id>.json` | Domain fact | All parties |
| `bodies/<day>/<id>.json` | Domain fact | All parties |
| `subscriptions/<party>/<name>.json` (+ `.lock`) | Plumbing | Supervisor, `orch watch` |
| `claims/answer/<thread>` | Plumbing | Answer writers |
| `nudges/<party>` | Plumbing | Supervisor, `orch nudge` |
| `sessions/<id>/*` | Run state, registry | Plugin, supervisor, `orch` |
| `version.json`, `policy.json` | Config | First `orch` command |
| `templates/**` | Definitions | `orch template` |
| `runs/<id>.json` | Run state | `WorkflowRunner` |
| `supervisor/log.txt` | Log | Supervisor |

**Real store** (read only, 2026-11-30): version 3 since 2026-11-28. 4,089 envelopes in 2 days (6.4 MB), 4,030 bodies (9.1 MB), 61 cursor files, 26 claims, 19 sessions. Writers: `live` 2,731, `supervisor` 1,254, `cli` 112. Kinds: `session.tool` 1,675, `session.state` 707, `session.output` 603, `session.input` 357, `ack` 234. The traces are 64 % of all envelopes. `session.state` is 17 %.

### Contracts with other modules

| Direction | Module | Contract |
|---|---|---|
| Calls | Session registry (`Core/Sessions`) | `SessionRegistry` on `SessionEntries`; `StreamOf` reads it |
| Calls | Templates (`Core/Templates`) | `TemplateSet.Validate`, `Meta`, `Render` |
| Calls | Policy (`Core/Policy`) | `Policy.Parse`, `LevelOf`, `DefaultRule.At` |
| Calls | Providers | `ProviderFactory.Default.Name` for `engine.kind` (`FileStore.cs:112`) |
| Calls | Remote backends (other agent) | `HttpRepositories`, `NotionTransport` through `StoreBackends.Create` |
| Called by | Supervisor | `FileStore`, subscriptions, `Undelivered`, `MarkSent`, `Query` |
| Called by | CLI | `new FileStore(root, writer: "cli")`; `Watch()` for `orch watch` |
| Called by | Web API, UI | Singleton `FileStore`; `StreamHub` uses `Watch()`; `StreamQueryText.Parse` |
| Called by | Tray | `new FileStore(live, writer: "tray")` |
| Shared format | Plugin hooks | Same layout in `backend.ts`; same `Subjects` and `Versions` rules |

## 5. Capabilities and expectations

| Capability | Expected behaviour | Proof | Status |
|---|---|---|---|
| Body before envelope | The envelope points to a written body | `StreamTests.Post_writes_the_body_first_and_the_envelope_points_to_it` | works |
| Envelope file fields | Only the contract fields in the file | `StreamTests.An_envelope_file_has_only_the_contract_fields` | works |
| Template check on post | Bad body, sender, receiver or reply type is refused | `StreamTests.Post_refuses_*` (3 tests) | works |
| First answer wins | A second answer fails, also from a second process | `StreamTests.Two_stores_on_one_folder_post_only_one_answer` | works |
| Late envelope | A subscription sees an envelope 60 s late | `StreamTests.A_subscription_sees_an_envelope_that_appears_one_minute_after_its_id_time` | works |
| Delivery cursor | Never passes an open envelope | `StreamTests.The_cursor_does_not_pass_an_open_envelope_when_a_later_one_has_an_ack` | works |
| Cursor merge | Two writers lose no done id | `QueryTests.Two_writers_of_one_cursor_lose_no_done_id`; contract suite | works |
| Typed query and views | Inbox, decisions, timeline, ledger, filters | `QueryTests` (10 tests) | works |
| Stream filter | Envelope has the stream of its session | `StreamFilterTests` (8 tests) | works |
| Index by session | Same result as a full scan | `SessionIndexTests.OfSession_*` | works |
| Day cache | List a day again only after a change | `SessionIndexTests.The_day_cache_*` | works |
| Repository rules | Exists and Stale conflicts for each data kind | `RepositoryContractTests` (local and store API) | works |
| No store IO elsewhere | Only `Store/Local` touches store files | `ArchitectureTests.Only_the_store_implementations_do_store_IO` | works (text scan, K finding C8) |
| Version rule | C# and plugin give the same hash | `VersionRuleTests`, `backend.test.ts` | works |
| Version check | Refuses version 1, 2 and newer | `StoreUpgradeTests.The_version_check_*` | works |
| Upgrade 1 or 2 to 3 | Entries made, old files kept, rerun safe | `StoreUpgradeTests` (10 tests) | works |
| Store migration | Copy, SHA-256 check, source unchanged | `StoreMoveTests.Migrate_*` | works |
| Push | A post wakes a subscriber | Live tests A2, A3 (`plan.md`) | works locally; HTTP mode polls |
| Replay of projections | A rebuild gives the same session state | None | untested; not possible today (W audit) |
| Exactly-once delivery | One ack for each envelope | Live: 16 of 16, 14 of 15 | partial: at least once |

## 6. Problems

| Problem | Effect on the user | Cause | Workaround today | Source |
|---|---|---|---|---|
| Session state is outside the stream | Pages poll; UI, API and CLI can show different states | Lease, turn, status, state, stack, runs are side files | 10 s and 5 s timers | W-1 to W-14, `stream-audit.html` |
| A stale answer claim blocks a question | The question takes no answer forever | Claim before the body and envelope writes; no claim cleanup (`EventStream.cs:200-209`) | Delete the claim file by hand. Not verified in use | Code read |
| Envelope more than 120 s late is missed | A subscription never delivers or relays it | Id time taken before two writes; fixed grace | None | PR #11 R5, `store.md` |
| Late write into a closed day | A process that runs for days never sees it | Day cache closes a day after two newer days | Restart the process. Not verified in use | `LocalEventRepository.cs:403` |
| Delivery is at least once | A session can get one envelope twice | Crash between submit and ack | Accepted | PR #11 low items |
| Each process loads the full stream | Slow cold start of each `orch` command; memory grows | `EventStream` keeps all envelopes; no snapshot | None. Not measured | `EventStream.cs:39-50` |
| One unit of work for all threads | A save can write a change of another thread | `Doc.Track` enlists in a shared repository | Process lock in `Done` only | `EventStream.cs:464-466` |
| A save is not atomic for many entities | A conflict leaves earlier writes | Save stops at the first conflict | Callers save one entity | `LocalFileRepository.cs:62` |
| Sync waits on async ports | Remote backends block threads | `GetAwaiter().GetResult()` | None | `RepositoryExtensions.cs`, H2 |
| Trace volume | 64 % of envelopes are traces; `session.state` is 17 % | Each tool call and state change is an envelope | None | Real store count |
| Feature logic in the store project | Hard to split into slices | `Messages`, `Renderer`, `Lifecycle`, `Inbox`, `IsDeliverable` live in `Orchestrator.Store` | None | K finding C2 |
| Two copies of store rules | A drift breaks the plugin | Layout, subject and version rules in C# and `backend.ts` | Contract tests | `ContractTests`, `VersionRuleTests` |
| Same-millisecond order | Envelopes of two writers sort by random hex | Id has no global sequence | Grace and `recent` ids | A2-3 |
| Lock files stay | 45 `.lock` files in the real store | `Hold` never deletes the file | Harmless | Real store |
| `FileStore.PathOf` casts to local | Throws on a remote root | Test helper in the facade | Tests only | `FileStore.cs:61` |
| HTTP mode has no push | Remote readers see posts up to 2 s late | `Watch()` polls | None | `decisions.md` G2/H5 |
| Provider: plugin hooks budget 10 s | Hooks cannot call a remote store | Claude Code hook limit | Hooks write local files only | `storage-options.html` |
| Provider: app archive, remote sessions | Live writer can change during a copy or upgrade | App moves sessions; heartbeat 3 s | Heartbeat check, `--force` | H4, S2 |

## 7. Keep or change

### Keep

- One append-only stream of immutable envelopes with a separate body. Reason: simple, auditable, and each party reads the same facts.
- Body first, envelope as the commit point. Reason: a reader never sees half a message.
- Exclusive create as the first-writer rule, and a version check for updates. Reason: two rules cover claims and cursors on any backend.
- Push with no content, then a query from a cursor, plus a sweep. Reason: lost pushes cost only time.
- The ack as the truth of delivery, the cursor as a scan hint. Reason: a lost cursor update loses no message.
- One typed query with one text form for CLI, HTTP and code. Reason: one meaning for each filter.
- Threads, `needs`, `refs.reply` and `refs.of` as the conversation model. Reason: the open rule and the inbox are queries.
- The repository contract suite run against each backend. Reason: a new backend proves itself.
- Read-time maps for renamed kinds, and versioned stores with an explicit upgrade. Reason: no silent data change.
- Store root out of the checkout. Reason: `git clean -fdx` deleted a store.

### Change or drop

- Make each lifecycle fact an envelope and each view a projection with a replay test (W1 to W12). Reason: one source of truth, push-only views.
- Use a global sequence (or a single writer service) in place of id time plus a 120 s grace. Reason: the grace has a hard loss limit.
- Write the claim with the answer, or give a claim an owner and an expiry. Reason: a crash blocks the question.
- Add snapshots or a projection store, in place of a full load in each process. Reason: cold start and memory grow with the stream.
- Move traces (`session.tool`, `session.output`, `session.input`) to a separate log or stream. Reason: 64 % of the volume, no domain fact.
- Move feature logic (`Messages`, `Renderer`, `IsDeliverable`, decision views) out of the store. Reason: K rule A5 and finding C2.
- Make the ports async end to end. Reason: remote backends block threads.
- Drop the shared unit of work in `Doc.Track`. Reason: cross-thread saves.
- Drop the day cache and `Settle` when the backend has an ordered feed. Reason: it depends on file system write times.

### Open questions for the domain model

1. Which facts are domain events, which are traces, and which are plumbing?
2. Does one writer service own the append order, or do many processes append?
3. Is a projection a cache in memory, a file, or a store table, and who owns each one?
4. Is delivery at least once with idempotent receivers, or exactly once with a dedup key?
5. Must the plugin hooks write the stream directly, or only through one local service?
