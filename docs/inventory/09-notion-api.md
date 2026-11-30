# Notion store and HTTP API

## 1. Purpose

This module gives the store to a caller that is not on the local disk: through the HTTP API of the supervisor, or through Notion. It serves the user (the web UI, the phone, a later Android app), cloud workers, and `orch` in HTTP mode or Notion mode. It exists because the local folder store works only on one PC, and the user wants cloud sessions and a phone to use the same data through the same interfaces.

The module has three parts:

| Part | Code | State |
|---|---|---|
| Supervisor HTTP API (stream, inbox, sessions, decisions) | `src/Orchestrator.Web/Api/OrchestratorApi.cs` | Built, used each day by the UI and the tray |
| Store API (H5): each repository over HTTP | `src/Orchestrator.Web/Api/StoreApi.cs`, `src/Orchestrator.Store/Remote/StoreService.cs`, `StoreWire.cs`, `HttpRepositories.cs` | Built, tested on a test server. Never used by a real cloud worker |
| Notion store (N1 spike): the store in four Notion databases | `src/Orchestrator.Store/Remote/Notion/` | Spike. Live contract tests pass. Not the default store |

## 2. History

| Date | PR or commit | What changed | Why |
|---|---|---|---|
| 2026-11-16 | `a2bab3c` | Port of the supervisor to .NET, with the first Web API | The TypeScript supervisor spike was frozen; C# is the stack |
| 2026-11-16 | `decisions.md:50-51` | `ORCH_TOKEN` sign-in (link token, then cookie, or `X-Orch-Token`); `ORCH_BIND` for the phone on the same Wi-Fi | A step before the tunnel, with no account |
| 2026-11-17 | `9bc4d6b`, `14db170` | All communication goes through the Stream API; one typed query shape (`StreamQuery`) | One event stream for all parties (A2, A3) |
| 2026-11-17 | `d642589` | `defaultAt` on the inbox cards | The UI shows when the policy answers a decision |
| 2026-11-17 | `32b3624` .. `9eead00` | Tunnel plan page (D1): Cloudflare Tunnel + Access, plan only | Phone access with no open port at home |
| 2026-11-17 | PR #26 (closed) | H1 storage options plan: files, database, Notion | User asked for a swappable store |
| 2026-11-18 | `5c91887` (PR #40, merged through I4 PR #44) | Store API `/api/store` and `orch` HTTP mode (`ORCH_URL`) | Cloud workers (G2) must reach the store through the supervisor |
| 2026-11-18 | `1cf4bd3`, `a9fd2f2` | Kinds `session-entries` and `workflow-runs` on the wire | `IRepositories` got two members after G2 (I4) |
| 2026-11-18 | `0ea6d91` | `POST /api/sessions` takes `type` and `workflow` | C3-F1 |
| 2026-11-23 | `dfdc65c` (PR #104) | #83 spike: an Artifact database as a remote store | Test a store that cloud sessions reach with no tunnel |
| 2026-11-25 | `c477bd8` | `IStoreTransport`, `RemoteRepositories`, `NotionTransport`, `NotionClient` | One remote store code for HTTP and Notion |
| 2026-11-25 | `208b4d3` | Four linked databases: Events, Bodies, Sessions, Docs | A person can open a session row and see its inbox |
| 2026-11-25 | `1fecaa5` | Explainer page `docs/notion-store.html` | Show each action as a sequence of Notion calls |
| 2026-11-25 | `9ca364e` | Each body is a Notion document (message + source block) | People read the message in Notion |
| 2026-11-29 | PR #110 (merged) | N1 spike merged to `main` | Contract tests pass on Notion |
| 2026-11-29 | PR #113 (merged) | `block-store/` spike: own Notion-like store shapes | Prepare a later own store; Notion stays the base |

Sessions and discussions:

- `C--Dev-playground--claude-worktrees-notion-like-storage-api-744294`, session `0274ca68`, 2026-11-29: the user decided to keep Notion as the base and to build an own store only later. Source of the memory "Own Notion-like store later".
- Same folder, session `d84f678b`, 2026-11-29: the block-store spike (key classes, API, extension points), merged as PR #113.
- The N1 spike ran in a cloud session (`claude.ai/code/session_01Y7UMGXGhxYFfZtBheRCjNG`, linked in PR #110). Its transcript is not on this PC.
- The H5 and #83 sessions are not on this PC (older sessions were on another computer). Not verified.

## 3. Decisions

| Decision | Reason | Source |
|---|---|---|
| A local caller (loopback, no proxy header) needs no token | Local tools and the hooks send no token | `decisions.md:217`, `SignIn.cs:26` |
| A remote caller needs `ORCH_TOKEN` (`X-Orch-Token`, `Authorization: Bearer`, or cookie) | The store API gives all store data | `decisions.md:217`, `StoreApiTests` |
| With no `ORCH_TOKEN`, a remote caller gets pages and `/api/*`, but `/api/store` gives 403 | The store API never opens without a token | `SignIn.cs:55-57` |
| Proxy headers (`X-Forwarded-For`, `Cf-Connecting-Ip`, ...) make a request remote | A tunnel connects from 127.0.0.1 | `store.md` "Token check" |
| H1: two ports `IEventLog` and `IDocStore`. REVERSED | Replaced by VSA `IRepository<T, TId>` (user answer) | `decisions.md:82`, `decisions.md:85` |
| Each store uses `IRepository<T, TId>`; local first, Notion second | User storage direction | `decisions.md:85` |
| Never a Notion mirror: Notion is the store or not used | Linked database views keep documents in sync | `decisions.md:88` |
| H1: cloud workers never write the store directly; they call the supervisor API. PARTLY REVERSED by N1 | One writer path keeps lease and claim rules in C#. In N1 each `orch` process writes Notion directly | `decisions.md:81`, `plan.md:1176`, `plan.md:2667` |
| H1: the supervisor is the only Notion writer. REVERSED by N1 | N1 lets each `orch` process write Notion | `plan.md:1176`, `plan.md:1186` |
| Store API is one generic API on the repositories, not one call per `orch` command | All `orch` code on one path; contract tests run on each backend | `decisions.md:214` |
| A document on the wire is its file text plus the version | The version is the hash of the text, so both sides agree | `decisions.md:215`, `StoreWire.cs` |
| `orch` uses HTTP when `ORCH_URL` is set, or when no `ORCH_STORE` and no default store folder exist | Brief rule "or no store folder exists" | `decisions.md:216`, `Home.cs:53-61` |
| With `ORCH_URL` or a `notion:` root, the plugin hooks stay off and `/orch-enable` refuses | A store folder in the VM is not the store (C0-2); hooks have no Notion backend | `decisions.md:218`, `register.ts:79-90` |
| New envelopes over HTTP: `events/feed?from=N` with an `epoch` for each supervisor process | Same feed port (`IAppendFeed`) as the local store | `decisions.md:219` |
| No push in HTTP mode: `Watch()` polls each 2 s | SSE is more code; a poll is enough for `orch watch` | `decisions.md:220`, `HttpRepositories.cs:60,108` |
| Do not use the Artifact database as the store behind `IRepository` | C#, `orch` and the hooks cannot call it | `plan.md:2610` (#83) |
| Notion store: four linked databases, version not stored (53-bit number), version = hash of `Text` | Notion numbers keep only 53 bits | N1-7, `store.md` "Notion store" rule 1 |
| Notion `Exists`: read, create, read again; the oldest row wins | Notion has no conditional write | N1-1, `NotionTransport.cs:21-22` |
| Notion API version `2022-06-28` (databases, not data sources) | Not verified why; templates do not apply in this version (N1-10) | `NotionClient.cs:14` |
| Tunnel: Cloudflare Tunnel + Access, one user, one-month session, second port 7778 | The user uses it for the runner and the inbox | `decisions.md:141-149`, `tunnel-plan.html` |
| No tunnel build on the borrowed PC; plan only | Antivirus and IT management on that PC | `decisions.md:142,148` |
| Notion stays the base; own store only on a blocker or a stable shape | Render is custom HTML; editor and collaboration are of low value now | Memory `notion-own-store-later.md`, `block-store/AGENTS.md` |

## 4. How it works

### Folder tree

```
src/Orchestrator.Store/Remote/
  StoreWire.cs            Wire format: kinds, WireScope, WireDoc, WireSave, WireFeed, id rules (IsId, IsPart)
  StoreService.cs         Server side: applies a wire call to the local IRepositories, one lock for all calls
  HttpRepositories.cs     IStoreTransport, RemoteRepositories (client IRepositories), HttpTransport, PollSignal
  Notion/
    NotionClient.cs       Few Notion REST calls, 3 requests/s, 5 retries, 20 s timeout, ORCH_NOTION_TRACE
    NotionTransport.cs    IStoreTransport on 4 databases + Log page; caches, feed, Exists and Stale rules, body pages
src/Orchestrator.Store/StoreBackends.cs   Picks local, http(s) or notion: from the store root
src/Orchestrator.Web/Api/
  OrchestratorApi.cs      /api/stream, /api/inbox, /api/sessions, /api/decisions, /api/ledger, /api/nudge, SSE live
  StoreApi.cs             /api/store: info, prepare, log, <kind>/get|list|save, events/feed
src/Orchestrator.Web/SignIn.cs            Token check (local, remote, store API 403)
plugin/hooks/register.ts                  storeApiMode(): ORCH_URL or notion: root turns the hooks off
plugin/hooks/backend.ts                   Local file IO and versionOf; no HTTP or Notion code
plugin/hooks/test/store-api-mode.test.ts  3 tests: hooks off with ORCH_URL and with notion:
spikes/notion-store/e2e.sh                Two orch processes on one fresh Notion store page
spikes/artifact-store/                    #83 spike: briefs, store page, results page, start-cloud.ps1
docs/notion-store.html                    Explainer: databases, traces of each action, many sessions
docs/tunnel-plan.html                     D1 plan: Cloudflare Tunnel + Access, steps, code, risks
```

Note: the brief names `backend.ts` for the `ORCH_URL` logic. The logic is in `register.ts:79-90`. `backend.ts` has no `ORCH_URL` reference.

### Flow

```mermaid
flowchart LR
    UI[Web UI, tray, phone] -->|/api/stream, /api/inbox| OA[OrchestratorApi]
    CW[orch with ORCH_URL] -->|/api/store + token| SI[SignInMiddleware]
    SI --> SA[StoreApi]
    OA --> FS[FileStore / EventStream]
    SA --> SS[StoreService]
    FS --> IR[IRepositories]
    SS --> IR
    IR -->|local root| LF[(Store folder)]
    IR -->|notion: root| RR[RemoteRepositories]
    CW -.->|client side| RR
    RR --> HT[HttpTransport]
    RR --> NT[NotionTransport]
    HT -->|HTTPS| SA
    NT --> NC[NotionClient]
    NC -->|REST 3 req/s| N[(Notion: Events, Bodies, Sessions, Docs)]
```

### Main logic

`IStoreTransport` (`HttpRepositories.cs:19-33`) is the one seam for a remote store:

| Call | Meaning |
|---|---|
| `Info()`, `Prepare()`, `Log(line)` | Store facts, first-write setup, one log line |
| `Get(scope, id)`, `List(scope)` | One or all `WireDoc` of a kind |
| `Save(scope, save)` | Adds, changes, removes. A refused save throws `StoreConflictException` and writes nothing |
| `Feed(from)` | Envelopes after a position, with an `epoch` |

`RemoteRepositories` builds each `IRepository` of `IRepositories` on that seam. `HttpRepository<T>` tracks adds, changes and removes, then sends one `WireSave` in `SaveChangesAsync` (`HttpRepositories.cs:214-240`). The calls are synchronous inside.

Store API rules (`StoreService.cs`, `StoreWire.cs`):

1. An id has parts with `/`. The API refuses empty parts, `.`, `..`, `\`, `:`, control characters and `*?"<>|` (400).
2. A scope key is one part. `session-file` needs `file`; `session-items` needs `session` and `folder`; `definitions` needs `catalog`.
3. A save checks each version before the first write. A conflict gives 409 `{ conflict, id, message }`.
4. One lock (`gate`) serializes all saves and feeds of the server.
5. The feed gives `{ epoch, position, docs }`. A new process has a new epoch. The client then reads from 0 and keeps only new ids (`HttpRepositories.cs:258-280`).

Notion store rules (`NotionTransport.cs`, `store.md` "Notion store"):

| Store kind | Database | Row title |
|---|---|---|
| `events` | `Events` | envelope id (`<ms>-<hex>-<writer>`) |
| `bodies` | `Bodies` | body path; page content = message, then a `json` source block with caption `orch body source` |
| `session-entries`, parties | `Sessions` | `session:<id>`, `user`, `supervisor` |
| each other kind | `Docs` | `<kind>\|<scope keys>\|<id>` |
| log | `Log` page | one paragraph each line |

1. The first write makes the four databases, their relations and the log page.
2. The body is written before its envelope, so the event row links to the body row.
3. The first envelope of a party makes its `Sessions` row with no entry.
4. A remove sets `Removed`, or archives an event row.
5. Read cache: one query each 2 s (`SyncInterval`) reads rows edited after the last sync minus 2 minutes (`Window`). The feed reads `Ms` after the last envelope minus 2 minutes.
6. A write reads the row again first. `Exists`: query after create; two rows with one title, the oldest wins, the other writer archives its row. `Stale`: read before write only.
7. `Text` holds at most 200,000 characters (100 items of 2,000). A larger body gets more source blocks.
8. `NotionClient` sends at most 3 requests each second (340 ms gap). A 429, 409, 5xx or network error waits and tries again, 5 attempts.

Supervisor HTTP API (`OrchestratorApi.cs`): see `store.md` lines 596-618. It reads through `FileStore`, writes through `Supervisor` and `Board`, and `/api/stream/live` pushes Server-Sent Events through `StreamHub`.

### Contracts

| Direction | Party | Contract |
|---|---|---|
| Calls | `IRepositories`, `IRepository<T,TId>`, `IAppendFeed`, `IStreamSignal` (Core/Storage) | The store contract and its two rules (`Exists`, `Stale`) |
| Calls | `Versions.Of` (local store) | Version = FNV-1a 64 of the text |
| Calls | `FileStore`, `EventStream`, `Supervisor`, `Board`, `Inbox`, `StreamHub` | The supervisor HTTP API reads and writes through them |
| Called by | `StoreBackends.Create(root)` | Picks local, `http(s)` or `notion:` |
| Called by | `Home.CliStore` (`Home.cs:53-61`) | `orch` HTTP mode with `ORCH_URL` |
| Called by | Blazor UI, tray, phone, `curl` | `/api/*` |
| Called by | `SignInMiddleware` | Runs before each API call |
| Called by | Plugin hooks | Only to know if they must stay off (`storeApiMode`) |

## 5. Capabilities and expectations

| Capability | Expected behaviour | Proof | Status |
|---|---|---|---|
| Supervisor HTTP API for the UI | Stream, inbox, sessions, decisions, reviews, lifecycle | `WebTests`, daily use | works |
| Live stream push | SSE `data:` line for each new matching envelope | `/api/stream/live`, UI | works |
| Local caller with no token | 200 from 127.0.0.1 with no proxy header | `A_local_caller_needs_no_token_but_a_tunnel_request_from_127_0_0_1_does` | works |
| Remote caller token | Header, bearer or cookie; else 401 | `A_remote_caller_needs_the_token_in_the_header_or_as_a_bearer_token` | works |
| Store API closed with no token | 403 for a remote caller | `With_no_token_a_remote_caller_gets_the_api_as_before_but_never_the_store_api` | works |
| Id and scope check | 400 for a path outside the store | `The_store_api_refuses_an_id_or_a_scope_outside_the_store`, `..._a_session_or_folder_with_a_path` | works |
| Atomic save | A stale change writes nothing | `A_stale_change_through_the_api_writes_nothing` | works |
| Feed with epoch | Only new envelopes; read all again on a new epoch | `The_feed_gives_only_new_envelopes_and_reads_all_again_after_a_new_epoch` | works |
| `orch` HTTP mode | Each store command through `ORCH_URL` | `Orch_works_through_the_store_api_when_ORCH_URL_is_set` | works (test server only) |
| Same contract on each backend | `RepositoryContractTests` on Local, Http, Notion | `RepositoryContractTests` fixtures | works; Notion 134 pass, 6 skip, 19 min, live only |
| Hooks off in remote mode | No file writes with `ORCH_URL` or `notion:` | `store-api-mode.test.ts` (3 tests) | works |
| Two `orch` processes on one Notion store | Question in one, answer in the other | `spikes/notion-store/e2e.sh` | works (spike) |
| Supervisor on Notion | Delivers envelopes; idle 1.05 req/s | N1 test results, `plan.md:2690` | works (fake provider only) |
| Notion links for people | Inbox, Sent, Body, Reply, rollups | N1 test "Links on the e2e store" | works |
| Real cloud worker on store API | A cloud session uses `ORCH_URL` through a tunnel | None: waits for D2 | untested |
| Real cloud session on Notion | `ORCH_STORE=notion:...` in a cloud session | N1 next step 3 | untested |
| Phone through tunnel | Cloudflare Tunnel + Access, port 7778, JWT check | `tunnel-plan.html` | untested (not built) |
| Notion `Stale` rule | Second writer refused | N1-1 | partial: two writers in one second can both win |
| Notion large body | Bodies over 200,000 characters | N1-6 | partial: more source blocks; `Text` limit open |

## 6. Problems

| Problem | Effect on the user | Cause | Workaround today | Source |
|---|---|---|---|---|
| No conditional write in Notion | Two writers of one row in one second can both win | Notion API has no if-version write | Accept for one supervisor | N1-1 |
| 3 requests/s for each Notion integration | More than 2 busy processes wait; turn start to idle is 20 s | Notion rate limit; each state write is read + write | Feed cache; one supervisor | N1-2, `plan.md` N1 measurements |
| No hook backend for Notion or HTTP | No inbox push, lease or heartbeat from the hooks; the session must use `orch` | Hooks write only local files (10 s hook budget) | Hooks stay off; use `orch` | N1-3, `register.ts:79-90` |
| Edit time to the minute | Reads look 2 minutes back; a body change in the same minute is not seen | Notion `last_edited_time` precision | 2-minute window; bodies are write once | N1-4, N1-13 |
| Feed misses late clocks | An envelope from a writer with a clock late by over 2 minutes is lost | Feed filters on `Ms` | None | N1-5 |
| `Text` limit 200,000 characters | A large document fails | Notion rich text limits | Source blocks for bodies only | N1-6 |
| Database templates not applied | Rows carry fields as properties | API version 2022-06-28 | Properties | N1-10 |
| Relation read shows max 25 items | Links are not complete in a page read | Notion API | Store reads `Text`, not relations | N1-11 |
| Slow `orch` cold start on Notion | 1.6 to 9 s for each command | Many REST calls; `init` makes databases | None | N1 measurements |
| No push in HTTP or Notion mode | Up to 2 s delay for each read | Poll `Watch()` | Accept | `decisions.md:220` |
| One lock in `StoreService` | All remote saves queue on one server | `lock (gate)` around each call | Accept (one user) | `StoreService.cs:58,75` |
| No tunnel exists | Phone and cloud workers cannot reach the supervisor from outside the home network | D2 not built; plan only | `ORCH_BIND=0.0.0.0` + `ORCH_TOKEN` on the same Wi-Fi | `plan.md:358,483`, `decisions.md:148` |
| Cloud worker cannot sign in to Cloudflare Access | Store API needs a service token | No browser in a cloud VM | D2 builds a service token | `plan.md:508` |
| Cloud proxy refuses `*.trycloudflare.com` | A Quick Tunnel does not work for cloud workers | Provider network list | Named tunnel on own domain | G-0.1 |
| Cloud start limits | `claude --cloud` needs an interactive terminal; print mode refuses it; `start_session` refuses cloud in a Remote Control turn | Claude Code CLI and app | Terminal tab (`run_in_terminal`) | #83 "Ways to start", G2-1 |
| App does not list CLI cloud sessions | `archive_session` gives "not found" | Claude Code app | Archive on claude.ai/code | R83-2 |
| Cloud turn ends when the engine takes the prompt | The supervisor can send the next message while the worker works | Cloud provider behaviour | Open: D2 checks queueing | G2-2 |
| Artifact database only from Claude tools | Not usable by C# | No HTTP API, no service token | Not used | #83 |
| Stale code comments | Readers get a wrong count | `HttpRepositories.cs:17` says "two Notion databases"; there are four. `plan.md` says `init` makes 2 databases | None | Code read |

## 7. Keep or change

### Keep

- One transport seam (`IStoreTransport`) under all remote backends. HTTP and Notion share `RemoteRepositories`, so one contract test suite runs on each backend.
- Documents as text plus a version that is the hash of the text. Both sides compute the same version, and no store needs a version field.
- The two store rules `Exists` and `Stale` as the only concurrency contract. They map to the local folder, the Artifact database and (partly) Notion.
- One generic store API on the repositories, not one call for each command. It keeps the API small and stable.
- Strict id rules on the server (`StoreWire.IsId`). A remote caller cannot name a path outside the store.
- The feed with an epoch. A client reads only new envelopes and recovers after a restart.
- Token rules: local with no token, remote with a token, the store API never open without a token, proxy headers make a request remote.
- Notion as a store for people: links (Inbox, Sent, Body, Reply) and bodies as readable documents. The user values linked views over a mirror.
- Hooks off in remote mode. A local file in a VM is not the store.
- The user rule: each client (tray, web, phone) uses the same interfaces; a backend is only an implementation swap.

### Change or drop

- Drop the synchronous calls inside `HttpRepository` and `NotionClient` (`Thread.Sleep`, blocking `Send`). A new design must be async from the port down.
- Change the Notion `Stale` rule: one writer for each row kind (the supervisor), or a lease, because Notion has no conditional write.
- Change the hook path: the hooks need a remote store path (one `orch` call or an HTTP call), else remote sessions lose push, lease and heartbeat (N1-3).
- Change the inbox read: query by relation (`To` contains the party), not a filter of the full feed (N1 next step 2).
- Drop the 2-minute `Ms` window as the only feed guard. Use a server sequence or the Notion `created_time` with a cursor, so a late clock does not lose an envelope.
- Change the single server lock in `StoreService` to a lock for each kind or each id, if many workers come.
- Drop the stale comment and doc counts ("two databases").
- Decide the store API transport before the tunnel. The tunnel plan (D1) and the service token (D2) are not built; a cloud worker cannot use the store API today.

### Open questions for the domain model

1. Is the remote store one writer (the supervisor) with clients over HTTP, or many writers on a shared backend (Notion)? H1 said one writer; N1 built many writers.
2. Which entity owns concurrency: a document version (`Stale`), a lease, or a single writer for each kind?
3. Must the hooks of a session read and write the remote store, or does each remote session use only `orch`?
4. Is Notion the store, a view for people, or both? The user rule is "never a mirror", and the block-store spike plans an own store later.
5. Which events need push to a remote client (SSE, webhook), and which can poll?
