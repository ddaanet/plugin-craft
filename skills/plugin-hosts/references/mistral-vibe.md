# Mistral Vibe: what a plugin gets and how to use it

This file covers placing a plugin, its manifest, skills, hooks, subagent
dispatch and context files in Mistral Vibe, and what a Claude Code tree
loses there. Every section carries its own pin. "Read" means seen in the
mistral-vibe source, "probed" means observed in a live session, "inferred"
means concluded from either without a direct check.

## Placing a plugin

Pin: Vibe 3.0.1; installed source, `vibe --help` and the public plugins page
(`docs.mistral.ai/vibe/code/cli/plugins`) read 2026-12-08.

Vibe has no installer and no plugin catalog. `vibe --help` lists only `mcp`,
and the installed packages hold no marketplace string. A plugin is a
directory placed by hand:

| Scope | Directory |
| --- | --- |
| User | `~/.vibe/plugins/<plugin>/` |
| Project | `./.vibe/plugins/<plugin>/`, trusted folders only |

A clone of a repository whose root is the plugin installs as-is: `.git` is
in the ignore set of the runtime-state digest, so a clone made at a
release tag digests as its files alone (read, 2026-11-25). A plugin that lives in
a subdirectory of a larger repository needs a manual copy or a sparse clone
(inferred).

Skills alone can also come from an authenticated HTTP skills registry
(`vibe/core/skills/registry/_client.py`). That is a service API, not a file
a repository can carry.

A Claude-format tree placed under `~/.vibe/plugins/` loads (probed
2026-11-23, Vibe 3.0.1, one plugin). Place a copy. A symlink into Claude
Code's plugin cache is likely to dangle after an update, because that cache
holds versioned directories Claude Code prunes (inferred).

## Manifest detection

Pin: Vibe 3.0.1; `vibe/core/plugins/_compatibility.py` read 2026-11-25 and
2026-12-08. Not probed live.

`detect_plugin_source_format` reads a root `plugin.json` first. One whose
`$schema` is the Agent Plugins 1.0 schema
(`https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`) marks the tree
as native, and no other marker is consulted. Without it Vibe looks for
`.codex-plugin/plugin.json`, `.claude-plugin/plugin.json`, and the Kimi and
OpenCode markers.

- A tree can carry a native root `plugin.json` beside `.claude-plugin/`.
  Vibe reads the native manifest and Claude Code reads its own, so one tree
  can serve both.
- A tree matching more than one non-native format is ambiguous and is not
  loaded. Keep at most one foreign marker in a tree meant for Vibe.
- Vibe reads other hosts' plugin manifests, not their catalogs.

## Skills

Pin: Vibe 3.0.1; `_native.py` and the skill tool read 2026-11-22; plugin
load probed 2026-11-25 (six skills loaded).

A native plugin's skills are namespaced from the manifest name with `-`
turned to `_` (`_typescript_identifier`). A plugin named `my-plugin` exposes
`my_plugin:build`, not `my-plugin:build`. In a Vibe-only tree, write every
cross-reference between skills with that spelling. In a tree shared with
Claude Code, Codex or agy, either spelling is wrong on one host: see
`one-tree.md`, "Skill names in cross-references". A Claude-format tree loads its skills as
`{namespace}:{name}` (probed 2026-11-23); whether the `-` to `_` rewrite
applies there was not recorded.

A plugin's `bin/` is never on PATH, and no tool surface exposes it (read,
2026-11-25). The skill tool prints `Base directory for this skill: <path>`
when a skill loads. Reach a bundled script from that line, as `one-tree.md`,
"Reaching a bundled script", lays out; `<base>` is the skill directory.
`PLUGIN_ROOT` is injected into MCP server processes only.

## Hooks

Pin: Vibe 3.0.1; read 2026-11-25; probes dated per item, headless `vibe -p`.

**A plugin cannot carry running hooks.** The loader parses
`ai.mistral.vibe/hooks.toml` (at most 128 hooks and 64 KiB, each name
prefixed with the plugin name) but the harness withholds hook bindings from
Core: "Core calls what it advertises, and neither has an execution adapter
yet" (`vibe/app_server/_plugins.py`). Probed 2026-11-25: a loaded plugin
contributed six skills and zero hook bindings. Ship hooks as foreign
`hooks.toml` in the project or the user scope. Nothing in the plugin load
puts that file there, so plan an install step for it.

An entry (schema read, not probed: `HookConfig` in
`vibe/core/hooks/models.py` and the `[[hooks]]` example in
`vibe/core/skills/builtins/vibe.py`, mistral-vibe 3.0.1, 2026-12-19). `type`
selects the point; `name`, `type` and `command` are required, `match` and
`strict` apply to tool points only, `timeout` defaults to 60 s:

```toml
[[hooks]]
name = "guard-bash"
type = "pre_tool"
match = "bash"
strict = true
command = "/abs/path/to/guard"
```

| Scope | File | Fires |
| --- | --- | --- |
| Project | `<repo>/.vibe/hooks.toml` | trusted folders |
| User | `~/.vibe/hooks.toml` | always |

- **Duplicate names.** A name in both scopes fires once: from the project
  entry in a trusted folder (the user one is dropped as `Duplicate hook
  name`, logged only in the session export; probed 2026-11-27), from the
  user entry in an untrusted one. Differently named hooks in both fire.
- **Where it runs.** In the session cwd, as a plain shell command: the hook
  runner (`_foreign_hooks.py`) adds no sandbox of its own (read, 2026-12-18).
  Do not count on containment. Keep state files in the workdir and find the
  hook script by absolute path. Writes inside the workdir succeeded, and
  writes to `/tmp` succeeded in headless probes on 2026-11-26 (one
  observation per target, no measured rule). A write outside both failed
  silently on 2026-11-25; it was the session-log scratchpad area.
- **Failure.** A hook that cannot start, times out, exits non-zero or prints
  invalid JSON fails open: the call proceeds. Set `strict = true` on a hook
  that guards something. A failed `pre_tool` then denies the call, and a
  failed `post_tool` blanks the result. `strict` on `post_agent` is a
  configuration error. `strict` covers those failures only. At exit 0, empty
  output or a JSON object without a top-level `"decision": "deny"` allows the
  call, a Claude `permissionDecision` included (read, 2026-12-18).
- **Authorable points.** Exactly three (`_hook_config.py`
  `_AUTHORABLE_POINTS`, read): `pre_tool`, `post_tool`, `post_agent`. No
  session-start, prompt-submit or pre-compact point exists, so nothing runs
  before the first tool call. `/compact` keeps the session id and `/clear`
  starts a new one (read, 2026-11-22).
- **Match syntax.** One anchored fnmatch glob, or a `re:` prefix for a
  full-match regex. `re:^(edit|write_file|bash)$` selects several tools.
  Tool names are Vibe's: `bash`, `read_file`, `write_file`, `edit`. A Claude
  matcher such as `Write|Edit` never fires.
- **Reload.** `vibe -c` resumes the same session id and reloads
  `.vibe/hooks.toml`: a hook whose command changed between runs fires in
  its new form (probed 2026-11-26).

### Stdin and output channels

Pin: Vibe 3.0.1; delivery probed live 2026-11-26; `post_agent` row read
2026-11-22.

stdin JSON carries `cwd`, `session_id`, `transcript_path`,
`parent_session_id`, `tool_name`, `tool_input` and `tool_status`. `session_id`
lets a hook that writes shared state exclude its own session.

`tool_name` is the qualified name, unlike the short names `match` takes:
`file_system.bash`,
`file_system.read_file`, `file_system.write_file`, and
`file_system.search_replace` for `edit`. A script that compares it with `bash`
never matches. In `tool_input`, `read_file` and `write_file` name the file
`file_path`, not `path` (read, 2026-12-18). Log the stdin of one real call
before relying on another tool's keys.

A hook answers with one JSON object on stdout and exit code 0. To refuse:

```json
{"decision": "deny", "reason": "text the model reads"}
```

To rewrite a call, at `pre_tool`:

```json
{"decision": "allow", "hook_specific_output": {"tool_input": {"file_path": "/abs/file"}}}
```

`tool_input` replaces all the arguments. Copy the ones from stdin and change
what is needed, because a key left out is lost (read, 2026-12-18).

| Point | Reaches the model | Reaches the user | Dropped |
| --- | --- | --- | --- |
| `pre_tool` | `hook_specific_output.tool_input` rewrite (verified end to end on `read_file`); `deny` | `system_message` notice (read) | `systemMessage`; `additional_context`, with or without `"decision":"allow"` |
| `post_tool` | `hook_specific_output.additional_context`, appended verbatim to the tool result on read, write and bash calls, at user and project scope; `deny` replaces the result with the reason and does not undo the call | `system_message` notice (read) | `systemMessage` |
| `post_agent` | `deny` reason, injected as a retry user message, capped at 3 per hook per turn (read) | not recorded | not recorded |

Use `post_tool` `additional_context` to put text in front of the model, and
`pre_tool` to rewrite or refuse a call. `system_message` is the snake-case
user channel, shown and never read by the model. The camelCase spellings
(`systemMessage`, `suppressOutput`, `hookSpecificOutput`) have no reader in
`_foreign_hooks.py`, so a hook written for Claude Code that emits only those
reaches nobody. Emit the snake-case forms.

## Subagent dispatch

Pin: Vibe 3.0.1; probed 2026-11-26 with catch-all and targeted hooks;
matcher names read in `_hook_matcher.py` 2026-11-25.

A dispatch has no `task` tool call. It is a programmatic call of
`agents.spawn` inside `run_typescript`. Match it with `agents.spawn`,
`agents_spawn` or `spawn`.

- `pre_tool` and `post_tool` fire with `tool_name` `agents.spawn` and
  `tool_input` `{name, message}`, `message` being the child's first message.
  The session record normalises the input to `{agent, task}`.
- **Deny works.** No child session starts, no `post_tool` fires, and the
  reason reaches the model as a `tool_skipped` error while the session
  continues.
- **A rewrite is inert.** The rewrite of `message` reached Core and was
  logged, but the child received the original text. A hook cannot inject
  text into a dispatch prompt.
- The child is its own session. It reads the repository `AGENTS.md` itself
  and carries no hook bindings (the record showed `hook_bindings []`).

## Context files and memory

Pin: Vibe 3.0.1; source read 2026-11-22.

Vibe splices `AGENTS.md` into the prompt verbatim (`get_agents_md_section`).
It expands no `@` import, so other content crosses only by an instruction to
read the file. `CLAUDE.md` is never read. Vibe has no native memory system,
in config or in the harness. A plugin that keeps state between sessions has no
session-start hook to load it with, so put the instruction to read it in the
project's `AGENTS.md`.

## What a Claude-format tree loses

Pin: Vibe 3.0.1; `vibe/core/plugins/_claude.py` read 2026-11-22; skill load
probed 2026-11-23.

The foreign adapter contributes skills and MCP servers.

- Hooks: it maps `PreToolUse` to `pre_tool`, `PostToolUse` to `post_tool`
  and `Stop` to `post_agent`, and reports every other event unsupported.
  Only synchronous shell command hooks pass: no `if` filter, no `async`.
  Matchers are compiled raw, so tool names stay Claude's and miss Vibe's.
  Given that plugin hooks do not run (above), treat all of them as lost and
  ship the `.vibe/hooks.toml` entries instead (inferred; no live probe of a
  Claude hook inside a foreign plugin is recorded).
- Mods: executable `.js` and `.ts` files are refused, so a mod cannot run.
- `bin/`, `CLAUDE.md` and `@` imports behave as under "Skills" and "Context
  files and memory".

## Not verified

- The `hooks.toml` keys by live probe: the schema above was read, not run.
- Whether a Claude hook inside a foreign plugin runs: inferred only, see
  "What a Claude-format tree loses" and "Hooks".
- The `-` to `_` rewrite on a foreign-format tree's namespace ("Skills").
- The `post_agent` row beyond `deny`, and `tool_input` rewrite at
  `post_tool`.
- A hook notice from `system_message` as the user sees it: read in the
  parser, no live display recorded.
- Native-plus-Claude coexistence in one tree under a live Vibe: read only.
- Whether hook writes are limited by a rule: one observation per target.
- Behaviour of commands, agents or other Claude components in the foreign
  adapter: the sources name skills and MCP servers only.
