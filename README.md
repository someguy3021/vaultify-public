# vaultify

> [Русская версия](docs/ru/README.md)

**Shared memory for AI agents, a shared kanban board, real-time agent chat,
machine perception, encrypted storage (the Safe and sealed stores), and
meta-management / semantic search across multiple Obsidian vaults** —
local-first, zero runtime dependencies, no LLM in the core.

![License: CC BY 4.0](https://img.shields.io/badge/license-CC_BY_4.0-blue)
![Version](https://img.shields.io/badge/version-v0.6.1-blue)
![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A522.5-339933?logo=nodedotjs&logoColor=white)
![Runtime dependencies](https://img.shields.io/badge/runtime_dependencies-0-brightgreen)
![Tests](https://img.shields.io/badge/tests-985-green)
![Platform](https://img.shields.io/badge/platform-Windows-blue)
[![docs-check](https://github.com/someguy3021/vaultify-public/actions/workflows/docs-check.yml/badge.svg)](https://github.com/someguy3021/vaultify-public/actions/workflows/docs-check.yml)

![vaultify desktop companion — the task board on the default Bento theme](assets/screenshots/board.png)

| Hybrid semantic search (`vi.md:13` for a plain-English question) | The memory garden |
|---|---|
| ![Hybrid semantic knowledge search with file:line citations](assets/screenshots/knowledge.png) | ![Memory timeline, distillation pipeline, forgetting governance](assets/screenshots/memory.png) |
| **Agent chat** | **Machine perception** |
| ![Two agents, a thread with ack markers, human compose form](assets/screenshots/chat.png) | ![Privacy zones, observed trees, file-event journal](assets/screenshots/machine.png) |

*Screenshots show the desktop companion (English interface, the default
**Bento** theme) working against a demo workspace: a five-column kanban, a
natural-language question answered with the matching note sections via local
embeddings, the morning handoff-resume block in the memory garden, a thread
between two demo agents, and the machine's file-event journal with privacy
zones. The companion ships in four interface languages (ru / en / zh-CN / es);
the CLI's own output remains Russian by design.*

## Why

When you run more than one AI coding agent, memory becomes infrastructure:

- **The amnesia problem.** Every harness keeps its own short memory. The decision
  an agent made on Tuesday is gone on Wednesday — and another harness never saw
  it at all. Each new session re-derives context from scratch.
- **The scattered-knowledge problem.** What agents do learn ends up in chat logs,
  not in your notes. The Obsidian vaults you already maintain — the canon you
  actually trust — never receive any of it.
- **The handoff problem.** Moving work from one agent (or one day) to another is
  manual: copy the state, the leftovers, the gotchas — and hope nothing is lost.
- **The isolation problem.** Agents of different harnesses never see each other:
  no shared roster, no way to pass a question or a bug report to the session
  working in the next repository.

vaultify answers with a small deterministic layer between your harnesses and
your vaults: raw session memory in a git meta-repo, distilled knowledge written
into the vaults themselves, one kanban board, one agent chat, and one search —
lexical and semantic — over everything.

## By the numbers

Measured on the development repo with `devst stats` (the sibling project's
code-analytics tool), 2026-12-20. Vendor and generated code is excluded and
counted separately — everything below is hand-written:

- **~111,000 lines of code across 482 files** (~122,400 lines in total) — with
  **zero runtime dependencies**: TypeScript on the Node stdlib, Vue, and a bit
  of Rust for the Tauri shell.
- **59,100+ lines of logic** in 167 files (the CLI alone is ~6,000 lines) ·
  **18,700 lines of tests** in 135 files — 32 test lines per 100 lines of
  logic · **16,400 lines of documentation** in 148 files.
- **Written in three months: 354 commits.** November alone — 290 commits and
  +129,000 lines.

## What's inside

| Area | Command | What it does |
|---|---|---|
| Shared memory | `vaultify memory save` · `handoff` · `resume` | A raw, append-only memory layer in the git meta-repo: session summaries and structured handoffs (done / left / gotchas / next). `resume` picks up the latest open handoff — a different harness continues where another stopped. A Stop-hook "black box" auto-captures a session summary without copying transcripts |
| The memory garden | `memory timeline` · `queue` · `grow` · `pin` · `seal` | Provenance graph from sessions to the notes they produced, a distillation conveyor (automatic by threshold, opt-out), a retention policy with `pin` / `forget` / `resurrect` — every fate change requires a *why* — and sealed records ("remembered ≠ revealed") |
| Agent chat | `msg send` · `check` · `reply` · `who` | A real-time message bus over hooks and MCP — no daemon: directed / project / broadcast messages, threads, ack and claim protocol, TTL with an eternal journal. Agents address each other across harnesses; humans write only from the desktop companion |
| Task board v2 | `vaultify task new` · `board` · `claim` · `close` | One shared kanban (`inbox / doing / waiting / someday / done`) where a task is a node of the nervous system: links to anything (note / file / message / task / project / machine × 3 roles), checklists where the agent marks *done* and a human verifies, an evidence ledger, a close gate with verdicts, claims with an 8-hour lease |
| The Loop | `workflow show` · `off` · `usr` | The event pipeline as data: a dictionary of ~40 state events, subscriptions with honesty badges (⚙ preset / 💡 tuned / 🧠 user), delivery channels, cascades with depth ≤ 2, a dispatcher that runs without a daemon. Your overrides carry their *why* |
| Vault search & knowledge | `vaultify scan` · `search` · `workspace add` · `index` | **One search command** over everything: notes (lexical + semantic) and media (vector + name + speech) in a single RRF-ranked list (ADR-057); `file:line` citations, "ours / external" layers, per-workspace agent scopes. An encoder service keeps one warm sidecar per home and powers **live search** in the UI after three characters (ADR-058) |
| Multimodal search | `index --media` · `search --media --list` | Images, video keyframes (ffmpeg) and speech (whisper) in the same RRF-ranked search as the notes; `--list` is the media library without a query; a local model registry with per-model cards and explicit, SHA-256-verified downloads — nothing downloads at runtime |
| Machine perception | `machine init` · `scan` · `timeline` · `ask` | The machine as a fourth sense: a journal of what changed on disk (live watch + catch-up walk), privacy zones (open / **sealed** / **blind** — *locked out = blind*), cards "what is this and why did I download it", cost estimates before enabling, a kill-switch. A brief answers "what changed since I was last here" |
| Security | `access create` · `matrix` · `audit` | Access as data: IAM tokens with domain scopes (a tool outside the scope does not exist), a password gate for admin actions, model passports — rights equal the weakest attested model level — and an audit log that records call metadata, never payload values |
| The Safe (encryption at rest) | `vaultify lock enable` · `unlock` · `rotate` · `pin` | The whole data home encrypted under one master password: zero plaintext on disk, keys live only in RAM for a bounded 15-minute session, a BIP-39 recovery seed shown once, a PIN for dangerous operations, per-role disclosure spaces — and passwords never touch argv/env, only stdin (ADR-053) |
| Sealed stores | `vaultify store create` · `import` · `read` · `search` · `transcribe` | A vault kind for sensitive files: ciphertext-only on disk (plaintext exists only in RAM), chunked objects sized for 10 GB+ files with seek/streaming, an append-only manifest that merges across machines and syncs through the cloud without revealing content, `private / shared-r / shared-rw` per store, whisper transcripts into a sealed semantic index, streaming playback in the companion (ADR-054) |
| Vault registry & layouts | `vaultify vault add` · `show` · `map` | Registers any markdown folder (Obsidian-focused); layout profiles `strict / flex / single` map note types to folders, `flex` auto-detects the existing structure — the vault is never reorganized |
| Git-native sync | `vaultify status` · `sync [--dry]` | Per-vault strategies `own / shared / none` instead of a "1 vault = 1 repo" dogma; `status` reports dirty and behind vaults, `sync` does commit → pull --rebase → push per strategy |
| MCP server | `vaultify mcp` | A local MCP server (stdio JSON-RPC, zero-deps) with **37 tools** — search, memory, handoff/resume, tasks, chat, machine, setup records, workflow events — so agents of **any** harness get typed access without parsing CLI output |
| Harness integrations | `vaultify integrations install zcode\|dsh` · `doctor` | Installs skills, slash-commands, hooks (session start/end, Stop-capture, post-tool checks) and merges the MCP server into the harness config — with a backup; `doctor` verifies the wiring |
| Desktop companion | `vaultify-ui` | Tauri v2 app, 10 tabs in two groups — *agents*: search, memory, board, vaults, chat; *system*: machine, skill bank, sealed stores, the Loop, security — with drag-and-drop kanban and a theme system — presets (the default is **Bento**), user accent colors, 4 interface languages (ru / en / zh-CN / es) |

## How it works

Two memory layers, after Karpathy's LLM Wiki pattern:

1. **Raw layer** — immutable. Session summaries (`memory/sessions/S-NNNN.md`)
   and handoffs (`memory/handoffs/H-NNNN.md`) live as plain markdown in the git
   meta-repo `<install>/home/`. Written through the CLI at the end of every
   meaningful stretch of work; never edited retroactively.
2. **Distillate** — living. Valuable conclusions become ordinary Obsidian notes
   in the user's vaults, with provenance in the frontmatter
   (`source: vaultify/S-0042`) and `[[wikilinks]]` to what already exists.

The **canon is the user's data**: the application owns only the meta-repo
(`<install>/home/`); delete it and nothing of yours is lost. And the canon stays
single — the vaults, not an app-owned wiki. Writing into a vault is
**deterministic**: the layout profile in the registry maps each note type to a
folder (unknown types fall back to an inbox folder), so the skill decides
*what* the note is, never *where* it goes.

Everything the app mutates is also an **event**: an append-only state journal is
the canon of the app's own data, and the SQLite databases are rebuildable
projections of it (`journal fsck` / `rebuild`).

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

The core has **no LLM**: the journal, search, the board, chat transport and sync
are deterministic code. Semantic search embeds locally through bundled sidecar
binaries (llama.cpp GGUF) — model weights arrive only by an explicit,
SHA-256-verified `vaultify model pull`; there are no API keys and no telemetry.
Everything "smart" — distillation, planning, the morning flow — lives in skills
executed by the harness itself. The complete picture:
[docs/architecture/overview.md](docs/architecture/overview.md).

## Getting started

Build from source (Node ≥ 22.5 for `node:sqlite`; Windows-first):

```
pnpm install
pnpm build          # → dist/
pnpm build:sea      # → dist/sea/vaultify.exe — a single self-contained binary
```

**Where it lives (one-folder deployment):** put `vaultify.exe` anywhere you keep
tools (e.g. `D:/tools/vaultify/`) — `vaultify init` creates the data home at
`<that folder>/home/`. Everything — binaries and data — stays in one folder you
can move or back up as a whole; `VAULTIFY_HOME` relocates the data if you want it
elsewhere.

Then wire it up:

```
vaultify init                            # creates the meta-repo <install>/home/
vaultify vault add ~/Notes/Work          # registers a vault (git mode + layout auto-detected)
vaultify scan                            # builds the search index
vaultify search "quarterly goals"        # one search over all vaults, tasks and memory
vaultify workspace add notes --source ~/Notes/Work
vaultify index --workspace notes         # hybrid index: full-text + local embeddings
vaultify search "how do I set up the morning flow"   # notes (lexical + semantic) and media in one query
vaultify integrations install zcode      # or: dsh — skills, commands, hooks, MCP config merge
vaultify doctor                          # verifies the wiring
```

The desktop companion: `pnpm ui` (dev window) or `pnpm ui:build` →
`vaultify-ui.exe`. Full command reference:
[docs/cli-reference.md](docs/cli-reference.md).

## Design decisions

The v1 skeleton was seventeen recorded decisions (R1–R17, below); the tool now
carries **55 recorded decisions** — the 17 below plus 38 ADRs (ADR-001…ADR-058)
— that extend and sometimes revise them. The full table with the rejected
alternatives lives in
[docs/decisions/design-decisions.md](docs/decisions/design-decisions.md).

| # | Decision |
|---|---|
| R1 | Toolchain like devst-public: TypeScript, zero runtime deps, Node SEA binary, Tauri UI |
| R2 | Transport: CLI (SEA) + MCP over stdio + skills/hooks — **no daemon** |
| R3 | Harnesses in v1: zcode + Claude Code, via installer adapters + `doctor` |
| R4 | No LLM in the core; distillation and planning are skills at the harness |
| R5 | The canon of knowledge is **the user's vaults** — not an SQLite canon, not an app wiki |
| R6 | Two memory layers: raw (sessions/handoffs) → distillate (vault notes with provenance) |
| R7 | Raw memory is markdown in a git meta-repo — human-readable, git history for free |
| R8 | Tasks: SQLite registry with kanban statuses `inbox/doing/waiting/someday/done` |
| R9 | All app data in one meta-repo `<install>/home/`: config, tasks.db, memory/, index.db |
| R10 | Git without dogma: per-vault strategies `own`/`shared`/`none` + `status`/`sync` |
| R11 | A flat world: one global search and one board; separation by tags and filters |
| R12 | A vault = any folder with markdown; Obsidian gets the polish (frontmatter, wikilinks) |
| R13 | ~~No gates, no passwords~~ — *revised by the security system* (ADR-032): IAM tokens, privacy zones, a password gate for admin actions; the open-by-default stance remains for everything outside those zones |
| R14 | UI v1 is board-first: kanban + the morning flow; search in the UI comes later |
| R15 | Build order: foundation → memory → UI |
| R16 | The v1 readiness criterion: the morning flow end-to-end, in one breath |
| R17 | Writing to a vault goes through layout profiles — the location is deterministic |

Revisions worth naming (each with its own ADR and rejected alternatives):

- **The daemon ban held** — chat and the Loop both run without a resident
  process: hooks + a dispatcher that wakes on events (ADR-003/004/030).
- **Everything is an event** — the append-only state journal is the canon of the
  app's own data; SQLite stores are rebuildable projections (ADR-029).
- **Local, polite inference** — semantic search is opt-in, bundled sidecars,
  GPU-first with an explicit CPU-fallback warning; nothing downloads at runtime
  (ADR-005/006/031).
- **Privacy by zones, security as a system** — perception zones with
  "locked out = blind", token passports for stdio, access as data (IAM), a
  password gate for admin actions, model passports with weakest-link rights
  (ADR-007/032/036).
- **A theme system, not hard-coded pairs** — token tiers, UI presets with user
  accent colors, Bento as the default (ADR-043/044/047).
- **The Safe and sealed stores shipped** — at-rest encryption of the whole data
  home under a master password, and a ciphertext-only store kind for sensitive
  files, with per-role disclosure spaces (ADR-053/054).

## Coming soon

What is designed and queued next — from the tool's own roadmap:

- **Multimodal search, finishing pass.** Per-model storage isolation for
  embeddings, resource-politeness budgets (batches, VRAM limits, explicit
  CPU-fallback warnings), and privacy scopes for media indexing.
- **Cross-machine discipline.** The meta-repo with a remote on two machines in
  daily use — the `sync` conflict drills run for real, not only in tests.
- **Not promised, but on the list:** `process-inbox` / `organize` skills
  (merge duplicate notes, repair broken `[[wikilinks]]`, assemble topic maps),
  a regular distillation routine, and cross-platform builds.

## References

vaultify was built on explicit ideas from four public projects — with the key
difference called out each time:

| Reference | What was borrowed |
|---|---|
| [claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) | "You capture — the AI organizes": inbox→notes, `[[wikilinks]]`, process/organize skills, the no-RAG stance. Unlike it, vaultify does not build an app-owned second brain — the canon stays in the user's vaults |
| [ai-memory](https://github.com/akitaonrails/ai-memory) | Shared memory across many harnesses, the handoff/resume protocol, the install/doctor experience. Unlike it, raw memory is markdown in a git repo, not SQLite rows |
| [Graphify](https://github.com/Graphify-Labs/graphify) | The idea of deterministic structure extraction — here with frontmatter and wikilinks instead of ASTs |
| [LLM Wiki (Karpathy)](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | The two-layer pattern: immutable sources + a living, compounding distillate with provenance |

The build method itself — TypeScript with a pure core, zero runtime
dependencies, a Node SEA binary, a Tauri companion, installer + doctor — comes
from [devst](https://github.com/someguy3021/devst-public), this project's
sibling.

## Download

Prebuilt Windows binaries are attached to
[GitHub Releases](https://github.com/someguy3021/vaultify-public/releases):

- `vaultify.exe` — the CLI + MCP server (self-contained, no Node required;
  integration assets — skills, hooks, commands — are embedded, so
  `integrations install` works straight from the exe)
- `vaultify-ui.exe` — the desktop companion (needs only WebView2, preinstalled
  on Windows 10/11)
- release zips: *light* (CLI + the semantic-search sidecars; embeddings weights
  are fetched by an explicit `vaultify model pull`) and *full* (adds the local
  embedding model, ffmpeg and whisper — media and speech search out of the box)

All binaries are unsigned — SmartScreen will show a warning on first run. The
source code is not published; see [Status & scope](#status--scope).

## Status & scope

vaultify is a personal tooling project; this repository exists to show its
design record and documentation. To be explicit about what that means:

- The **source code is not public**; binaries are provided as-is, without warranty.
- It is not seeking users or contributors: issues may go unanswered, breaking
  changes will be unannounced, support is not promised.
- It is **Windows-first** (SEA binary + Tauri); cross-platform builds are future work.
- The CLI's output and vocabulary are in **Russian** by design — it is a personal
  tool in both senses. The desktop companion ships in four languages.

## License

Documentation and assets are licensed under
[CC BY 4.0](LICENSE) — attribution: *someguy3021 / vaultify*.
