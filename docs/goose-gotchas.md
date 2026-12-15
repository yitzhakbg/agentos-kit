# goose gotchas (learned in production)

Everything in this doc cost real time to discover. If you deploy agentos-kit
on goose, read it once before wiring recipes or the scheduler — each item
below has bitten a production deployment.

## Recipe file schema

A recipe file that `goose recipe list` silently skips looks perfectly fine in
a text editor. The rules:

- Use `title:` — not `name:` — for the display name.
- The recipe needs at least one of `instructions:` or `prompt:`.
- Provider and model go under `settings.goose_provider` / `settings.goose_model`
  — **not** at the top level.
- Extension entries must be **typed objects**:

  ```yaml
  extensions:
    - type: builtin
      name: developer
    - type: platform
      name: todo
  ```

  A plain-string entry (`- developer`) does not error — the file is just
  silently dropped from `goose recipe list`. If a recipe "doesn't exist",
  check the schema before checking anything else.

## Recipe discovery skips symlinks

Keeping one canonical recipe and symlinking it into the discovery directory
(`~/.config/goose/recipes/`) does not work — discovery ignores symlinks. Put
a **real copy** there and treat the canonical file as the source you edit
first, then re-copy. (A symlink in a non-discovery directory is harmless but
also useless.)

## The scheduler sends only `prompt`

When the goose scheduler fires a recipe, it sends the recipe's `prompt` —
**not** `instructions`. Put the full procedure, including any date gates and
abort conditions, in `prompt`. `instructions` is for interactive use only.

Two more scheduler rules:

- **Since goose v1.58.0 (2026-11-09), scheduled runs honor the recipe's
  `settings`** (provider, model, etc.) — previously they used the CLI default.
  Pin `settings.goose_provider` / `settings.goose_model` deliberately in any
  recipe you register with the scheduler, or a scheduled run may land on a
  different model than your interactive sessions.
- `goose schedule remove --schedule-id <ID>` leaves
  `~/.local/share/goose/scheduled_recipes/<ID>.yaml` behind. Delete that file
  too, or the schedule resurrects on the next scheduler pass.
- `run-now` and `remove` require `--schedule-id` as a flag — the positional
  form is rejected.
- A recipe that pins provider X with a model that belongs to provider Y dies
  **instantly and silently**: sessions are created with 0 tokens / 0 messages,
  nothing is written, and one-shot schedules never self-remove. Diagnose via
  read-only `sessions.db` (`schedule_id` / id prefix), then fix the
  `settings.goose_provider` / `settings.goose_model` pairing in the canonical
  recipe.

## The Desktop Recipe Library does not scan the filesystem

The library only shows recipes explicitly saved or imported in the GUI. To
adopt a recipe file:

1. `goose recipe deeplink <file>` generates a `goose://recipe?config=<base64>`
   link. Opening it shows a "New Recipe Warning" execute gate — **Trust and
   Execute** starts a session but does **not** save the recipe to the library.
2. To actually persist it: use the save affordance in a running recipe
   session, or Recipes → Import Recipe (paste the deeplink or pick the file).

A seen-tracker under `~/Library/Application Support/Goose/recipe_hashes/`
suppresses the warning after the first execute.

## Work recipes need the memory extension

A goose recipe's extension list is the whole world for that session. Omit the
memory extension and the session silently loses **all** global memories —
standing rules, project gotchas, everything. Any recipe doing real work
should include it (plus `developer` and `todo`); only deliberately slim chat
recipes should leave it out, and then only knowingly.

## Provider secrets: the keyring beats secrets.yaml

Since goose ~1.57, provider secrets resolve from the **OS keyring first**;
`~/.config/goose/secrets.yaml` is only a fallback used when the keyring is
unavailable. Symptom on a multi-machine setup with a synced `secrets.yaml`:
the Mac works (no accessible keyring → file fallback) while a Linux box with
GNOME Secret Service fails with `missing required key <KEY>: Configuration
value not found` even though the file is byte-identical. Fix: set
`GOOSE_DISABLE_KEYRING: true` in the shared config (env var overrides too),
then **restart Desktop / `goose serve`** — config is read at startup. Do not
hand-store entries via `secret-tool` to appease the keyring; goose's keyring
schema differs and the lookup still fails.

## Big files get read tail-first

Tool output is capped (~50KB). `cat` a file that has accreted past the cap
and you get the **tail** — for an append-at-top or append-at-bottom log that
means the *oldest* content, which is exactly the stale state you don't want
to orient from. Rules:

- Never answer or act from a truncated preview; read the saved head
  explicitly (`sed -n '1,150p' file`).
- Prune brief/ledger files on a cadence; archive the overflow instead of
  letting one file grow forever.

## Misc

- Non-interactive session removal (scripts, cron):
  `printf 'y\n' | script -q /dev/null goose session remove --session-id <ID>`
- Per-model `context_limit` lives in `~/.config/goose/custom_providers/*.json`
  and governs compaction — but a GUI provider re-save or `goose configure`
  can reset it to 32768. Re-check the file after any provider edit.
- Compression proxies can replace large shell outputs with markers like
  `<<ccr:hash,string,N.NKB>>`; the proxy's retrieve call may fail to unwrap
  them. Workaround: re-read in smaller chunks (`sed -n 'a,bp' file |
  cut -c1-160`) — small outputs pass through raw.
- Copying a live goose `sessions.db` with `wal_checkpoint(-readonly)` can
  fail silently and ship a stale database. Use the sqlite3 `.backup`
  command (and flatten journal_mode) for session snapshots instead.
- The `sqlite3` CLI may refuse to open a live WAL database outright
  ("unable to open database file"). Read-only forensics on a running
  board/sessions DB: `python3` + `sqlite3` with a `file:...?mode=ro` URI.
- Provider UI: one card per `custom_providers/*.json`. A repeated "Add
  Provider" auto-numbers duplicates (`custom_deepseek_1..5` style), each
  with its own key env var — after any file move, verify the original is
  really gone, then **restart Desktop**; running sessions cache the old
  model list until restart.
- Mid-session model switches (Desktop UI) do not update `sessions.db`
  `provider_name`/`model_config_json` — forensics must use the model
  server's logs, not the DB.

## Upstream notes (checked 2026-11-15)

Releases v1.58.0 → v1.59.1 (2026-11-09 → 2026-11-14) added features kit
operators should know about; none change the recipe schema above:

- **Deferred MCP tools** in ToolExecutionOperation and **stop/approval/tool
  hooks** for goose-agent (GDK) — extension authors get new control points.
- **Resume completed delegates with a follow-up** (subagent) — long-running
  delegate patterns no longer end at the first completion.
- **Opt-in context relevance operation** and a **context window report /
  viewer** — useful for tuning the compaction thresholds set via
  `custom_providers/*.json`.
- **Session list filtering by client tags** (ACP) — relevant to multi-agent
  fleet setups like the buzz adapter.
- Compaction prompt rewording (some models refused the old phrasing) and
  `goose-doc-guide` now honors HTTP(S) docs roots.

## Upstream notes (checked 2026-12-01)

Releases v1.59.2 → v1.61.1 (2026-11-16 → 2026-11-26); recipe schema above is
unchanged. What kit operators should know:

- **v1.60.0 — cron validation**: the scheduler now validates the cron
  expression *before* modifying an existing schedule, so a typo'd
  `goose schedule add` against a live schedule-id fails loudly instead of
  silently rescheduling.
- **v1.60.0 — Skills are first-class**: `SkillOperation` replaces the old
  Skills extension (dropped). Recipes that pinned the Skills extension stop
  relying on it; skills are invoked as operations.
- **v1.61.0 — MCP config import**: goose can import MCP `server.json`
  format directly into goose config. Over ACP, **all `mcpServers` header
  values are treated as secrets** — keep non-secret values out of headers.
- **v1.61.1 — Desktop dotenv removed**: the Desktop app no longer loads
  `.env` files (unintended env loading). Scheduler/LaunchAgent-driven env
  (GOOSE_AUTO_COMPACT_*, provider overrides) must live in shell config or
  the plist, which was already our practice.
- **v1.61.1 — recipe state on load/fork**: recipe templates are no longer
  re-rendered on session load or fork, and *imported* sessions drop recipe
  retry/values/container/provider session IDs (imported tool-approval state
  can also block automatic tool execution on load). Copy the recipe file and
  start fresh rather than migrating sessions between machines.
- Compaction: the `<analysis>` scratchpad some Claude models refused is gone
  (v1.60.1), and `CompactionOperation` landed in GDK (v1.61.0) — the
  `custom_providers/*.json` `context_limit` tunable still governs the
  trigger; re-check it after any provider edit (see Misc).

## Upstream notes (checked 2026-12-15)

Releases v1.61.1 → v1.63.0 (2026-11-26 → 2026-12-10); the recipe schema above
is unchanged. What kit operators should know:

- **v1.62.0 — reasoning-budget warning**: goose now warns when reasoning
  consumes the output-token budget (#11551). This is upstream's answer to a
  real production failure we hit (see "Reasoning effort on custom providers"
  below): raising effort without raising `max_tokens` returns empty answers.
  Treat the warning as the same bug caught earlier.
- **v1.62.0 — disabled extensions honored on resume** (#13958): a session
  resumed with an extension disabled stays disabled. Extension-list
  discipline (see "Work recipes need the memory extension") now holds across
  resume, not just at session start.
- **v1.62.0 — recipe deep links reuse the existing window** (#12919): minor
  Desktop ergonomics change to the deeplink adoption flow above.
- **v1.62.0 — ACP session info reports the active run** (#12095): lane
  liveness probes can key off session info instead of only child-process
  CPU sampling (see docs/buzz-adapter.md).
- **v1.63.0 — subdirectory hints delivered in tool results** (#14144,
  #13223): goose now re-injects subdirectory hints inside tool results and
  skips reloading ancestor hints, to preserve the prompt cache. Behavior is
  automatic; do not add your own competing per-directory hint blocks.
- **v1.63.0 — Anthropic default model → Claude Sonnet 5.5** (#14126):
  recipes that pin a provider but not a model silently change model on
  upgrade — another reason to pin `settings.goose_model` deliberately.
- **v1.63.0 — MCP tools without a description omit the field** (#14079) and
  the goose **allowlist is Desktop-only** (#13576, docs clarification): do
  not build CLI-side approval assumptions on the allowlist.

## Upstream notes (checked 2026-12-15)

Releases v1.62.0 → v1.63.0 (2026-12-04 → 2026-12-10); recipe schema above is
unchanged. What kit operators should know:

- **v1.62.0 — session resume honors disabled extensions**: a resumed session
  no longer resurrects extensions disabled in config mid-life. Treat config,
  not resume state, as the source of truth for what an extension may do.
- **v1.62.0 — recipe deep links reuse an existing Desktop window** instead of
  spawning a new one; deeplink-driven flows can now target the running app.
- **v1.62.0 — reasoning-vs-output budget warning**: goose warns when thinking
  consumes the completion budget. Pairs with the empty-answer failure mode on
  thinking models: if you raise reasoning effort, raise `max_tokens` too.
- **v1.62.0 — elicitation requesters are verified** (CLI + desktop): prompts
  claiming an extension origin are checked. Relevant to multi-agent setups
  where one lane can elicit another.
- **v1.63.0 — the tool allowlist is Desktop-only** (docs clarification): ACP /
  headless deployments need their own approval policy; do not assume the
  Desktop allowlist covers them.
- **v1.63.0 — Anthropic provider default is now Claude Sonnet 5.5**: recipes
  that omit `settings.goose_model` may silently change models on upgrade.

## Scheduler + Desktop production gotchas (2026-12-13 → 12-15)

- In `goose schedule add` YAML descriptions, **quote any `owner: ` string** —
  unquoted, the YAML parser reads it as a mapping and the schedule dies.
- Desktop bundles its own `goose-serve`: **CLI and Desktop versions skew
  legitimately** (CLI 1.62 while Desktop shows 1.63 is not a bug). A GitHub
  release missing the `latest-mac.yml` asset makes Desktop auto-update log a
  ~1 s benign 404 — noise, not a fault.
- Desktop paste stalls track **clipboard payload size**: macOS capture puts a
  ~9-flavor image stack on the clipboard (TIFF, BMP, PSD, JP2, …), so a
  full-screen Retina grab is ~45 MB while a small-region ⌃⇧⌘4 capture is
  ~2 MB and pastes fine. Treat giant-paste freezes as input-size, not app,
  failures.

## Long-lived Desktop sessions wedge their MCP clients

After ~12h a Desktop ACP session can wedge its MCP client permanently: every
`tools/call` fails instantly client-side (`-32603: Unexpected response type`)
while the server container is healthy — requests never reach it. Nothing was
wrong with the token, server image, or wire protocol; a fresh ACP process
works immediately. Fix: **restart the chat/Desktop session** (fresh ACP →
fresh extension connect), not the server. Diagnosed and filed upstream as
aaif-goose/goose#13789 (2026-11-24).

## Escalation & environment gotchas

- **`GOOSE_LEAD_*` env vars do not exist** (checked goose 1.60.2).
  Lead/strategist model escalation is done by *pinning* the model in the
  recipe's `settings.goose_provider` / `settings.goose_model` — not env vars.
- Recipe files take **no positional arguments** — the scheduler runs them
  bare or with values embedded in the prompt. Parameterize via the prompt or
  separate recipe files.
- **Reasoning effort on custom providers** (learned 2026-12-14): a custom
  provider's `models[0].request_params` is merged **verbatim** into the chat
  body — the only working way to pin reasoning effort for a custom model.
  `GOOSE_THINKING_EFFORT` and a `-high` name suffix produce a top-level field
  goose never sends for custom models. And raising effort without raising
  `max_tokens` returns **empty answers** (`finish=length` — the whole budget
  went to hidden thinking); goose v1.62.0 now warns on this.
- **macOS login shell is bash** (dscl-verified): login shells source
  `~/.bashrc` + `~/.profile`; `.zshrc` is **not** sourced. PATH additions for
  CLI tools used by scheduled jobs (scheduler, dispatch watchdog, cleanup
  LaunchAgents) must go in `.bashrc`/`.profile` or the job fails with
  "command not found" while an interactive shell works fine.
