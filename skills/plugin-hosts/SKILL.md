---
name: plugin-hosts
description: "What each agent host beyond Claude Code gives a plugin, and how to integrate with it well: Mistral Vibe, OpenAI Codex CLI and agy (Google Antigravity CLI) — manifests and which one wins, catalogs and install, skill names, reaching bundled scripts, hook events and output shapes, context files, sandbox limits, driving a session. Use when adding a host to a plugin, when a host does not detect a manifest or loads the plugin as another format, when a hook is ignored or runs and does nothing on one of these hosts, when a skill's script or sibling skill is not found there, and before probing a plugin live on one. Not for calling Codex from Claude Code, nor for Claude Code's own hooks, which are `plugin-craft:hook-authoring`."
---

# Plugin hosts

How a plugin works well on Mistral Vibe, Codex CLI and agy. Start from what the
host offers, and design the integration for that host. Carrying over a
mechanism from another host is worth doing only where the host has an
equivalent.

Every fact here was checked against one version, named beside it. These hosts
change quickly, and the failures are mostly silent. **Compare the installed
version (`vibe --version`, `codex --version`, `agy --version`) with the pin
before relying on a fact, and probe it again when they differ.**

## The hosts side by side

Pins for the whole table: Vibe 3.0.1 (2026-11-25), Codex 0.163.0 (2026-12-01),
agy 1.5.18 (2026-12-01). A cell with its own version or date overrides them.

| | Mistral Vibe 3.0.1 | Codex CLI 0.163.0 | agy 1.5.18 |
| --- | --- | --- | --- |
| Manifest read first | root `plugin.json` with the Agent Plugins `$schema` | the same | `.antigravity-plugin/plugin.json`, then root `plugin.json` |
| Install | by hand into `~/.vibe/plugins/<name>/` (2026-12-08) | a catalog the user adds, then `codex plugin add` | `agy plugin install <GitHub URL or directory>` |
| Hooks from the plugin | parsed, never run; use `.vibe/hooks.toml` | `hooks/hooks.json`, but none from an Agent Plugins tree; the user approves each in `/hooks` | `hooks.json` at the plugin root |
| Hook events | `pre_tool`, `post_tool`, `post_agent` | twelve, named as in Claude Code where they overlap | `SessionStart`, `PreToolUse`, `PostToolUse`, `PreInvocation`, `PostInvocation`, `Stop` |
| Hook text to the model | `post_tool` `additional_context` | `additionalContext` | `injectSteps`, not on tool events |
| Skill name | `my_plugin:check` | `my-plugin:check`, typed `$my-plugin:check` | `my-plugin:check` |
| Where a skill finds its scripts | the printed base directory | the absolute `SKILL.md` path | the absolute `SKILL.md` path |
| Plugin `bin/` on PATH | no | no | not for a workspace plugin; unverified for an installed one |
| Context file | `AGENTS.md`, no include | `AGENTS.md`, no include | `AGENTS.md` or `GEMINI.md`, with `@[label](path)` includes |
| Driving a running session | not probed | app-server: compact, rename, queue a message (2026-12-14); `/clear` by typing only (source, 2026-12-01) | typing only; `/compact` also headless |

Skills are the surface all three share. Put the plugin's behaviour in skills
and their scripts first, and treat hooks as an addition each host gets in its
own form.

## Symptom to cause

| Symptom | Likely cause | Read |
| --- | --- | --- |
| The plugin is absent, or loads as another format | a manifest the host reads earlier, or two foreign markers on Vibe | [references/one-tree.md](references/one-tree.md), "Which manifest wins" |
| Skills load and no hook does, with no error | an Agent Plugins manifest on Codex; any plugin hook on Vibe; `hooks/hooks.json` on agy | the same file, "Where each host's hooks go" |
| A Codex hook is listed and never runs | not approved in `/hooks`, or edited since | [references/codex-cli.md](references/codex-cli.md) |
| A hook runs and nothing reaches the model | output in another host's shape, or an event with no text channel | the output table in that host's file |
| A hook never fires on an edit or a shell call | the matcher names another host's tools | the same |
| `command not found` for the plugin's own command | `bin/` is not on PATH | [references/one-tree.md](references/one-tree.md), "Reaching a bundled script" |
| One skill cannot find another | the host spells the plugin prefix differently | the same file, "Skill names in cross-references" |
| `Read-only file system` on a path under `.git` | the host's own sandbox | below |
| It works when probed from Claude Code and fails for a user | the probe inherited Claude Code's PATH | [references/probing-a-host.md](references/probing-a-host.md) |

## A script that writes `.git` needs to say so

Codex and agy can run a skill's script in a sandbox that leaves the project
writable and its `.git` read-only, so a commit fails, including one in a
submodule (Codex 0.163.0, 2026-12-05; agy 1.5.21, 2026-12-02). In the agy run
the agent retried outside the sandbox by itself. On Codex the user is asked
only if the model requests it, and left alone the model did not. State in the
text the model reads at that moment that the command writes the project's
`.git` and needs to run with escalated permissions. With that sentence the
model asked first in three runs of three. Name the command by its path there:
two of those runs then failed on a bare command name.

## Where to go

- Adding a host, or choosing the layout:
  [references/one-tree.md](references/one-tree.md), then that host's file.
- Any question about one host:
  [references/mistral-vibe.md](references/mistral-vibe.md),
  [references/codex-cli.md](references/codex-cli.md) or
  [references/agy.md](references/agy.md). Each ends with what was not verified.
- Before any live run on a host:
  [references/probing-a-host.md](references/probing-a-host.md).
