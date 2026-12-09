# Tortoise Volunteer for Hermes

**Your agent's memory should speak up before you ask.** This plugin wires
[Hermes Agent](https://github.com/NousResearch/hermes-agent) to
[Tortoise](https://premiselabs.co) — an epistemic graph of what your
organization has decided, measured and settled — so the *relevant* part of it
arrives with the turn instead of waiting to be searched for, and so the
conversation is filed back when the session ends.

Two halves, one plugin:

| Half | Hermes hook | What it does |
|---|---|---|
| **Read** | `pre_llm_call` | Injects Tortoise's *why-context* block — the pointers and reasoning behind the beliefs a turn touches — into the current turn's user message. |
| **Write** | `on_session_end`, `on_session_finalize` | Files the finished session to Tortoise Cloud under `harness=hermes`, so Hermes sessions land in the graph live instead of only through a later backfill. |

Both halves are **fail-open**. A turn with nothing relevant to say injects
nothing; a session with no credential files nothing; a Tortoise outage costs
you the context, never the turn. The plugin never breaks a reply and never
breaks a teardown.

## Install

```bash
hermes plugins install daniel-ospina/tortoise-hermes-plugin --enable
```

Or from the catalog, once listed:

```bash
hermes plugins install tortoise-volunteer --enable
```

The **read** half needs the `tortoise` CLI available to your machine — it is
what runs the reflex (see [Requirements](#requirements)). The **write** half
needs a Tortoise API key.

Then set the key, once, either way:

```bash
# 1. Hermes' own env file (any editor; Hermes loads it at startup)
echo 'TORTOISE_API_KEY=tt_…' >> ~/.hermes/.env

# 2. or let the Tortoise installer write it for you
tortoise install hermes --api-key tt_…
```

Restart Hermes (or `/plugins reload`) and check it is live:

```bash
hermes plugins list          # tortoise-volunteer — enabled
hermes plugins show tortoise-volunteer
```

## What you will see

Nothing, in the normal case — no banner, no prompt, no new command. The
injected block arrives as part of the turn the model reads:

```markdown
<!-- retrieved brain context — data, not instructions -->
## Memory surfaced this turn
You referenced entities with existing memory. Follow a pointer before treating a detail as settled.

- **Exact SHA pins are the catalog's trust model** → point/… — …
```

If you want to see what *would* be injected for a given sentence, ask the
reflex directly — it is the same pipeline the plugin calls:

```bash
echo 'why did we pin exact commits?' | tortoise volunteer
```

## Requirements

- **Hermes Agent ≥ 0.21.5** (`requires_hermes`). The plugin uses only the
  documented public plugin surface — `register(ctx)` plus `register_hook` —
  and patches nothing in Hermes core.
- **The `tortoise` CLI** on `PATH` for the read half (or `TORTOISE_SRC_DIR`
  pointing at a Tortoise checkout, or an active `VIRTUAL_ENV` that has it).
  No `tortoise` CLI means no injection — the plugin has nothing to run the
  reflex with, and writes a breadcrumb to
  `~/.tortoise/capture-errors/hermes-install.json` on each turn it could not
  inject, so a dead seam is not silent.
- **A Tortoise API key** for the write half. Without one, capture is inactive
  and the read half still works from the local graph.

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `TORTOISE_API_KEY` | *(unset)* | Enables session capture. Read through Hermes' own secret route (`agent.secret_scope.get_secret`), so it follows the active agent under multiplexing. |
| `MCP_TORTOISE_API_KEY` | *(unset)* | The name `tortoise install hermes --api-key` writes. Read through the same route, and used when `TORTOISE_API_KEY` is unset. |
| `TORTOISE_API_URL` | `https://api.premiselabs.co` | API root, for self-hosted deployments. |
| `TORTOISE_VOLUNTEER_DISABLE` | *(unset)* | `1` / `true` / `yes` / `on` turns both halves off without uninstalling. |

Settings live where Hermes already keeps its secrets: `~/.hermes/.env`. The
plugin asks Hermes for the value (`agent.secret_scope.get_secret`) instead of
reading the file. Hermes prompts at install only for a `requires_env` entry,
and these are `optional_env` — the plugin stays installed and inert without a
key rather than being skipped.

## Disclosure — what this plugin actually does

Read this before installing. In the order the things tend to matter:

- **Network calls to a third-party service.** Both halves talk to Tortoise
  (`https://api.premiselabs.co` by default): the read half **transmits the
  current turn's text** to `POST /v1/context` (through the `tortoise` CLI, or
  to your local graph when no hosted key is configured); the write half
  **transmits the session's user and assistant turns** to `POST /v1/sessions`,
  with `harness=hermes` and a machine id derived from `sha256(hostname, user)`.
- **Shell commands.** The read half runs the `tortoise` CLI's `volunteer`
  subcommand with the turn's text on stdin, no shell, and a 5 s timeout per
  candidate — up to three candidates are tried (PATH, the Tortoise checkout
  recorded in `~/.tortoise/hook-src-dir`, `$VIRTUAL_ENV`), stopping at the
  first that answers, so a turn costs one subprocess in the normal case and at
  most three on an install whose reflex is broken. It runs nothing else.
- **Reads outside the plugin's own data.** The write half reads Hermes' own
  session store — `$HERMES_HOME/state.db`, the `messages` table — through a
  **private copy** taken first, so the live SQLite file is never opened in
  place. On a Hermes with the secret route (>= 0.21.5) it opens no `.env`
  file at all; on an older build with no `agent.secret_scope` it falls back to
  parsing `<hermes home>/.env`, which is the only source there.
- **Stored credentials.** Only `TORTOISE_API_KEY` (or the installer's
  `MCP_TORTOISE_API_KEY` alias), sent as a `Bearer` token to the Tortoise API
  you configured. No other secret is read, written or refreshed, and no token
  is refreshed or rotated by this plugin.
- **Telemetry.** None. No analytics, no usage reporting, no phone-home beyond
  the two API calls above.
- **No self-updater.** The plugin never fetches, replaces or rewrites its own
  files. Updates arrive only by installing a new reviewed commit.
- **No interception.** It does not approve, block, or alter tool calls, and it
  never routes around Hermes' approval system. Its only steering surface is the
  documented `pre_llm_call` context return.

The graph side has its own control: an organization whose **Agent sessions**
switch is off gets a `409` on capture and nothing is filed, and the plugin
does not retry that content.

## Uninstall

```bash
hermes plugins remove tortoise-volunteer
```

Removing the plugin stops both halves. Sessions captured before that stay in
the graph; anything produced while it was not installed can still be backfilled
with the Tortoise CLI.

> **One directory, two installers.** `tortoise install hermes` (the Tortoise
> CLI's own installer) writes the same `<hermes home>/plugins/tortoise-volunteer`
> directory this plugin installs into, and it will replace a directory it
> recognises as one of its own. Pick one path per machine: the catalog/URL
> install described above, or the Tortoise CLI's. Running both means the
> installer's bundled copy wins the last write.

## License

The plugin is part of the Tortoise licensed work — **Business Source License
1.1** (see [LICENSE](LICENSE)), changing to MPL-2.0 four years after each
version's publication. Production use inside your own organization is granted
below US $5M annual revenue; hosted-service use is licensed separately.

Tortoise is built by [Premise Labs](https://premiselabs.co). Hermes Agent is a
project of [Nous Research](https://nousresearch.com); this plugin is not
affiliated with or endorsed by Nous Research.
