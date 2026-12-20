# Design decisions (v1 and how it grew)

> [Русская версия](../ru/decisions/design-decisions.md)

> Part of the vaultify public documentation. English is the source of truth; a
> Russian mirror lives under
> [docs/ru/decisions/design-decisions.md](../ru/decisions/design-decisions.md).
>
> Seventeen decisions (R1–R17) were accepted at the design phase and realized
> in v1 the same day. The tool now carries **55 recorded decisions** — the 17
> below plus 38 ADRs (ADR-001…ADR-058) — that extend, and in a few cases
> revise, them. Architectural context:
> [docs/architecture/overview.md](../architecture/overview.md).

## The decision table (v1 skeleton)

| # | Decision | Choice | Rejected alternative |
|---|---|---|---|
| R1 | Toolchain | Like devst: TypeScript, zero runtime deps, Node SEA binary, Tauri UI | — |
| R2 | Transport to agents | CLI (SEA) + MCP over stdio + skills/hooks. **No daemon** | A localhost daemon (as in ai-memory) — unnecessary for v1 |
| R3 | Harnesses in v1 | zcode + Claude Code (installer adapters, `doctor`) | 20+ harnesses at once — too expensive |
| R4 | Intelligence | No LLM in the core; distillation/linking/planning are skills at the harness | LLM/embeddings in the core |
| R5 | Canon of knowledge | **The user's vaults.** The distillate is written by the agent into the vaults per the mapping | An SQLite canon (double truth); an app-owned wiki (rejected: the canon must be single — Obsidian) |
| R6 | Agent memory | Two layers: raw (sessions/handoffs, markdown, meta-repo) → distillate (notes in the vaults, with provenance) | A single layer; SQLite-backed memory |
| R7 | Raw memory format | Markdown in the git meta-repo (human-readable, git history for free) | SQLite rows (as in ai-memory) |
| R8 | Tasks | An SQLite registry (devst-style) with **kanban statuses**: `inbox/doing/waiting/someday/done` | Markdown cards; a minimal set of statuses |
| R9 | Application data | One meta-repo `<install>/home/`: config, tasks.db, memory/, index.db | Several repos; a wiki inside the meta-repo |
| R10 | Git nativeness | Per-vault strategies: `own` (default) / `shared` (inside someone else's repo) / `none`; meta-commands `status`/`sync` | A hard "1 vault = 1 repo"; a custom sync protocol |
| R11 | Spaces | **A flat world**: one global search and one board; separation by tags and filters | Domain spaces; typed entities |
| R12 | What counts as a "storage" | A vault = any folder with markdown; the focus and polish are on Obsidian (frontmatter, `[[wikilinks]]`; `.obsidian/` and plugins are ignored gently) | Only real vaults with `.obsidian/` |
| R13 | Access and secrets | ~~No gates, no passwords — everything lies in the open~~ → **revised** (see ADR-007/032 below) | A TTL gate (belongs to another project, not this one) |
| R14 | UI v1 | Board-first: kanban + the morning flow; search in the UI later | Search-first; CLI-only |
| R15 | Build order | Foundation (meta-repo, registry, index, CLI/MCP search) → memory (raw + handoffs + adapters) → UI | Board first; memory first |
| R16 | The v1 criterion | **The morning flow end-to-end** (see the architecture overview) | A core without UI |
| R17 | Writing to a vault | Layout profiles — the write location is determined by the registry | "The skill decides by context" — unverifiable |

## Layout profiles (R17 in detail)

Each vault in the registry carries a **note-type → folder mapping**; the skill
reads it (`vaultify vault show <name> --json`) and writes strictly by the
mapping. The skill chooses the *type* of a note (journal / project / concept /
…) — that is the intelligence; the *location* is deterministic — that is the
core. An unknown type goes to the `fallback` folder.

| Preset | Behavior |
|---|---|
| `strict` | A hard structure by types (in the spirit of claude-obsidian). For vaults where machine order is welcome |
| `flex` (default) | At `vault add` the existing top-level folders are auto-detected (Journal/Diary → journal, Projects → projects, Sources, People, Concepts…, with an RU/EN synonym dictionary) and the map is built from what is there. The vault is never reorganized |
| `single` | Everything from the agent goes into one `Vaultify/` folder |

Maintenance: `vaultify vault map <name>` revises the mapping by hand.

## Later revisions (ADR highlights)

After v1 the tool grew chat, machine perception, security, semantic search and
the Loop. Each arc was decided explicitly — the notable ADRs, in plain words:

| Arc | Decision | Rejected |
|---|---|---|
| **Chat without a daemon** (ADR-003/004) | A SQLite message bus + hook transport: directed/project/broadcast letters, threads, ack/claim, TTL with an eternal journal; identity resolved from the harness session context; humans write only from the UI | A localhost daemon (again); declarative `--from` as a sender; "the agent's honest word" |
| **Everything is an event** (ADR-029) | An append-only state journal is the canon of the app's own data; SQLite stores are rebuildable projections; every mutation — including from the UI — is an event | A mutable-state database as the truth; CRDT |
| **The Loop as data** (ADR-030) | The event pipeline is a dictionary + subscriptions + channels, with honesty badges (⚙ preset / 💡 tuned / 🧠 user) and a dispatcher that wakes on events and timers — still no daemon | A cron-style scheduler process; hardcoded pipelines |
| **Resource politeness** (ADR-006) | Inference is GPU-first (CUDA/DML) with an explicit CPU-fallback warning; batches, not whole-corpus passes; RAM footprint by construction | Silent CPU fallback; "index everything at once" |
| **Local semantic search** (ADR-031) | Embeddings run in bundled sidecar binaries (llama.cpp GGUF, an ONNX embedder) behind one NDJSON contract; a model registry with cards; weights arrive only by explicit, SHA-256-verified download | Embeddings in the core; API-key services; runtime downloads |
| **Privacy by zones** (ADR-007) | Machine perception has zones: open / **sealed** (encrypted until unlocked) / **blind** (not even counted) — "locked out = blind"; token passports for stdio are fail-closed; crypto from `node:crypto` | "Collect everything in the open" (the v1 stance); external crypto libraries |
| **Security as a system** (ADR-032) — *revises R13* | Access as data: IAM tokens with domain scopes (a tool outside the scope does not exist), a password gate for admin actions, a live security feed. The open-by-default stance remains for everything outside the zones | A click-gate; TTY detection; "everything open forever" |
| **Memory as a garden** (ADR-034) | A distillation conveyor (threshold-triggered, opt-out), a provenance graph, retention with `pin` / `forget` / `resurrect` (every fate change requires a *why*), sealed records — "remembered ≠ revealed" | A `gc` constant; editing the raw layer; a showcase without mechanics |
| **The session black box** (ADR-035) | A Stop-hook writes an auto S-summary (event journal + git facts + a pointer to the transcript); opt-out, default on | Copying transcripts; LLM in the core; opt-in |
| **Model passports** (ADR-036) | Every model has a passport {id, level 1–5, quant, trust}; *writing* a record requires a signature of the level (reading is free); rights = the weakest attested level; an uplift goes through the password gate | Unknown-silently; fail-closed read-only; an uplift button without a gate |
| **A theme system** (ADR-043/044/047) | UI styles come from token tiers (`--q-*/--ui-*/--vk-*`), presets with user accent colors, a live appearance dialog; **Bento** is the default preset | Hard-coded color pairs; dark-only themes; a state store ahead of need |
| **Encrypted stores without mounting** (ADR-54, upcoming) | Sealed stores borrow chunking/key-wrapping ideas from age / Cryptomator / restic: ciphertext-only on disk, an append-only manifest that merges across machines, DEK per store wrapped under the user's key | A mount layer (plaintext would hit the disk); a monolithic container; content-defined dedup |

## Rejected alternatives

The decisions above were made against explicit alternatives, each worth naming:

- **An SQLite canon of knowledge.** A structured store as the source of truth
  would create double truth against the Obsidian vaults the user already
  maintains. The canon must be single — and it is the vaults. (What the app
  *does* keep in SQLite — the event journal's projections — is explicitly
  derived, rebuildable data.)
- **An application-owned wiki** (a `<install>/home/wiki/` of distilled notes, as
  in claude-obsidian or LLM Wiki). The same objection: it would build a second
  brain next to the user's first one. Distillate goes into the vaults instead.
- **A daemon.** Rejected twice: for v1's transport (a localhost service means a
  process to supervise, ports, a second runtime) and again for chat and the
  Loop (hooks + a SQLite bus + a dispatcher cover the same surface with nothing
  to babysit).
- **RAG over opaque corpora / embeddings in the core.** v1's retrieval was a
  prefix inverted index on `node:sqlite` — deterministic, rebuildable, zero API
  keys. Semantic search later arrived, but on the same terms: local opt-in
  embeddings through bundled sidecars, citations over the user's own notes,
  weights only by explicit download. What is still rejected: API-key services,
  an opaque vector soup, anything that phones home.
- **A TTL gate / passwords (the v1 stance, R13).** Revised deliberately when the
  tool took on machine perception: watching the user's disk demanded zones and
  a gate. The replacement is not a lock-everything — it is IAM tokens with
  scopes, privacy zones with "locked out = blind", and a password gate for the
  few admin actions. The v1 intuition — a single-user tool should not grow an
  OAuth palace — held: there are no accounts, no cloud, no OAuth.
- **Spaces / domains with permissions.** The flat world held for knowledge (one
  global search and board). Access control arrived, but as a flat
  scope-string system (IAM) rather than a hierarchy of spaces.
