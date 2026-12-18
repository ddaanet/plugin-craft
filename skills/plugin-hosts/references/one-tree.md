# One tree, several hosts

How to lay out a single plugin tree, or decide against one, so that each of
Claude Code, Mistral Vibe, Codex CLI and agy loads it as intended. Read it when
adding a host, or when a host loads the plugin as something other than
expected.

Versions, unless a line says otherwise: Vibe 3.0.1 (2026-11-25), Codex 0.163.0
(2026-12-01), agy 1.5.18 (2026-12-01). A catalog fact dated 2026-12-08 comes
from a later survey, which read agy 1.5.22 and Codex's default branch.

## Which manifest wins

| Host | Order |
| --- | --- |
| Claude Code | `.claude-plugin/plugin.json` |
| Vibe 3.0.1 | root `plugin.json` with the Agent Plugins 1.0 `$schema`, else a foreign marker such as `.codex-plugin/` or `.claude-plugin/` |
| Codex 0.163.0 | root `plugin.json` with a `$schema` under `https://agent-plugins.org/schemas/`, else `.codex-plugin/`, `.claude-plugin/`, `.cursor-plugin/` |
| agy 1.5.18 | `.antigravity-plugin/plugin.json`, else root `plugin.json`; a tree with only `.claude-plugin/` is converted at install |

Three consequences:

- **A root Agent Plugins manifest decides for all three at once.** Claude Code
  keeps reading `.claude-plugin/`, and `claude plugin validate --strict`
  tolerates the extra root file (2026-11-25).
- **That manifest costs Codex its hooks.** Codex loads no hook from an Agent
  Plugins plugin and reports nothing. Neither `extensions."com.openai".hooks`
  nor a `.codex-plugin/` manifest beside it brings them back.
- **Without that manifest, two foreign markers break Vibe.** A tree carrying
  both `.claude-plugin/` and `.codex-plugin/` and no native root manifest is
  ambiguous, and Vibe does not load it.

On agy, `.antigravity-plugin/plugin.json` is the way to give that host its own
manifest without changing what the others see.

## Where each host's hooks go

| Host | Place | Can the plugin carry it? |
| --- | --- | --- |
| Claude Code | `hooks/hooks.json` | yes |
| Vibe 3.0.1 | `.vibe/hooks.toml` in the project or the user's home | no: a plugin's own hooks are parsed and never run |
| Codex 0.163.0 | `hooks/hooks.json` | only under a `.codex-plugin/` or `.claude-plugin/` manifest |
| agy 1.5.18 | `hooks.json` at the plugin root | yes |

Claude Code and Codex share the path `hooks/hooks.json`, and Codex rejects the
whole file over one unknown top-level key. A `modules` key, which declares a
Claude Code mod, therefore removes every Codex hook. Keep the shared file to
`description` and `hooks`, or ship Codex its own file through the `hooks` field
of `.codex-plugin/plugin.json`. Both work only in a tree with no root Agent
Plugins manifest, and there the second, beside `.claude-plugin/`, makes Vibe
refuse the tree.

agy never reads `hooks/hooks.json`, and the other hosts do not read a root
`hooks.json`, so those two files coexist.

### Getting a hook to Codex from an Agent Plugins tree

No placement is free. Choose by who is willing to pay:

| Placement | Cost |
| --- | --- |
| Drop the Agent Plugins `$schema`, so the tree loads by its `.codex-plugin/` or `.claude-plugin/` manifest | Vibe then needs a single foreign marker, since it skips a root `plugin.json` without the schema; agy still loads one |
| The user's `$CODEX_HOME/hooks.json`, calling a script in the plugin cache | an install step has to write it; the cache path holds the version, so the command has to find the current one; no plugin variables are set |
| The project's `.codex/hooks.json` | per repository; needs the project trusted; no plugin variables are set |
| A second, Codex-only tree with a `.codex-plugin/` manifest | a separate artifact to build and install |

All four also need the user's approval in `/hooks`, again after each edit. These
come from reading the 0.163.0 source (2026-12-01). The last was then run: a
tree built for Codex alone delivered its SessionStart hook (2026-12-05).

## Hook scripts shared between hosts

The contracts differ in field names, output shape and tool names, so one
script needs a translation layer per host, or one thin entry script per host
around shared logic.

| | Claude Code | Vibe 3.0.1 | Codex 0.163.0 | agy 1.5.18 |
| --- | --- | --- | --- | --- |
| Text to the model | `hookSpecificOutput. additionalContext` | `hook_specific_output. additional_context`, `post_tool` only | `hookSpecificOutput. additionalContext` | `injectSteps`, not on tool events |
| Shell tool | `Bash` | `bash` | `Bash` | `run_command` |
| File-edit tools | `Write`, `Edit` | `write_file`, `edit` | `apply_patch`; `Write` and `Edit` match it | unsettled, see `agy.md` |
| Session start event | yes | none | yes, at the first turn | yes, without a source |

The Vibe tool names are the ones `match` takes. Its stdin carries the qualified
name, such as `file_system.bash`; see `mistral-vibe.md`.

A hook that runs and does nothing is most often one of these: output in
another host's shape, or a matcher naming another host's tool. No host was seen
to report either.

## Skill names in cross-references

A plugin named `my-plugin` with a skill `check` is spelled:

- `my-plugin:check` on Claude Code, Codex 0.163.0 and agy 1.5.18;
- `my_plugin:check` on Vibe 3.0.1, which turns `-` into `_`.

One skill naming another by its full name is therefore wrong on one host. A
plugin name with no hyphen avoids the difference. Whether a host resolves a
skill named without its prefix was not checked.

## Reaching a bundled script

Outside Claude Code, a plugin's `bin/` was not on PATH in any probe, and no
plugin-root variable is set in the model's shell. Whether agy exposes the
`bin/` of an *installed* plugin, rather than a workspace copy, is unverified.
Every host does give the model the skill's own location, as a printed base
directory (Claude Code, Vibe) or the absolute path of `SKILL.md` (Codex, agy).
Two ways to use that:

| Choice | Cost |
| --- | --- |
| Put the script in the skill's directory and name it relative to `SKILL.md` | a script used by several skills is copied into each, by a build step |
| Keep it in `bin/`, and tell the model to run `<skill directory>/../../bin/<name>` when the bare name is not found | one failed call first on most hosts, and the model must map the sentence onto its own host's wording |

The second was seen to work on Codex 0.163.0 (2026-12-05) and agy 1.5.21
(2026-12-02). It is not certain: in two Codex runs of three the model stopped at
the failed bare name. A script that finds its siblings from its own location,
not from a variable, works under both.

## Getting it to the user

| Host | Route |
| --- | --- |
| Claude Code | a catalog at `.claude-plugin/marketplace.json` |
| Codex, 2026-12-08 | a catalog the user adds: `.agents/plugins/marketplace.json` first, `.claude-plugin/marketplace.json` as a fallback |
| agy 1.5.22, 2026-12-08 | `agy plugin install <GitHub URL or local directory>`; no third-party catalog |
| Vibe 3.0.1, 2026-12-08 | no installer: the user places the tree in `~/.vibe/plugins/<name>/` |

One repository can carry the Claude Code and Codex catalogs side by side. With
both present Codex never opens the Claude file, so list every Codex plugin in
its own. Both catalogs sit at the repository root, and an entry in either can
point at a subdirectory or at another repository. Codex allows no dot in a
catalog's name.

Vibe is served best by a repository or branch whose root is the plugin: a clone
at a release tag installs as it is, since `.git` is left out of the plugin's
digest (2026-11-25). The same root suits agy.

## One tree or several

Share one tree while the hosts differ only in files that ignore each other.
Build a tree per host, from common sources, once any of these holds:

- Codex needs hooks and another host needs the Agent Plugins manifest;
- the skill text has to name a host's own commands or skill spelling;
- a script in a skill directory is shared by several skills.
