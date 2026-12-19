# agy (Antigravity CLI): what it offers a plugin

This file covers how a plugin integrates with agy: manifest and install,
skills, hooks, context files, driving, and the terminal sandbox.

Each section states the agy version and date its facts were gathered on.
Evidence kinds: **documented** (public docs at
`antigravity.google/docs/<page>.md`, which describe the current release),
**binary** (strings from the `agy` executable), **help** (`agy plugin`
output), **live** (observed in a run), **inferred** (not run). `cl X.Y.Z`
is the changelog entry of that version. Facts pinned 1.5.21 and dated
2026-12-01 come from runs where `agy --version` said 1.5.18 and the language
server said 1.5.21.

## Manifest and component paths

agy 1.5.18, 2026-12-01 (documented; changelog entries as marked).

A plugin is a directory with a manifest and components at fixed paths.

- The manifest is `plugin.json` at the plugin root, or
  `.antigravity-plugin/plugin.json`, which takes precedence over the root
  one. The validator also accepts `.gemini-plugin/`. The precedence exists
  for repositories that serve several tools: put the agy-specific manifest
  in `.antigravity-plugin/` and leave the root one to the other hosts
  (documented, build-plugins page, "Manifest location" and "Warnings in
  multi-tool repositories"; agy 1.5.22, 2026-12-08).
- Only `name` is required, in kebab-case. The other fields are
  `displayName`, `description`, `version`, `logo`, `suggestedPrompts`,
  `skills`, `disabled`, `author`, `homepage`, `repository`, `license`,
  `keywords` and `extensions`. The schema has `additionalProperties: false`
  (documented, cl 1.3.2).
- A plugin installed by URL is known by its `plugin.json` `name`, with no
  `@marketplace` suffix (documented, agy 1.5.22, 2026-12-08).

Component paths are fixed relative to the plugin root (documented):

| Component | Path | Note |
| --- | --- | --- |
| Skills | `skills/<n>/SKILL.md` | |
| Hooks | `hooks.json` at the root | `hooks/hooks.json` is never read (cl 1.4.3) |
| MCP servers | `mcp_config.json` | `.mcp.json` and `mcp.json` are ignored |
| Agents | `agents/<n>.md` | |
| Rules | `rules/AGENTS.md` (always on), `rules/<n>.md` (with frontmatter) | a root `AGENTS.md` is ignored |
| Tools | `bin/` | "command-line tools ... that the agent can run by name" (cl 1.3.2); see Skills for PATH |

There is no `commands/` component. `agy plugin install` converts `commands/`
into skills (see "What the converter does to a Claude-format tree"), so a
skill added for the same command duplicates it. A workspace copy loads no
commands (live, 1.5.18, 2026-12-01).

A tree carrying the Agent Plugins 1.0.0 `$schema` loads natively. The
validator notes that it "loads as an Agent Plugins plugin while the
enable-agent-plugins-spec flag is on, and as a native plugin otherwise";
the flag defaults to `true` in the CLI's remote config (binary). Under that
spec agy reads `mcp.json` in place of `mcp_config.json` (cl 1.5.14). A
plugin from another host that carries this manifest installed with
`source: antigravity` (live install into an isolated home, agy 1.5.18 and the
follow-up of 2026-12-01, build not recorded).

## Install, update and validate

agy 1.5.18, 2026-12-01 and 1.5.21, 2026-12-02; catalog facts agy 1.5.22,
2026-12-08.

Run `agy plugin validate <dir>` first. It takes a directory, a `.zip`, an
https URL or a `marketplace.json`, plus `--strict` and `--json`. It is the
one `agy plugin` subcommand with a working `--help`. On a native tree it
reports what the loader skips. Seen on a tree that shipped
`hooks/hooks.json`, `commands/` and an agent file (help, build not
recorded): an agent whose frontmatter has `tools: Read, Write` as a string
instead of a list is skipped (error); `commands` is never loaded from a
native plugin (warning); `hooks/hooks.json` is never loaded (warning; see
the component table); a root `plugin.json` with no `version` draws a warning.

On a Claude-format repository root, `validate` says there is no
`plugin.json` and that the tree "doesn't load as is": `plugin install`
converts it (help, 1.5.18).

Install routes:

| Route | Detail |
| --- | --- |
| Google's catalogs | `plugin[@marketplace]`; a bare name means `antigravity-plugins-official`; the other is `@antigravity-plugins-partners` |
| GitHub URL | changelog: GitHub subpaths install, with branch resolution; `validate` documents `https://github.com/<owner>/<repo>/tree/<branch>/<path>`; use of that form with `install` is inferred from the changelog line |
| Local directory | `agy plugin install ./my-plugin` |
| Workspace folder | `<ws>/.agents/plugins/<name>/` loads for that workspace only, with no install step; `/skills` and `/hooks` listed it (documented, live 1.5.18) |

The catalogs are `marketplace.json` files on `www.gstatic.com` named by a
remote-config list (binary, 1.5.22). No command or documented setting adds
a third-party marketplace, and agy never reads a `marketplace.json` from a
third-party repository; `validate` accepts one only to check each listed
plugin. Publishing goes through Google's partner intake. Whether a local
settings override of that list is honoured was not checked. A changelog
string also names an `.agents/plugins.json` entry as a workspace route; the
docs do not mention it.

An installed plugin is a read-only copy in
`~/.gemini/config/plugins/<name>/`. **Reinstalling is the update:** running
the same `agy plugin install` again replaced the installation and dropped
stale files (live, 1.5.21, 2026-12-02, isolated home, one run).

`agy plugin import claude` reads installed Claude plugins under
`~/.claude/plugins/`, not catalogs (documented, 1.5.22). The other
subcommands are `list [--json]`, `uninstall`, `enable`, `disable` and
`link <mp> <target>`; `link` was not run.

## What the converter does to a Claude-format tree

agy 1.5.18, 2026-12-01 (live install into an isolated home; the converted
hooks were not run).

`agy plugin install <repo root>` on a tree with `.claude-plugin/` converts
it. In a tree with a native root `plugin.json`, only `commands/` is converted.
Converted trees record `source: claude-code` in
`~/.gemini/config/import_manifest.json`.

| Claude-format input | Result |
| --- | --- |
| Skills | installed |
| `PreToolUse`, `SessionStart` hooks | installed into a root `hooks.json`, one group named after the plugin |
| `SessionStart` for `compact` | skipped, with a warning |
| `UserPromptSubmit` hook | skipped, with a warning |
| a mod (`"modules": [...]`) | **dropped with no warning** |
| `startup\|clear` SessionStart matcher | flattened into an unconditional SessionStart |
| `Write\|Edit` matcher | `write_to_file\|write_file\|replace_file_content\|edit_file` |
| `Bash` matcher | `run_command` |
| `${CLAUDE_PLUGIN_ROOT}/scripts/x.sh` | `./scripts/x.sh` |

The converter also copied the whole repository tree into the install
directory. It does not touch a script's stdin and stdout contract. Claude
hook scripts emit `hookSpecificOutput` with `additionalContext`; agy reads
`injectSteps` and `decision`, so converted hooks would install and have
their output ignored (inferred, not run). "Installs" is not "works": ship a
native tree with agy-shaped hooks when the hooks matter.

## Skills

agy 1.5.18, 2026-12-01; follow-ups on 1.5.21, 2026-12-01 and 2026-12-02.

- **Discovery** (documented, cl 1.5.16): `<ws>/.agents/skills/` and the
  same folder in each parent up to the repo root (the legacy `.agent/skills`
  is still read), `~/.gemini/config/skills/`,
  `~/.gemini/config/plugins/<p>/skills/`,
  `~/.gemini/antigravity-cli/skills/`, `~/.gemini/skills/` and
  `~/.agents/skills`.
- **Frontmatter** (documented): `name` (must match the folder for plugins;
  kebab-case, 1 to 64 characters), `description` (1 to 1024 characters),
  `disable-model-invocation`, `license` and `compatibility`.
- **Spelling.** A plugin skill is `<plugin-name>:<skill-name>` with the
  hyphens kept: `/skills` listed `probe-plugin:probe`, and `agy -p /skills`
  listed a workspace-folder plugin's skills as `my-plugin:<skill>` (live,
  1.5.18 and 1.5.21). Each skill is also a slash command. The docs show a
  bare `/<skill-name>`; the changelog mentions a `plugin:` prefix in `/`
  autocomplete (cl 1.5.17).
- **Reaching scripts.** The agent loads a skill by running `read_file` on
  the absolute `SKILL.md` path, so it knows the skill directory. In a live
  run it executed `cd <skill dir> && bash scripts/run.sh` from the skill's
  relative instruction. There is no printed base-directory banner and no
  skill-root environment variable. Write script references relative to the
  skill directory, which the docs also say.
- **`bin/` on PATH: not observed.** A tool's `PATH` began with
  `~/.gemini/antigravity-cli/bin`, which looks like a shim directory, and
  the binary names `ANTIGRAVITY_PLUGIN_SHIM_DIR`. Yet a script in the `bin/`
  of a workspace-folder plugin was `command not found` (exit 127; live,
  1.5.18), a bare helper from a copy under `.agents/plugins/` failed the
  same way (live, 1.5.21, 2026-12-02), and an install into an isolated home
  created no shim (that directory held only `agentapi`). An *installed*
  plugin's `bin/` on the model's PATH was not verified in a session that
  had the plugin installed. Give a skill a fallback that runs
  `<skill dir>/../../bin/<tool>` when the bare name does not resolve; that
  fallback ran live (1.5.21, 2026-12-02).
- **Default permissions.** In `-p` with no `--mode` and no skip flag, a
  skill's script ran through `run_command` with no approval, ran `python3`
  (3.13.5) and wrote a file in the repo root (live, 1.5.18; `agentMode`
  defaults to `auto` since 1.5.7).

## Hooks

agy 1.5.18, 2026-12-01; changelog entries as marked.

**Events.** Six, and no others (documented; the binary's `HookArgs` proto
has exactly these):

| Event | Fires |
| --- | --- |
| `SessionStart` | once, when a conversation starts |
| `PreToolUse`, `PostToolUse` | around a tool call |
| `PreInvocation`, `PostInvocation` | before and after each model call |
| `Stop` | when the agent would end its turn |

There is no `UserPromptSubmit`, `PreCompact`, `PostCompact`, `SessionEnd`
or `Notification`. `OnCompaction`, `PreTurn`, `PostTurn` and `OnToolError`
exist in the binary only as the Python SDK's callback surface, not as
`hooks.json` events. The plugins page lists only `PreToolUse`,
`PostToolUse`, `SessionStart` and `Stop` as running from a plugin, while
the build-plugins table includes the invocation pair. A plugin-shipped
`SessionStart` hook fired live. Invocation hooks shipped from a plugin were
not tested (they were tested from a workspace file).

**SessionStart has no source.** Its stdin carries the common fields only
and its args proto is empty. It did not fire on `--conversation` resume,
on `/compact`, or on a resumed turn (live). A hook that must act after a
compaction has no event to use; carry the content in a context include
instead (see Context files).

**Stdin** is camelCase JSON. Common fields: `conversationId`,
`workspacePaths`, `transcriptPath`, `artifactDirectoryPath`, `modelName`,
`lastUserInput`, `hookEventName`, `cwd`. Per event: `PreToolUse` and
`PostToolUse` add `toolCall{id,name,args}` and `stepIdx` (`PostToolUse` also
`error`); the invocation events add `invocationNum` and `initialNumSteps`;
`Stop` adds `executionNum`, `terminationReason`, `error`, `fullyIdle` and
`continuationActive`. The environment carries `ANTIGRAVITY_CONVERSATION_ID`.

**What each output does** (documented):

| Event | Output | Effect |
| --- | --- | --- |
| `SessionStart`, `PreInvocation`, `PostInvocation` | `injectSteps` entry `systemMessage{systemMessage}` | model sees it; persists in history |
| same | `injectSteps` entry `userMessage` | arrives as a user message; persists |
| same | `injectSteps` entry `errorMessage{userMessage}` | shown to the user only |
| `PreInvocation` | `terminationBehavior: "terminate"` | ends the run |
| `PostInvocation` | `terminationBehavior: "force_continue"` or `"terminate"` | continues or ends |
| `PreToolUse` | `decision`: `allow`, `auto_approve`, `deny`, `ask`, `force_ask`, `deny_unless_prior_grant`; plus `reason` | permission verdict |
| `PreToolUse` | `overwrite` | merges into the tool args |
| `PreToolUse` | `permissionOverrides` | permission overrides |
| `PostToolUse` | `{}` only | **cannot change or annotate the result** |
| `Stop` | `decision: "continue"` with `reason` | re-enters the loop, `reason` injected as a system message; consecutive continuations are capped (cl 1.1.9) |
| any | non-zero exit | **fails open** |

Live, a `SessionStart` `systemMessage` reached the model inside a
`<SYSTEM_MESSAGE>` block. After `/compact` the original step was gone and
its content survived only inside the compaction summary. `PostToolUse` cannot
annotate; an `injectSteps` entry from an invocation event is the remaining
candidate, untested from a plugin.

**Where hooks are configured:** `<ws>/.agents/hooks.json`,
`~/.gemini/config/hooks.json`, or a plugin's root `hooks.json`. The format
is named groups: `{ "<group>": { "enabled"?, "<Event>": [...] } }`. Tool
events take `{matcher, hooks:[...]}`; the others take a flat array of
`{type:"command", command, timeout}`, default timeout 30 seconds. Hooks in
`~/.gemini/antigravity-cli/settings.json` are not loaded, so `--settings`
cannot carry hooks. `agy -p /hooks` lists the loaded hooks with no model
turn (cl 1.1.12).

**cwd and variables.** A plugin hook runs with cwd at the plugin root and
gets `PLUGIN_ROOT` and `PLUGIN_DATA` (cl 1.5.3). Live, `PLUGIN_ROOT` was set
and `PLUGIN_DATA` unset for a workspace-folder plugin's hook. The docs
advise relative `./scripts/...` over `${PLUGIN_ROOT}` because older CLIs do
not set it, which contradicts cl 1.5.3; prefer the relative form. MCP
servers get both variables expanded. A hook in a workspace
`.agents/hooks.json` ran with cwd `<repo>/.agents`.

**Matcher tool names.** Matchers saw `read_file` and `run_command` live. The
`init` event's tool list names `view_file`, `write_to_file`,
`replace_file_content`, `multi_replace_file_content` and `sed_file`; the
docs name `read_file`, `write_file` and `edit_file` and say matchers do not
rewrite the legacy names. The converter's matcher lists four write
names. Which name a write hook sees was not observed, so a write matcher
lists every candidate:
`write_to_file|write_file|replace_file_content|multi_replace_file_content|edit_file|sed_file`.

## Context files and the include

agy 1.5.18, 2026-12-01 (documented, live); includes re-verified on 1.5.21,
2026-12-01 and 2026-12-02.

agy reads `AGENTS.md` and `GEMINI.md` (also under `.agents/`) and
`.agents/rules/*.md` in the workspace folder and each parent up to the repo
root, not in subfolders; globally `~/.gemini/{,config/}{AGENTS,GEMINI}.md`
and `~/.gemini/config/rules/*.md`. All are always on, injected into the
system prompt every turn, with a 24,000-byte limit per file after includes
and a 20,000-token aggregate, over which the largest are demoted to
pointers. `CLAUDE.md` is not read.

**The include.** `@[label](path)` in a rule file inlines the file's content,
frontmatter stripped, path relative to the rule file. Bare `@path` only
canonicalizes a path reference. Use the include to hand the model a file it
must always have, such as a task frame:

- the content lands in the system prompt, so it survives `/compact`
  (live, 1.5.18);
- a missing target stays as the literal `@[label](path)` line, with no
  error and no warning, while a present sibling include on the next line
  expanded (live, 1.5.21, 2026-12-01);
- a 5,731-byte include was inlined whole, all 150 filler lines and the
  final nonce (live, 1.5.21, 2026-12-01);
- after an on-disk edit, the next turn of the same conversation saw the
  new content, and so did a fresh conversation after an interactive
  `/clear` in the same process (live, 1.5.21, 2026-12-02, interactive TUI).

A plugin ships always-on rules as `rules/AGENTS.md`; a plugin's root
`AGENTS.md` is ignored (documented, 1.5.18).

## Driving

agy 1.5.18, 2026-12-01; the interactive follow-up on 1.5.21, 2026-12-02.

Slash commands in the interactive session (documented): `/clear` (alias
`/new`) starts a fresh conversation; `/compact [message]` compacts, and
with text the text steers the summary and is then answered in the same
turn; `/rename <name>` renames the session; also `/resume`, `/fork`,
`/rewind`, `/goal`, `/schedule` and `/btw`. Typing `/clear` and then
`/rename <title>` titled the fresh conversation; a pasted
`/compact <direction>` compacted and agy answered in the same turn (live,
1.5.21, 2026-12-02).

Headless (live, 1.5.18):

| Invocation | Result |
| --- | --- |
| `agy --conversation <id> -p "/compact <text>"` | works: a `checkpoint` step, then an answer; no hook fires for the compaction itself, only `PreInvocation`, `PostInvocation` and `Stop` for the turn |
| `-p "/rename x"` | refused: not available in print mode (no conversation manager) |
| `-p "/clear"` | refused: every print-mode run already starts a new conversation |
| `-p /skills`, `-p /hooks` | list with no model turn |

A hook-injected `userMessage: "/compact"` is **not** slash-expanded: it
arrived as a literal second user message with no checkpoint step (live,
1.5.18). So a plugin cannot make agy compact or clear itself through
`injectSteps`. The in-session channels found are `injectSteps` (consumed
within the current loop) and `Stop` `continue`. No JS or TS module surface
exists, and sidecars are App-only.

Out-of-process channels named by the docs or help and not tried for this
use: `agy acp` (a JSON-RPC stdio server that honours leading slash commands
such as `/compact`, cl 1.5.14), `--input-format stream-json`,
`/remote-control`, and the agent's `schedule` tool.

## The terminal sandbox

agy 1.5.21, 2026-12-02 (live, one run).

A plugin script that commits inside a submodule needs to write under the
project's `.git/modules`. agy's terminal sandbox refused it: the command
exited 1 with `Read-only file system` on `.git/modules/<name>/index.lock`.
The agent repeated the command with `BypassSandbox` and it exited 0, the
commit and the staged gitlink both landing. What the skill text should say
is in `SKILL.md`, "A script that writes `.git` needs to say so".

The docs describe the sandbox as on by default (sandbox page) while the CLI
reference gives `enableTerminalSandbox` default `false`; under it, project
folders are read-write and there is no network (documented). The two
disagree and the default was not measured.

## Not verified

- Whether `SessionStart` fires after an interactive `/clear`, and in which
  conversation (agy 1.5.18; the follow-ups did not settle it).
- Whether `schedule`, `acp` or `stream-json` input can carry `/compact`,
  `/clear` or `/rename` into a live interactive session.
- Includes over 24,000 bytes, the 20,000-token aggregate demotion, and an
  include path that is a directory or an unreadable file.
- The 1.5.18 changelog entry (the remote fetch was blocked).
- Open in the body, with the evidence there: an installed plugin's `bin/` on
  the model's PATH (Skills); the tool name a write hook sees (Hooks, "Matcher
  tool names"); `PLUGIN_DATA` for an installed plugin's hooks (Hooks, "cwd
  and variables"); invocation hooks shipped from a plugin (Hooks); a local
  override of the marketplace list and what `agy plugin link` does (Install,
  update and validate); the terminal sandbox default (The terminal sandbox);
  converted hooks running (What the converter does to a Claude-format tree).
