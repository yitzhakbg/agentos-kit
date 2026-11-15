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
