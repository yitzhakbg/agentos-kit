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
