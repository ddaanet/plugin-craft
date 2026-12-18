# Codex CLI: what it offers a plugin and how to use it

This file covers how a plugin integrates with OpenAI's Codex CLI: manifests,
catalogs, skills, hooks and their trust gate, driving a session, context files,
memory and the sandbox.

Pins. A paragraph holds for `codex-cli 0.163.0` unless it says otherwise.
**Source** means read in `openai/codex` at tag `rust-v0.163.0` (commit
`83086188ae06`, 2026-10-15), paths under `codex-rs/`. **Live** means probed on
2026-12-01, 2026-12-05 or 2026-12-14 with an isolated home. **Inferred** means
concluded from source without a probe. Catalog facts were read on the
`openai/codex` default branch on 2026-12-08 (commit `0471024`); its list
matched 0.163.0.

## Manifest detection

Codex loads a plugin from the first manifest it finds, so write the one it
should read. Order, source (`utils/plugins/src/plugin_namespace.rs`):

1. A root `plugin.json`, a regular file and not a symlink, whose `$schema` is
   under `https://agent-plugins.org/schemas/`. The exact URI
   `.../1.0.0/plugin.schema.json` is supported; any other schema under the
   prefix still takes the root file, flagged unsupported.
2. `.codex-plugin/plugin.json`.
3. `.claude-plugin/plugin.json`.
4. `.cursor-plugin/plugin.json`.

A root `plugin.json` with no `$schema`, a schema outside the prefix, or
invalid JSON falls through to steps 2 to 4. `.codex-plugin` is never checked
before the root file.

**An Agent Plugins plugin loads no hooks.** Source: the loader returns empty
hook lists for that format (`core-plugins/src/loader.rs`, lines 966 to 976).
Live, 2026-12-01: a plugin with a root Agent Plugins manifest and a
`hooks/hooks.json` listed zero hooks, with no warning and no error. Nothing
inside such a plugin restores them: not `extensions."com.openai".hooks` in
the root manifest (the parser accepts it and the loader discards it), and not
a sibling `.codex-plugin/plugin.json`, which is read as an overlay for
`apps`, `hooks` and the onboarding skill with its hooks still dropped.

To ship hooks to Codex, load the plugin in the legacy format: a root
`plugin.json` without the Agent Plugins `$schema`, or a `.codex-plugin` or
`.claude-plugin` manifest. `one-tree.md` covers the choice when one tree also
serves other hosts; hooks outside any plugin are under "Where hooks can
live".

### Legacy manifest fields and defaults

Source. A `.codex-plugin` or `.claude-plugin` manifest reads `name`,
`version`, `description`, `keywords`, `skills` (a path or a list),
`mcpServers`, `apps`, `hooks` (a path, a list of paths or inline objects),
`interface` (marketplace display) and `extensions`. Unknown keys such as
`author` and `license` are ignored. When the manifest names nothing the
defaults are `skills/`, `hooks/hooks.json`, `.mcp.json` and `.app.json`.

An Agent Plugins root manifest keeps only `$schema`, `name`, `version`,
`description`, `author`, `homepage`, `repository`, `license`, `keywords` and
`extensions`, and warns on anything else. `name` takes lowercase letters,
digits, `.` and `-`. Skills come from `./skills` (direct children only), MCP
from `./mcp.json`. A manifest with no `version` installs under `1.0.0` when it
is Agent Plugins (live, 2026-12-01) and `local` when legacy (source).

### Commands become skills

Source. A plugin cannot add a slash command: the TUI's list is a built-in set
plus service tiers. At install the loader converts each file in `commands/`
into a skill (`core-plugins/src/command_migration`), each capped at 4000
bytes, so write a command as a skill when it must reach Codex. The migration
is skipped for an Agent Plugins plugin (`core-plugins/src/store.rs`, lines 639
to 644); live, 2026-12-01: such a plugin surfaced its skills and none of its
three `commands/` files.

## Catalogs and install

Read on the default branch, 2026-12-08 (source, `core-plugins/src/marketplace.rs`
unless noted).

- **Paths and order.** The first existing file of
  `.agents/plugins/marketplace.json`, `.agents/plugins/api_marketplace.json`,
  `.claude-plugin/marketplace.json`, `.cursor-plugin/marketplace.json`. The
  search stops at the first, so when the `.agents/` file exists the
  `.claude-plugin/` file beside it is never read. The catalog sits at the root
  of the added path or clone; `--sparse` narrows the checkout, not the root.
- **Entry sources.** `"./path"` or `{source: "local"}` (starts with `./`,
  stays inside the root, resolves from the root and not from
  `.agents/plugins/`), `url` (`url`, `path?`, `ref`, `sha`), `git-subdir`
  (`url`, `path`, `ref`, `sha`) and `npm`. An entry with a source Codex cannot
  parse, such as a Claude-only `github`, `archive` or `command`, is skipped
  with a warning; the catalog still loads.
- **Name charset.** The marketplace id is the catalog `name`: ASCII letters,
  digits, `_` and `-`, **no dots**. OpenAI's curated names are reserved.
- **Install.** `codex plugin marketplace add <local path | owner/repo[@ref] |
  git URL> [--ref] [--sparse PATH]`, then `codex plugin add PLUGIN@MARKETPLACE`;
  `list` and `remove` exist. The install copies the tree to
  `$CODEX_HOME/plugins/cache/<marketplace>/<plugin>/<version>/` and writes
  `[marketplaces.X]` and `[plugins."P@X"] enabled = true` into `config.toml`
  (help, source, live 2026-12-01). The active directory is `local` if present,
  else the highest version, so a new manifest `version` makes a new directory
  and older ones can linger (source, 2026-12-01).
- **A Claude-format tree installs unchanged**, skills included (live,
  2026-12-01). Its hooks may not (below).

A scratch home under `/tmp` prints a "could not create PATH aliases" warning
on install (live, 2026-12-05); the plugin installs anyway.

## Skills

Skills reach Codex without work. 0.163.0, source plus live on 2026-12-01.

- **Roots.** `$CODEX_HOME/skills` (deprecated), `~/.agents/skills`, the system
  cache `$CODEX_HOME/skills/.system`, `/etc/codex/skills`, each enabled
  plugin's skill paths, the project `.codex/skills`, and `.agents/skills` in
  the cwd's ancestors.
- **Frontmatter.** `name` (at most 64 characters, defaults to the directory
  name), `description` (required, folded to one line) and
  `metadata.short-description`. Other keys, `allowed-tools` among them, are
  ignored. An optional `agents/openai.yaml` holds UI metadata.
- **Namespace.** `<manifest name>:<skill name>`, hyphens kept: skill `commit`
  of plugin `my-plugin` is `my-plugin:commit`. Vibe turns the hyphen into `_`.
- **Invocation.** No slash spelling. The user types `$my-plugin:commit`, names
  the skill in plain text, or the model matches the description. An explicit
  mention injects the body wrapped in `<skill>` with its `<path>`.
- **Budget.** The catalog is bounded; over budget, descriptions are truncated
  or dropped. Keep them short.
- **Reaching a script.** The model gets the absolute skill root and a path per
  skill, and the catalog says to resolve `scripts/foo.py` against the expanded
  `SKILL.md`'s directory. Live: the model read the absolute `SKILL.md` path,
  then ran `sh scripts/dump.sh`. Write script calls relative to the skill
  directory. The model's shell has no `PLUGIN_ROOT` or `CLAUDE_PLUGIN_ROOT`
  and the plugin's `bin/` is not on PATH, so a bare helper name fails. The
  fallback `<skill dir>/../../bin/<helper>` resolves to an existing file from
  the catalog path; live on 2026-12-05 the model ran a helper by absolute
  installed path. Codex prints no "base directory" line, so a fallback worded
  around one does not map by itself.

## Hooks

Hooks are Codex's richest plugin surface, and gated. 0.163.0, source plus live
unless stated.

**Events.** `PreToolUse`, `PermissionRequest`, `PostToolUse`, `PreCompact`,
`PostCompact`, `SessionStart`, `SessionEnd`, `UserPromptSubmit`,
`SubagentStart`, `SubagentStop`, `Stop`, `Interrupt`. Handlers are `command`,
`mcp_tool`, `prompt` and `agent`, each with optional `async` and `timeout`.
SessionEnd is clamped to 3 seconds with a warning (live).

**SessionStart.** `source` is `startup`, `resume`, `clear`, `compact` or
`fork`, and the matcher applies to it. A start or a clear fires at the start
of the session's first turn, not when the session opens. After a compaction
the `compact` source is queued and fires at the next turn's start. Live
order: PreCompact, PostCompact, SessionStart `compact`, that turn's
UserPromptSubmit. A hook reading a file on `compact` sees the file as of that
next turn: a line appended after the compaction reached the model (live,
2026-12-05). `clear` was seen live from a thread started with
`sessionStartSource: "clear"`, which source says is what `/clear` does.

**Stdin.** Common: `session_id` (the thread id), `transcript_path`, `cwd`,
`hook_event_name`, `model`, `permission_mode`. SessionStart adds `source`;
tool, prompt, stop and compact events add `turn_id`; UserPromptSubmit adds
`prompt`; Pre and PostToolUse add `tool_name`, `tool_input`, `tool_use_id`
(PostToolUse also `tool_response`); Stop adds `stop_hook_active` and
`last_assistant_message`; Pre and PostCompact add `trigger` (`manual` or
`auto`); SessionEnd adds `reason`.

**Outputs** (source, `hooks/src/engine/output_parser.rs`; context delivery
live):

| Event | Output | Effect |
| --- | --- | --- |
| SessionStart | `hookSpecificOutput.additionalContext`, or plain stdout | context, a developer message |
| UserPromptSubmit, SubagentStart, PreToolUse, PostToolUse | `additionalContext` | context |
| UserPromptSubmit | `decision: "block"` | blocks the prompt |
| PreToolUse | `permissionDecision: "deny"` plus reason | blocks the call |
| PreToolUse | `allow` plus `updatedInput` | rewrites the tool input |
| PreToolUse | `ask`, or `allow` alone | rejected as unsupported |
| Stop | `decision: "block"` plus `reason` | continues, reason is the next prompt |
| PreCompact | `continue: false` | stops the compaction; no context |

**Context cap.** Each context is limited to 2500 tokens by default
(per-handler `additionalContextLimit`). Beyond it the full text spills to
`$TMPDIR/hook_outputs/<thread>/` and the model sees a head and tail preview
plus that path. Keep injected context short.

**Matcher tool names.** Shell tools report `tool_name: "Bash"` with
`tool_input.command` (live). Edits are `apply_patch`, the patch text in
`tool_input.command`; the matcher aliases `Write` and `Edit` select it, so
`Write|Edit` fires on every `apply_patch` and the hook parses the target path
from the patch. `spawn_agent` is aliased `Agent` (source).

**Environment.** A plugin's hook command gets `PLUGIN_ROOT`,
`CLAUDE_PLUGIN_ROOT`, `PLUGIN_DATA` and `CLAUDE_PLUGIN_DATA`, with the session
cwd as its working directory (source, live). User and project hooks get none
of them (source: built with an empty map), so nothing locates a plugin from
those.

**File shape.** `hooks/hooks.json` is the Claude shape, `{"hooks": {"Event":
[{"matcher": ..., "hooks": [{"type": "command", ...}]}]}}`, with only
`description` and `hooks` at top level. It is parsed with
`deny_unknown_fields`: one unknown key rejects the whole file and no hook in
it registers. Live, 2026-12-01: a Claude tree's `"modules"` key gave `unknown
field 'modules', expected 'description' or 'hooks'`. Codex has no JS or TS
hook mechanism, so keep a Codex-bound `hooks.json` free of Claude-only keys.

### Where hooks can live

Source (`hooks/src/engine/discovery.rs`, `config/src/loader/mod.rs`). Outside
a plugin a hook is a layer's `hooks.json` or the `[hooks]` table of its
`config.toml` (both in one layer draw a warning):

- **User:** `$CODEX_HOME/hooks.json` or `config.toml`. No project trust.
- **Project:** `.codex/hooks.json` or `config.toml` in the cwd, any parent up
  to the root, and the repo root. A linked worktree uses the root checkout's
  `.codex`. The project must be trusted (`trust_level = "trusted"`); an
  untrusted project's layer loads disabled.
- **System:** `/etc/codex`, a managed layer.

A plugin's own hooks come from `hooks/hooks.json` or its manifest `hooks`
field, legacy format only. `one-tree.md` weighs these placements for a tree
that keeps an Agent Plugins manifest.

### The trust gate

Source, plus live on 2026-12-01 and 2026-12-05. Every non-managed hook, from a
plugin, the user or a project, stays untrusted until the user reviews it. Only
managed layers (system, MDM, cloud) skip the gate.

- The TUI says "N hooks need review before they can run"; `/hooks` is the
  review screen.
- Approval persists as `[hooks.state."<plugin>@<marketplace>:hooks/hooks.json:<event>:<group>:<index>"]
  trusted_hash = "sha256:..."` in `config.toml`. An edit changes the hash and
  the hook is `Modified`, untrusted again: expect re-approval after each
  update that touches a hook.
- A hook runs only if enabled and managed or trusted, or the run passes
  `--dangerously-bypass-hook-trust` (on `codex` and `codex exec`, not on
  `codex app-server`). `enabled = false` in the same table disables one.

Say in the plugin's install notes that its hooks need one review.

## Driving a session from outside

Codex has no in-process mod and no hook output that runs a slash command
(source). External driving goes through the app-server.

The TUI is by default a client of a shared local app-server daemon; it runs
without it under `--no-daemon`, `--oss`, `-p`, `-c` or `--enable` overrides
outside a short allow-list, `--strict-config` and
`--dangerously-bypass-hook-trust` (source, `tui/src/daemon_startup.rs`). Any
client of the daemon can call:

- `thread/compact/start {threadId}`, with no instructions parameter;
- `thread/name/set {threadId, name}`;
- `thread/queue/add {threadId, input, clientUserMessageId}` (experimental),
  which starts a turn as soon as the thread is idle;
- `turn/start` and `turn/steer`;
- `thread/start {sessionStartSource: "clear"}`.

`codex queue --thread <uuid|name> --message TEXT` wraps `thread/queue/add`;
`codex app-server proxy` pipes stdio JSON-RPC to the daemon's control socket.
The thread id is `session_id` in every hook payload.

Live over `app-server --stdio` with no TUI, 2026-12-01: a rename emitted
`thread/name/updated`; a compact ran PreCompact and PostCompact (`trigger:
"manual"`); a queued message on an idle thread started a turn whose
SessionStart had `source: "compact"`; a new thread with `sessionStartSource:
"clear"` fired SessionStart `clear`.

Live against a running TUI on the shared daemon, 2026-12-14: a user-level Stop
hook running `codex queue --thread <session_id> --message ...` made the TUI
run that message as its next turn with no keypress; a rename from a second
client through `codex app-server proxy` (WebSocket framing over the pipe)
changed the TUI footer and `/status`; a compact from it printed "Context
compacted".

**`/clear` cannot be driven.** A thread another client starts does not
replace the one a running TUI displays, so a fresh-context step is typed by
the user (source, 2026-12-01). `/compact`, a rename and a queued continuation
target the existing thread id.

TUI commands (source): `/compact` takes no arguments (the summary prompt is
global: `compact_prompt` or `experimental_compact_prompt_file`); `/rename
<name>` renames the thread; `/clear [name]` starts a new thread; `/new [name]`
opens the worktree picker; `/title` sets the terminal title and is not a
rename. A skill that ends by telling the user a command to type can use these
spellings.

## Context files and native memory

0.163.0, source plus live on 2026-12-01.

- **AGENTS.md.** `$CODEX_HOME/AGENTS.md`, then each `AGENTS.md` from the
  project root (by `project_root_markers`, default `.git`) down to the cwd;
  `AGENTS.override.md` wins. They are concatenated within
  `project_doc_max_bytes` (32 KiB) and sent as a user-role `<INSTRUCTIONS>`
  block. There is no `@` import: files are spliced verbatim. An untrusted
  project's AGENTS.md is skipped.
- **CLAUDE.md** is not read unless listed in `project_doc_fallback_filenames`
  (a scratch CLAUDE.md left no trace in the prompt input). Ship context as
  AGENTS.md.
- **Native memory** (`[features] memories`, default off) is a background
  pipeline over transcripts into `~/.codex/memories/`. It has no write API for
  a plugin or a skill.

## The sandbox

0.163.0. A plugin whose scripts write project git metadata meets this.

**Hooks run outside the sandbox**, on the host (source; live, 2026-12-01: hooks
wrote a log outside the workspace). Commands the model runs do not.

**Defaults.** Under `codex exec` in a trusted project: `approval_policy:
never`, `workspace-write`, `network_access: false` (live, 2026-12-01). Through
the app-server with no settings, `thread/start` returned `on-request` and
`workspaceWrite` with network off (live, 2026-12-05). Those are the
app-server's defaults for a trusted project; that the interactive TUI gets the
same is inferred, and the 2026-12-14 TUI runs used "Workspace (Ask for
approval)".

**`workspace-write` mounts the project's `.git` read-only, submodule git
directories included** (live, 2026-12-05). A commit in a submodule failed
with `Unable to create '.../.git/modules/<name>/index.lock': Read-only file
system`. One plugin script hit the same refusal on `FETCH_HEAD`, then exited 0
reporting success. Make a script that writes `.git` fail when its git step
fails.

**The model gets an escalation prompt only by asking for one.** Under
`on-request`, no approval request reached the client after a sandboxed
failure. So plugin text must say the command needs escalated permissions.
Evidence, at its real strength (live, one model):

- With no mention, one run did not ask and the commit stayed undone (n=1).
  With the instruction in the user's message the model asked and the commit
  landed (n=1). 2026-12-05.
- With one sentence in the plugin's printed directive ("The commit writes the
  project .git, which your sandbox mounts read-only, so run it with escalated
  permissions"), the model asked before its first attempt in 3 runs of 3. The
  commit landed in 1; two ended on exit 127 because a bare helper name did not
  resolve in the escalated shell. 2026-12-05.
- The released plugin text, which carried that sentence, led 3 runs of 3 at the
  TUI's default permissions to ask for approval before any sandboxed attempt,
  and each commit landed once approved. No run without the sentence was made
  there, so this shows the text works, not that the sentence is the cause.
  2026-12-14.

Treat the sentence as a measured remedy with few baselines, not a proven
mechanism. Call helpers by absolute path, since an escalated command did not
find a bare name.

## Not verified

- Whether the TUI's own `/clear` fires SessionStart `clear`; live only from
  `thread/start`, the TUI path is source reading.
- Whether `codex queue` or a daemon-socket connection works from the agent's
  own sandboxed shell, rather than from a hook.
- Whether a plugin hook (not a user-level one) can queue a continuation, and
  whether a rename or compact requested from inside a Stop hook shows in the
  TUI.
- Whether a root `plugin.json` with no Agent Plugins `$schema` is accepted by
  the other hosts a shared tree serves.
- Whether a `.claude-plugin`-only tree loads its hooks and commands: source
  implies yes, no probe.
- Whether `$CODEX_HOME` is set in a hook's shell (default `~/.codex`), and
  whether the install path holds across an update of a manifest with no
  `version`.
- Why a bare helper name failed under an escalated `bash -lc` in one run
  despite an injected PATH, and whether a non-temporary home's aliases reach
  an escalated command.
- Whether a model follows a `../../bin` instruction worded for another host.
- The commit act without the escalation sentence at the TUI, and whether the
  sentence drove the 3 of 3.
- The public developer docs were not fetched.
