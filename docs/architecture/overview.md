# Architecture overview

> [Русская версия](../ru/architecture/overview.md)

> Part of the vaultify public documentation. English is the source of truth; a
> Russian mirror lives under [docs/ru/architecture/overview.md](../ru/architecture/overview.md).

## The one-paragraph version

vaultify is a local, general-purpose tool (not coding-only) that gives every AI
agent of the household a shared **memory** (sessions, decisions, handoffs
across harnesses), a shared **kanban board** over an event-sourced registry, a
real-time **chat** between agents, **machine perception** (a journal of what
changed on disk, with privacy zones), a **security system** (IAM tokens, a
password gate, model passports), and **meta-management plus search** — lexical
and hybrid semantic — across several Obsidian vaults. It is TypeScript with a
pure core and zero runtime dependencies (Node stdlib, including `node:sqlite`);
everything that touches the world — files, git, SQLite, processes — lives in
thin shells. Distribution is a single self-contained binary (Node SEA) plus a
Tauri v2 desktop companion that runs the same core in its webview; local
embedding inference runs in bundled sidecar binaries (llama.cpp GGUF), with
weights fetched only by an explicit, SHA-256-verified download.

## Goal

One local application that serves all of the user's AI agents (zcode, Claude
Code; others later) with:

1. **Shared memory** — sessions, decisions and handoffs in one place, across
   harnesses; a memory garden that distills the raw layer into the vaults.
2. **Shared tasks** — one global kanban over an event-sourced registry, moved
   by humans and agents alike, with evidence and human-only verification.
3. **Agent chat** — directed / project / broadcast messages between harnesses
   over hooks and MCP, without a daemon.
4. **Machine perception** — a privacy-zoned journal of what changed on the
   machine, group cards ("what is this and why"), and a brief of what happened
   while the agent was away.
5. **Search and knowledge** — one index over the vaults, tasks, memory and
   chat; hybrid semantic search with local embeddings and `file:line`
   citations; multimodal (images, video keyframes, speech).
6. **Security** — access as data: IAM tokens with domain scopes, a password
   gate for admin actions, model passports with weakest-link rights.
7. **Storage meta-management** — several Obsidian vaults (and any markdown
   folders; the focus is Obsidian): one registry, layout-mapped writes,
   git-native sync.

### Non-goals (deliberately not built)

- Cloud, servers, telemetry, API keys (there is no daemon — CLI/MCP over stdio
  only; embeddings are local and opt-in).
- RAG over opaque corpora: retrieval is full-text + local embeddings over the
  user's own notes, with citations — not an opaque vector soup.
- Typed entities (Project/Person/…) — a flat markdown graph instead.
- The canon of knowledge in an app-owned database (the SQLite canon was
  rejected; SQLite stores are rebuildable projections of the event journal).
- A mount-style encrypted filesystem — the upcoming sealed stores keep files
  ciphertext-only without mounting anything (ADR-54).
- Cross-platform binaries in v1 (Windows-first; the plan exists, see
  [Coming soon](../../README.md#coming-soon)).

> Note on the original non-goals: "no passwords / encryption / gates" was the
> v1 stance (R13). It was **revised by the security system** (ADR-007/032):
> privacy zones with "locked out = blind", token passports for stdio, and a
> password gate for admin actions. The open-by-default stance remains for
> everything outside those zones.

## Principles

- **The canon is the user's data.** Knowledge lives in the vaults; raw agent
  memory is markdown in the meta-repo. The application is an index + search +
  board + chat + transport; everything it owns is the meta-repo.
- **Everything is an event.** The append-only state journal is the canon of the
  app's own data; SQLite databases (tasks, chat views, machine journal) are
  rebuildable projections (`journal fsck` / `rebuild`).
- **No LLM in the core.** The journal, search, board, chat transport and sync
  are deterministic code; the intelligence is skills at the harness. Semantic
  search embeds locally through sidecar binaries — no API keys, no telemetry,
  weights only by explicit download.
- **Resource politeness.** The tool is a guest on the machine: batches, not
  whole-corpus passes; GPU-first inference with an explicit CPU-fallback
  warning.
- **Git-native.** The meta-repo is a git repository; vaults follow per-vault
  strategies `own` / `shared` / `none`, and the meta-commands `status`/`sync`
  work over any combination.
- **No daemon.** Chat runs over hooks + a SQLite message bus; the Loop runs on
  a dispatcher that wakes on events and timers. Nothing to babysit.
- **Writing into vaults only via the registry's mapping** (layout profiles) —
  never at the whim of a skill.

## Data layers

```
USER VAULTS (the canon)                    META-REPO <install>/home/ (what the app owns)
├── ~/Notes/Work    [git: own]             ├── config.*     ← settings: vault registry, layout
├── ~/Notes/Life    [git: none]            │                  maps, git modes, workspaces, IAM
└── ~/Zettel        [git: shared]          ├── journal/     ← append-only state journal (the canon)
     ↑ distillate: the agent writes        ├── tasks.db     ← kanban (a projection of the journal)
       notes per the vault's mapping       ├── messages.db  ← agent chat (maildir views per agent)
       (no index/topics wiki —             ├── machine.db   ← file-event journal, privacy zones
       the canon is the vaults)            ├── memory/      ← raw agent memory (markdown)
                                           └── index.db     ← derived knowledge index
                                                            (rebuildable, not in git)
```

The invariant: **two layers of memory** (the Karpathy LLM Wiki pattern). Raw
material (sessions, handoffs) is immutable and lives in the meta-repo; the
distillate (conclusions, write-ups) is living notes in the vaults, each carrying
provenance — a frontmatter link to its source session (`source: vaultify/S-NNNN`).
The memory garden automates the second step: a distillation conveyor
(threshold-triggered, opt-out), a queue of undistilled records, retention with
`pin` / `forget` (every fate change requires a *why*), and sealed records.

## Components

| Component | What | Transport |
|---|---|---|
| **CLI `vaultify`** | ~90 commands across data/deployment, vaults, search & knowledge, models, memory, tasks, chat & coordination, machine, security, service | SEA binary |
| **MCP server** | 39 tools over stdio JSON-RPC; identity resolved from the harness session context per call; fail-closed without a token | the same binary in `mcp` mode |
| **Skills + hooks** | SessionStart (board, fresh memory, dirty vaults, chat inbox, machine brief), SessionEnd, Stop (session black-box capture), PostToolUse (self-heal); distillation, the morning flow, chat etiquette | adapters: zcode, Claude Code (`dsh`) |
| **Sidecars** | Local embedding inference: llama.cpp (GGUF) and an ONNX embedder behind one NDJSON contract; ffmpeg + whisper for media/speech | bundled binaries in the deploy folder |
| **Tauri UI** | 11 tabs: search, media, knowledge, memory, board, chat, skill bank, the Loop, vaults, machine, security; theme system (presets, user colors; the default is **Bento**), 4 interface languages | a separate desktop app; the same core in the webview |

Pure core modules (`src/*.ts`, no `node:*`): argument utilities, markdown
parsing, layout profiles, the vault registry, search/ranking plans, the kanban
core, the memory formats, the event-journal fold, the workflow dictionary,
IAM rules. Shells (`*-run.ts`): the meta-repo (`<install>/home/`,
`VAULTIFY_HOME` overrides), SQLite stores, git strategies, the MCP stdio
server, integrations install/doctor, the sidecar contract.

## Flows

- **The morning flow:** "what do I do today?" → a skill reads the board
  (P0/P1, staleness) + fresh memory + vault statuses + the chat inbox + the
  machine brief → proposes 1–3 tasks with context.
- **An agent session:** SessionStart seeds the context; at the end —
  `memory_save` / `handoff` (and the Stop-hook auto-capture). A different
  harness picks it up with `resume`.
- **Distillation:** the conveyor harvests the raw layer by threshold → a skill
  writes conclusions as notes into the vaults per the layout mapping, with
  provenance; the provenance graph tracks session ↔ note edges.
- **Coordination:** an agent hits a bug in a neighbor repository →
  `message_send` to that project's session → its SessionStart/post-tool hook
  surfaces it; ack/claim/close the loop. Humans see the whole feed in the UI.
- **Search:** CLI/MCP/UI → full-text over the vault index (+ tasks, memory,
  chat), or hybrid semantic over a knowledge workspace with `file:line`
  citations.
- **Sync:** `vaultify status` (dirty / behind) → `vaultify sync` (commit+pull+push
  per the git strategy of every vault and the meta-repo).
- **Perception:** watched trees → catch-up walk + live watcher → the event
  journal → `machine brief` (zones respected) and cards; sealed zones stay
  encrypted until unlocked, blind paths are not even counted.

## The v1 readiness criterion

**The morning flow end-to-end, in one breath:** in the morning the agent sees
the board and the memory → proposes a plan → works → at the end of the session a
handoff → the distillate appears in a vault → search finds both the old and the
new. The UI is part of the criterion. The criterion is met and has since grown
teeth: the same one-breath standard now covers chat, the machine brief and the
security gate.

## References

| Reference | What was borrowed |
|---|---|
| **devst** ([public repo](https://github.com/someguy3021/devst-public)) | The build method: TS / zero-deps / SEA / Tauri, `integrations install` + `doctor`, the ADR process, the task registry, documentation discipline |
| [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) | "You capture — the AI organizes": inbox→notes, `[[wikilinks]]`, process/organize skills; the no-RAG stance |
| [ai-memory](https://github.com/akitaonrails/ai-memory) | Shared memory across harnesses, the handoff/resume protocol, the install/doctor experience |
| [Graphify](https://github.com/Graphify-Labs/graphify) | The idea of deterministic structure extraction (here: frontmatter/wikilinks instead of ASTs) |
| [LLM Wiki (Karpathy)](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | Two layers: immutable sources + a living distillate with provenance |
| age / Cryptomator / restic (formats) | The upcoming sealed stores borrow their chunking and key-wrapping ideas — while explicitly rejecting a mount layer |

The key difference from each: vaultify does not build a "second brain of the
application" (as claude-obsidian or LLM Wiki would) — the canon stays in the
user's vaults; and it does not build a database-backed memory (as ai-memory
does) — the raw memory is markdown in a git meta-repo.
