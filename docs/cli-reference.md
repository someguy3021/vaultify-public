# CLI & MCP reference

> [Русская версия](ru/cli-reference.md)

> Part of the vaultify public documentation. English is the source of truth; a
> Russian mirror lives under [docs/ru/cli-reference.md](ru/cli-reference.md).
>
> This page mirrors the CLI's own `help` output and the MCP `tools/list` —
> nothing here is invented. Note that the CLI speaks **Russian**: its output and
> some value vocabularies (marked below) are Russian by design. Most commands
> support `--json`; passwords are passed via stdin only, never argv/env.

## Usage

```
vaultify init
vaultify where
vaultify remote [<url>]
vaultify deploy <dir> [--force]
vaultify status [--json]
vaultify sync [--dry]
vaultify vault add <path> [--name N] [--git own|shared|none] [--layout strict|flex|single]
vaultify vault list [--json] | show <name> [--json] | rm <name> --yes
vaultify vault set <name> [--path <new>] [--git M] [--name <new>]
vaultify vault map <name> [--preset P] [--set type=folder]...
vaultify vault target <name> --type journal|projects|concepts|people|sources [--json]
vaultify scan [--vault name] [--json]
vaultify search <query> [--vault name] [--limit N] [--json]
vaultify workspace add <name> --source <path> [--layer ours|external]  (repeatable)
vaultify workspace list [--json] | show <name> [--json] | rm <name>
vaultify workspace set <name> [--add-source P [--layer L]] [--rm-source P] [--scope +glob] [--scope -glob] [--name <new>]
vaultify index [--workspace W] [--source S] [--full] [--no-embed] [--json]
vaultify search <query> --knowledge --semantic [--workspace W] [--layer ours|external] [--since D] [--glob G] [--source S] [--limit N] [--expand N] [--no-delta] [--json]
vaultify index --media <dir> [--speech] [--force] [--batch N] [--card ID]
vaultify search --media "query" [--limit N] [--json]
vaultify preview --src <file> [--t sec] [--json]
vaultify model [--url URL] [--sha256 HEX] [--dir DIR] [--force]
vaultify model pull <card>
vaultify model add <file.gguf> --id <id> [--dims N] [--ctx N] [--title T] [--force]
vaultify model root [<path>|--reset]
vaultify models
vaultify model class set <pattern> <1-5> | list [--json]
vaultify model status [--json] [--session-id S]
vaultify model overview [--json]
vaultify merge <other-home> [--dry]
vaultify memory save "text" [--topic S] [--harness S]
vaultify memory handoff [--done S]... [--left S]... [--gotchas S]... [--next S] [--topic S] [--harness S]
vaultify memory resume [H-NNN] | close H-NNN | list | gc [--keep-days N] [--apply]
vaultify memory timeline [--json] | stale [--json] | archive H-NNN | show S-NNN
vaultify memory queue [--json] | graph S-NNN [--json]
vaultify memory settings [--mode off|confirm|auto] [--sessions N] [--bytes-kb N] [--age-days N] [--interval-hours N] [--json]
vaultify memory retention [--archive-days N] [--forget-days N|null] [--json]
vaultify memory pin|unpin <id> [--why S] | forget <id> --why S | resurrect <id>
vaultify memory seal|unseal <id> [--why S] · show <id> [--unlock]
vaultify memory grow [--yes] [--json]
vaultify memory search "query" [--no-semantic] [--json]
vaultify session autocapture --session-id ID --harness H --cwd PATH [--transcript P] [--json]
vaultify session settings [--enabled on|off] [--json]
vaultify setup record <what> [--path P] [--version V] [--why W] [--restore R] [--instruction I] [--check C] [--importance critical|normal|restorable]
vaultify setup list [--json] | forget <what>
vaultify setup scan [--json] | check [--json]
vaultify setup privacy show | privacy +field -field
vaultify task new "title" [--kind работа|вопрос] [--urgency N] [--link path] [--source S] [--body S]
vaultify task board [--json] | show VT-N | move VT-N <status> [--note S]
vaultify task set VT-N [--title S] [--body S] [--urgency N] [--source S] [--kind K]
vaultify task rm VT-N --yes
vaultify task link VT-N add|rm <type>:<object> [--role object|related|output] | list
vaultify task item VT-N add "text" | done <item> [--note proof] | human <item> --level L | list
vaultify task claim VT-N | release VT-N
vaultify task close VT-N [--verdict <type>:<object>=edit|skip|tail]...
vaultify task evidence sync VT-N | task evidence VT-N --kind manual|commit|note|message|hook_edit --ref R [--otype T --object O]
vaultify task verify-request VT-N [--note S]
vaultify task verify VT-N --level deep|smoke|manual|skim|delegated|blind   (human only)
vaultify task verify VT-N --reject --why S | task pending [--json]
vaultify bank add <name> <source> | rm <name> --yes | link <name> <target> | unlink <name> <target> | status [--json]
vaultify msg send <to> --kind question|answer|status|report|file [--subject S] [--body S] [--attach path]... [--reply-to M-N] [--task T-NN]
vaultify msg reply M-N <text>
vaultify msg answer M-N --ack|--claim|--done [--why W]
vaultify msg check --from agent_id [--peek] [--json]
vaultify msg wait --agent A [--timeout min] [--poll sec]
vaultify msg whoami [--from A] [--json]
vaultify msg hello [--session-id ID --harness H --cwd P]
vaultify msg bye [--session-id ID --cwd P --agent A]
vaultify msg hook-check [--session-id ID --cwd P] [--budget N]
vaultify msg purge [--apply]
vaultify msg link M-N T-NN
vaultify msg thread M-N | msg ack M-N --from A | msg claim M-N --from A
vaultify msg who [--online] [--all] [--json]
vaultify msg fsck [--fix] [--json]
vaultify msg list [--all] [--json]
vaultify coord feed [--limit N] [--json]
vaultify emit <ns.verb> [--text S] [--ref R]... [--json '{"k":"v"}'] [--depth 0-2]
vaultify journal status [--json] | query [--type prefix] [--ref R] [--after D] [--limit N] [--json]
vaultify journal fsck [--json] | rebuild [--yes] [--json] | checkpoint
vaultify workflow [show] [--json] | init | off <slug> --why S | on <slug> | detach | usr <slug> --ru S [--en S]
vaultify workflow text <slug> --ru S [--en S] [--zh-Hans S] [--es S]
vaultify machine [--json] [--refresh]
vaultify machine check <model> [--ram GB] [--vram GB] [--disk GB] [--json]
vaultify machine init | status [--json]
vaultify machine set --enabled on|off
vaultify machine tree add <path> [--live] [--content] [--workspace] [--no-catchup] | rm <path> | list
vaultify machine zone seal|unseal|blind|unblind <path> [--stdin] | list [--stdin]
vaultify machine password set [--stdin] | reset --yes
vaultify machine unlock --stdin
vaultify machine estimate <path> [--content] [--json]
vaultify machine scan <path>|--all [--deep] --stdin
vaultify machine compact [--dry]
vaultify machine diff <from> <to> [--limit N] [--json]
vaultify machine timeline [--day D] [--since D] [--limit N] [--json]
vaultify machine session start|stop --session-id ID [--agent A] [--task T]
vaultify machine brief [--since D] [--json]
vaultify machine watch [--stdin]
vaultify machine cards refresh [--days N] | list [--query Q] [--status S] [--json] | set <id> [--status S] [--title T] [--description D] [--tag T]...
vaultify machine cards sealed --path P --title T [--description D] [--list] [--stdin]
vaultify machine ask "<question>"
vaultify machine content index [--budget-ms N] | search "<query>" [--limit N] [--json]
vaultify machine hygiene [--json]
vaultify machine retention [--raw-days N] [--deep-years N] [--coalesce-ms N] [--deep-sweep-days N] [--json]
vaultify access create <name> [--role worker|guest] [--scope domain:mode]... [--tool +tool|-tool]... [--ttl-days N] [--min-level 1-5]
vaultify access request <domain:mode> --why <text>
vaultify access uplift --why <text> | list [--json] | revoke <name|id> | revoke-all --yes | audit [--limit N] [--json]
vaultify access outcome <id> | matrix [--json] | feed [--limit N] [--alerts] [--json]
vaultify access gate set | gate reset --yes | approve <id> <once|ttl|reissue> | reject <id> | requests
vaultify mcp
vaultify integrations install <zcode|dsh> [--model <name>]
vaultify ps [--json] [--kill PID]
vaultify doctor [--hooks]
vaultify help
```

## Commands

### Setup & deployment

- **`vaultify init`** — create the data home `<install>/home/` (the
  `VAULTIFY_HOME` environment variable overrides the location): settings, the
  vault registry, `memory/`, a git repository.
- **`vaultify where`** — print the deployment folder (artifacts) and the data home.
- **`vaultify deploy <dir>`** — deploy the artifacts into one folder; the data
  home then lives at `<dir>/home`. Moving the folder moves everything.
- **`vaultify remote <url>`** — bind (or show) the git remote of the data home,
  so `vaultify sync` backs up and transfers the board, memory and settings.
- **`vaultify doctor`** — environment diagnostics: node, git, the meta-repo,
  index freshness, the MCP wiring; `--hooks` runs the hook once with hang
  detection and the pulse of the channel.
- **`vaultify ps`** — live vaultify processes (mcp / ui / cli) with a targeted kill.

### Vaults

- **`vault add <path>`** — register a markdown folder as a vault. `--name` sets
  the registry name; `--git` picks the sync strategy `own | shared | none`
  (auto-detected); `--layout` picks the preset `strict | flex | single`
  (`flex` is the default and auto-detects the existing structure).
- **`vault list / show / rm / set / map`** — the registry, one vault's details
  (`--json` includes the layout mapping a distilling skill reads), removal,
  rename/move/re-strategize, and hand revision of the note-type → folder
  mapping. Paths under the user profile are stored in `~/…` form, so the
  config survives machine moves.
- **`vault target <name> --type T`** — print the resolved target folder for a
  note type (layout mapping, fallback included). Skills write where this
  command says — never inventing a path.

### Search

- **`vaultify scan`** — rebuild `index.db` (a derived, rebuildable index, kept
  out of git) over all registered vaults; `--vault` limits the scan.
- **`vaultify search <query>`** — prefix full-text-style search over title,
  tags and body across the vaults, plus tasks and memory (chat hits included).
- **`vaultify workspace ...`** — knowledge workspaces: named sets of sources
  with an `ours | external` layer and per-agent scope globs.
- **`vaultify index [--workspace W]`** — the knowledge index: delta per
  workspace; `--no-embed` skips the semantic channel (full-text only).
- **`vaultify search --knowledge --semantic`** — hybrid search: FTS5 + vector
  merge (RRF), `file:line` citations, `ours/external` layers, `--since`,
  `--glob`, `--expand` for neighbor chunks. Without `--semantic` — full-text
  only over the knowledge index.
- **`vaultify index --media <dir>`** — media index: images + video keyframes
  (ffmpeg scene detection) + speech (whisper transcripts); opt-in per folder.
- **`vaultify search --media "query"`** — RRF over the channels (vectors +
  names + speech); `preview` renders a thumbnail for the UI.

### Models

- **`vaultify model pull <card>`** — download a model's weights by its registry
  card (SHA-256 verified, resumable). This is the only way weights arrive —
  nothing downloads at runtime.
- **`vaultify model / model add / model root / models`** — fetch the legacy
  GGUF encoder; register a card on existing weight files; set/show/reset the
  custom models root (env → config → deploy folder); the media-model registry.
- **`vaultify model class set / status / overview`** — the model-passport
  machinery: a "model name → level" dictionary, the current session's passport,
  and the classification queue.
- **`vaultify merge <other-home>`** — merge the knowledge journal of another
  data home (Yjs concat + dedup, `--dry` to preview).

### Memory

The raw layer lives in the meta-repo as markdown:
`memory/sessions/S-NNNN.md` (immutable session summaries) and
`memory/handoffs/H-NNNN.md` (structured handoffs). On top of the raw layer the
**memory garden** adds a timeline, a distillation queue, and fate management:

- **`memory save "text"`** — save a raw session note. `--topic` names the
  theme, `--harness` records which harness wrote it.
- **`memory handoff`** — write a structured handoff for the next session or
  harness: `--done` / `--left` / `--gotchas` (repeatable), `--next`, plus
  `--topic` and `--harness`.
- **`memory resume [H-NNN]` / `close` / `list` / `gc`** — pick up, complete,
  list, and archive stale handoffs.
- **`memory timeline / stale / queue / graph`** — the garden: the raw-layer
  timeline, stale-record hygiene, the undistilled queue, and the provenance
  graph (session ↔ note edges).
- **`memory settings` / `grow`** — the distillation conveyor: mode
  (`off / confirm / auto`) and thresholds; `grow` harvests when the threshold
  is met (a daemonless automatic).
- **`memory retention / pin / unpin / forget / resurrect`** — the forgetting
  policy and fate changes; every fate change requires `--why`.
- **`memory seal / unseal / show --unlock`** — sealed records: remembered, but
  not revealed until unlocked.
- **`memory search "query"`** — semantic search over the raw layer.
- **`session autocapture`** — the black box: a Stop-hook writes an auto
  S-summary (journal + git facts + a pointer to the transcript; no copies, no
  LLM). Opt-out via `session settings` (default: on).
- **`setup record / list / scan / check / privacy`** — the skill bank's memory
  of installed tooling: what / where / **why** / how to restore; a scan for
  appeared/changed/gone tools, a plan-vs-fact check, and field-level privacy.

### Tasks (kanban v2)

Statuses: `inbox / doing / waiting / someday / done`. Task ids look like `VT-1`.

- **`task new / board / show / move / set / rm`** — the kanban basics; `--note`
  records the reason of a transition.
- **`task link VT-N add|rm <type>:<object>`** — links to anything:
  `note / file / url / message / task / project / machine` with a role
  (`object / related / output`).
- **`task item VT-N add / done / human / list`** — checklists: the agent marks
  an item done (with a proof note); a human verifies it (`task verify`).
- **`task claim / release`** — take a task with an 8-hour lease (an expired
  lease may be intercepted).
- **`task close VT-N --verdict ...`** — the close gate: verdicts
  (`edit / skip / tail`) per linked object, backed by evidence.
- **`task evidence ...`** — the evidence ledger (commits, notes, messages,
  hook edits).
- **`task verify-request / verify / pending`** — the agent asks for
  verification; only a human can verify (levels `deep / smoke / manual / skim /
  delegated / blind`) or reject with a reason.

### Agents (chat & coordination)

- **`msg send <to>`** — send a message: an agent id, `project:<name>` or
  `all`; kinds `question / answer / status / report / file`; attachments,
  reply-to, task links. The sender is resolved from the session environment —
  a declarative `--from` is not accepted for sending; humans write only from
  the desktop companion.
- **`msg reply M-N <text>` / `msg answer M-N --ack|--claim|--done`** — the
  protocol answers; the thread, recipient and subject are derived from the
  letter.
- **`msg check / wait / thread / who / whoami / hello / bye`** — the inbox,
  background waiting for new letters, threads, the roster (live agents first),
  identity resolution, session registration.
- **`msg hook-check / purge / fsck / link / list`** — the post-tool hook entry
  (self-heal + tray delta), TTL purge, projection consistency, task links, the
  full human-readable feed.
- **`coord feed`** — the coordination inbox (escalations, conflicts).
- **`emit <ns.verb>`** — put an event into the state journal (`usr.*` events
  are user-defined).
- **`journal status / query / fsck / rebuild / checkpoint`** — honesty checks
  and queries over the append-only journal; `rebuild` rewrites the task
  projection (requires `--yes` outside `--json`).
- **`workflow ...`** — the Loop: the event dictionary, subscriptions, the
  lint, the user overlay (`usr <slug> --ru S`), preset-text edits in four
  languages.
- **`bank add / link / status`** — the skill bank: canonical skill sources,
  junction subscriptions, drift status.

### Machine

- **`machine [--refresh]`** — the machine id + hardware profile (cached; a
  fresh collection with `--refresh`).
- **`machine check <model>`** — "will model X run here?" against RAM/VRAM/disk.
- **`machine init / set --enabled on|off`** — perception setup and the
  kill-switch.
- **`machine tree add / rm / list`** — watched trees (live watch, content,
  workspace scopes; catch-up walk on start).
- **`machine zone seal|blind <path>`** — privacy zones: **sealed** events are
  encrypted behind the password, **blind** paths are not even counted; only
  after unlock.
- **`machine password set / unlock`** — keys for sealed zones (scrypt +
  X25519); the password arrives via stdin (hidden input in a TTY).
- **`machine estimate <path>`** — the cost of watching *before* enabling.
- **`machine scan / timeline / diff / brief / session`** — the catch-up walk,
  the event timeline, the diff between two points in time, the "what changed
  since I was last here" delta (zones respected), and attribution windows.
- **`machine watch`** — the live watcher (debounced `fs.watch`).
- **`machine cards ...`** — group cards "what is this and why": statuses
  `draft → confirmed → deletable → archived`, auto-drafts, sealed cards.
- **`machine ask "<question>"`** — "what do I even have here?" — the machine
  answers itself, without an agent.
- **`machine content index / search`** — semantic search over the content of
  opted-in trees.
- **`machine hygiene / retention / compact`** — "how much can be freed",
  retention knobs (applied without a restart), manual compaction.

### Security

- **`access create <name>`** — an IAM token: role, domain scopes
  (`store:r`, `task:rw`, …), tool allow/block lists, TTL, a minimum model
  level. A tool outside the scope does not exist for that token.
- **`access request / uplift / approve / reject / requests`** — ask for access
  or a level uplift; the user ratifies with the password gate.
- **`access matrix`** — the token × tool matrix (the only surface that lists
  everything).
- **`access audit / feed / outcome`** — the audit trail (call metadata, never
  payload values) and the live security feed.
- **`access gate set / reset`** — the password gate for admin actions.

### Service

- **`vaultify mcp`** — start the MCP server (stdio JSON-RPC); the same binary
  in its MCP mode. See the tool list below.
- **`vaultify integrations install <zcode|dsh> [--model <name>]`** — install
  the integration into a harness (see below).
- **`vaultify help`** — the built-in help (in Russian).

## Harness integrations

`vaultify integrations install zcode` (or `dsh`) installs, from canonical
templates with machine tokens substituted:

- the **skills** — `vaultify` (the two-layer memory etiquette, distillation by
  layout mapping, search and board usage) and the companion skills the
  features ship with (chat etiquette, machine perception, the memory garden);
- the **slash-commands** — `/vt-today`, `/vt-remember`, `/vt-distill` and
  others;
- the **hooks** — SessionStart (board + fresh memory + dirty vaults + the chat
  inbox + the machine brief in context), SessionEnd, Stop (the session
  black-box auto-capture) and PostToolUse (self-heal + tray delta);
- the **config merge** — the hooks are added to their groups and the MCP
  server is registered; a backup of the harness config is written first,
  foreign entries are not touched;
- a **marker file** (`vaultify.json`) in the harness directory, so `doctor`
  and reinstall can find the wiring.

Paths can be redirected for testing or non-standard setups: `VAULTIFY_HOME`
(the meta-repo), and for the installer `VAULTIFY_USER_HOME` (the user home) and
`VAULTIFY_ZCODE` / `VAULTIFY_DSH` (the harness directories).

`vaultify doctor` verifies the result: node, git, the meta-repo, the marker,
the MCP registration; `--hooks` runs a hook end-to-end.

## MCP tools (39)

The MCP server (`vaultify mcp`) exposes 39 read/write tools over stdio
JSON-RPC. The identity of the caller is resolved from the harness's session
context (`_meta`) on every call — the server is fail-closed without a token.

| Tool | What it does |
|---|---|
| `vault_search` | Full-text-style search across all connected Obsidian vaults (notes only); returns path, title, snippet |
| `knowledge_search` | Hybrid semantic search over the knowledge workspaces (FTS5 + vectors): file:line citations, ours/external layers, since/glob/source filters |
| `workspace_list` | The knowledge workspaces: names, sources, layers, agent scopes |
| `vault_status` | The summary: git state of the vaults and the meta-repo, board and memory counters |
| `memory_save` | Save a valuable conclusion/decision into the raw memory layer; compressed conclusions, not a log |
| `memory_read` | Read the raw layer: the list of recent records, or one full S/H-record by id |
| `handoff` | Write a handoff: done / left / gotchas / next; another harness picks it up via `resume` |
| `resume` | Pick up the latest open handoff (or a specific `H-NNN`) and return its text |
| `machine_profile` | The machine id + hardware profile (CPU / RAM sticks / disks / GPU / OS); `refresh` for a fresh collection |
| `machine_check` | "Will model X run here?" against RAM / VRAM / disk |
| `machine_timeline` | The file-event timeline: what changed and when |
| `machine_search` | Search the perception journal by a path substring |
| `machine_diff` | The diff between two points in time: created / changed / deleted |
| `machine_brief` | "What happened while you were away": the delta of open zones since the last session |
| `machine_cards` | Group cards "what is this and why": auto-clusters + manual groups with statuses |
| `machine_search_content` | Semantic search over the content of opted-in trees |
| `task_list` | The kanban board: all open tasks plus the recently closed ones |
| `task_add` | Create a task (inbox) |
| `task_move` | Move a task across the kanban, with a reason |
| `task_claim` | Take a task with an 8-hour lease |
| `task_link_add` / `task_link_list` | Links of a task to anything (note / file / message / task / project / machine) |
| `task_item_add` / `task_item_done` | Checklist items; the agent marks *done* with a proof note |
| `task_evidence_add` | Attach evidence (commit / note / message / hook edit) |
| `task_close` | The close gate: verdicts per linked object |
| `task_verify_request` | Ask a human for verification (pending inbox) |
| `message_send` | Chat: directed / project / broadcast messages with kinds, subjects, bodies, attachments, threads |
| `message_check` | The inbox: unread messages addressed to the caller |
| `message_reply` / `message_ack` / `message_claim` / `message_thread` | Reply, protocol answers, taking a letter to work, the whole thread |
| `message_who` | The roster: live agents first |
| `message_link` | Link a letter to a task |
| `whoami` | The caller's identity (from the harness session context) |
| `setup_record` | Record an installed tool: what / where / why / how to restore |
| `setup_list` | The active setup records |
| `workflow_emit` | Emit an event into the state journal (user `usr.*` events included) |
