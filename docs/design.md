# plugin-craft — design

This document is a hub: it holds every conclusion, and `docs/references/` holds the argument behind an entry — read the node before re-proposing or changing what it argues.

**Do not re-litigate** — the plugin boundary (D-1), the §7 split point (D-2), the failure-mode scoping of `toolkit-release` (D-5), and the presence of `my human partner` phrasing in shipped skill text (D-9).

## Status legend

`Done` = implemented and pinned by a check. `Done (prose)` = instructions, not code, not tested. `Partial`. `Planned`.

## Functional requirements

**FR-1 · One plugin, six skills and one hook, each firing on a moment.** Every skill description names a moment a session is already in rather than a topic word; the hook fires on the one moment with a mechanical trigger, `claude --version` (D-11). *Done (prose)* for the skills — the `description:` of each `skills/*/SKILL.md`; *Done* for the hook — `hooks/hooks.json`, its matcher and annotation pinned by `tests/claude-version-hook.bats` and its cost on long commands by `tests/claude-version-hook-cost.bats`.

**FR-2 · `hook-authoring` carries the whole hook surface.** The stdin payload, the stdout control surface, the channel mechanics, the `PreToolUse` permission pipeline, the scripted-harness comparison, containing a plugin's own agents, whose frontmatter hooks are dropped, and mods, a plugin's JS/TS hooks module. *Done (prose)* — `skills/hook-authoring/`.

**FR-3 · A deny is taught as splitting three ways by audience.** Verdict on `permissionDecisionReason`, recovery on `additionalContext`, one line on `systemMessage`. *Done (prose)* — `skills/hook-authoring/SKILL.md` §2.

**FR-4 · `skill-authoring` carries what makes a skill findable and self-sufficient.** Description shape and its per-session cost, what `allowed-tools` grants, which second-person forms the imperative rule targets, how a bundled script is reached when the plugin env vars are absent, the rule that agent-bound text carries no conditional a script could have evaluated, framed by the first rule of skill design that mechanical work belongs in the harness, when a self-triggering skill beats a command, and routing a plugin action by what a denial would cost. *Done (prose)* — `skills/skill-authoring/`.

**FR-5 · `verifying-plugin-changes` fires on a symptom with no keyword, and on one error string.** An edit to plugin code that appears not to work while nothing errors; and the auto-mode classifier's hard-failure `gave no verdict` on a file write under `--plugin-dir`, which the skill answers with a relaunch through the dogfood launcher, or a stop and a word to the user. The loading symptoms that print an error or nothing at all — `Agent type not found`, the `which is a sensitive file` prompt, a project hook silent from a subdirectory launch, a rules file that stays unread — are named in the description and routed by a symptom table. *Done (prose)* — the `description:` of `skills/verifying-plugin-changes/SKILL.md`, `references/loading-symptoms.md` and `references/plugin-dir-edits.md`; see L-1.

**FR-6 · `toolkit-release` carries only what goes wrong.** The procedure stays in the vendored `plugin-dev/README.md`, which every consumer of the toolkit already has. *Done (prose)* — `skills/toolkit-release/SKILL.md`.

**FR-7 · No shipped skill text cites the memory store.** No wikilink, no `memory/` path, no bare fact filename. *Done* — `scripts/check-skill-text.sh`, pinned by `just precommit`.

**FR-8 · Every date and build version that grounds a claim survives the move.** Stripping one turns evidence into assertion, and these are the claims most likely to rot. *Done (prose)* — every skill file.

**FR-9 · Migrated facts are retired from the tier, and inbound pointers are repointed.** Every pointer into a retired fact, from a fact that stays, names the skill that now carries the content. *Done (prose)* — `memory/MEMORY.md` and the `ddaanet` tier.

**FR-10 · `plugin-creation` owns the sequence across gitlore, create-plugin and the toolkit, and nothing the shipped docs carry.** It routes away from a bare `--plugin-dir` to the dogfood launcher, and carries why an install aborts on a submodule clone and where a plugin's settings key goes. *Done (prose)* — `skills/plugin-creation/SKILL.md` and its `references/install-and-config.md`.

**FR-11 · The route's state is read by `bin/plugin-craft-creation-status`.** One line per check and a `next` line. The inspected repository is not written to; the python check makes temp files and runs that repository's own `plugin-dev/dist.sh`. The file-format readers it sources live in `lib/creation-status-readers.sh`, outside `bin/` so they stay off PATH. *Done* — pinned by `tests/plugin-craft-creation-status.bats` in `precommit`.

**FR-12 · `session-transcripts` carries reading a session JSONL correctly.** The structural flags to key on, one message spanning several entries, where sub-agent transcripts live, how slash commands and skills are recorded, the two guards a line reader needs and finding a transcript by session id, behind a symptom table. *Done (prose)* — `skills/session-transcripts/`.

## Non-functional requirements

**NFR-1 · A description is a recurring cost.** It is injected at session start in every repo where the plugin is enabled, not merely displayed, so its length is paid per session and is written to earn it. *Done (prose)* — the frontmatter of each `skills/*/SKILL.md`.

**NFR-2 · Skill bodies are reachable in full at invocation.** This is the property recall could not provide and the whole reason the content left memory. *Done (prose)* — `skills/`.

**NFR-3 · Release infrastructure is vendored, never hand-written.** Pinned to a `dist-` tag from `claude-plugin-dev` and never hand-edited. *Done* — `plugin-dev/`, pinned by the toolkit's version-guard hook.

**NFR-4 · FR-7 is enforced mechanically rather than by review.** The failure is silent for the consumer and invisible to the author, so a reviewer catching it is not a control. *Done* — `scripts/check-skill-text.sh`, pinned by `just precommit`.

## Architecture

A Claude Code plugin with no commands and no agents, and one hook: `hooks/hooks.json` registers a `PostToolUse` hook on `Bash` that runs `hooks/claude-version.sh`, with two helpers beside it, `running-version.sh` and `is-claude-version-call.sh`. Six skills under `skills/`, discovered from the plugin root; `hook-authoring` additionally carries `references/output-channels.md`, `references/input-and-harness.md`, `references/plugin-agent-containment.md` and `references/mods.md`, which its `SKILL.md` routes to by what a reader arrives holding; `skill-authoring` carries `references/bundled-scripts.md`, routed to the same way; `verifying-plugin-changes` carries `references/which-version-runs.md`, opened only to pin which plugin version a repo, session or transcript ran, `references/plugin-dir-edits.md` for edits under a loaded plugin root, and `references/loading-symptoms.md`, a symptom table for what fails to load; `plugin-creation` carries `references/install-and-config.md`; `session-transcripts` carries `references/entry-shapes.md`, `references/locating.md` and `references/reader-guards.md` behind a symptom-table hub. `bin/plugin-craft-creation-status` is the `plugin-creation` skill's probe, a bash entry point that sources `lib/creation-status-readers.sh`, found from the script's own location through any symlinks; `dist.include` ships `bin`, `lib` and `hooks`.

`plugin-dev/` is the `claude-plugin-dev` toolkit, vendored by `git subtree` at a `dist-vX.Y.Z` tag. It supplies `just release`, `resume-release`, `check-version` and `update-plugin-dev` through `release.just`, and a `PreToolUse(Write|Edit)` version-guard hook that comes from the project-scoped `plugin-rig@ddaanet` plugin. The directory is generated content: changes go to the toolkit repo and arrive here through `just update-plugin-dev`.

`memory/` is a gitlore submodule with the shared `ddaanet` tier mounted at `memory/ddaanet/`. That tier is this plugin's source material and is shared with other repositories, so it is read for content and edited only to retire what has migrated.

`justfile` imports the toolkit's recipes and defines the two the toolkit requires. `precommit` depends on the toolkit's `check-refs`, `check-size`, `check-frontmatter` and `check-modes`, then validates the plugin manifest and `hooks/hooks.json`, syntax-checks and shellchecks `scripts/`, `hooks/`, the probe and its lib, and runs `check-skill-text.sh` and the bats suites under `tests/`. `check-frontmatter` parses YAML with PyYAML, which comes from the uv `.venv`: `pyproject.toml` lists `pyyaml` in its dev group, `uv sync` materializes the venv, and `.envrc` puts `.venv/bin` on PATH. `prerelease` depends on `precommit` and adds nothing yet.

`scripts/check-skill-text.sh` walks `skills/**/*.md` NUL-delimited and fails on three patterns: a `[[wikilink]]`, a `memory/` path, and a bare `.md` filename matching a known source fact. Only the wikilink check skips code, since `[[ ... ]]` is bash syntax that skill prose must be able to name: it ignores code spans, which may cross a line break within a paragraph, and fenced blocks. The memory-path and filename checks read every line. The skipping is a line scanner rather than a Markdown parser, and its header states the residual bounds: block boundaries that are not blank lines can mispair a span across list items, indented code blocks are not recognised, a fence may be indented by any amount, and an unclosed fence runs to the end of the file. It prints `file:line:text` for each hit and exits non-zero.

## Design decisions

**D-1 · Six skills, one plugin.** Context cost is per-skill, since every enabled skill's `description:` is injected at session start and counted under `/context`'s *Skills*. Packaging is therefore neutral on cost, and the plugin boundary is an enablement decision instead. These six share one moment — setting up a repository to build on the harness, building on it, or debugging it, reading its transcripts included.

**D-2 · `hook-output-channels` splits at §7.** Sections 1–6 are hook mechanism and belong with the skill; §7 is prose craft, and the source file scopes its own rule to "DENY channels, not DIRECTIVE channels", which is a wording rule rather than a mechanism. §7 stays in the tier for the sibling `craft` extraction. **Reopen-if** `craft` declines the section.

**D-3 · Each description names the moment, not the topic.** "Authoring or debugging a hook", "verifying plugin code you just edited" — not "hooks" and "plugins". The hardest case is the reason the plugin exists: the stale-plugin-code symptom has no token a tool result will ever print, so an index line could never match it. Naming the topic again would reproduce that failure in a new format.

**D-4 · The hook and skill authoring skills complement `plugin-dev`, they do not replace it.** `plugin-dev:hook-development` covers configuration and event basics; `plugin-dev:skill-development` covers structure and progressive disclosure. Both ship in a marketplace plugin, so the gaps cannot be closed at their source. Each description states the delta rather than a bare "complements X", because a bare claim gives the model nothing to route on.

**D-5 · `toolkit-release` is scoped to failure modes.** `plugin-dev/README.md` ships with the vendored files to every consumer and already owns installing, updating, the two-tag scheme, the required recipes and the release conventions. What it does not carry is what goes wrong while running them — the sandbox death at the marketplace bump, what the permission classifier weighs when the push is nested in a recipe, what `error: uncommitted changes` actually excludes, the `url.<base>.pushInsteadOf` rewrite the push-route preflight deliberately does not check, a gate failure that reads as a failed release, the `just --list` check owed after a subtree pull, and reading the migration notes and source log across a pull. The skill covers that and points at the README for the rest. **Reopen-if** the README absorbs the failure modes — which is how the first-release section left, toolkit 0.8.0 having documented the procedure and rewritten the hook message that misdirected.

**D-6 · Distributed skill text never cites the memory store, and a script enforces it.** Consumers do not have the store, so a wikilink or a `memory/` path dangles for every one of them. The criteria are inlined at write time. Review alone is insufficient because the failure is silent — the skill reads as complete with a dead pointer in it — so `check-skill-text.sh` runs from `precommit`.

**D-7 · Each skill is a hub, with reference files where its content outgrows one.** `hook-authoring`'s merged source is roughly 48 KB, past the point where one file reads as a routing document. `SKILL.md` holds what a reader needs before knowing which question they have: the control surface, the three-way deny split, and how to choose a channel. The reference files hold the mechanism. `skill-authoring` was a single file until the conditionals rule pushed it past the ~200-line hub cap; the bundled-scripts material, the largest block and the one a reader needs only when a skill must run a script, moved to `references/bundled-scripts.md`, leaving a short routing summary. `verifying-plugin-changes` went the same way when the toolkit's byte cap on a `SKILL.md` hub caught it: the per-scope pinning and lazy-release material, needed only to pin which version ran, moved to `references/which-version-runs.md`; the plugin-dir edit failure and the loading symptoms followed into references of their own, each needed only on its symptom, and `plugin-creation`'s install and settings symptoms likewise. `toolkit-release` is a single file and does not need the hop.

**D-8 · Migrated facts are retired from the tier; two are reduced rather than removed.** Leaving them costs index bytes against a capped loader for content now shipped in full. `hook-output-channels` kept §7 until `craft:directive-writing` took it, and was retired on 2026-09-24 once its last mechanism, ANSI rendering on `systemMessage`, landed here. `claude-plugin-dev` keeps the `edify`-does-not-vendor exception, which is in neither the vendored README nor the skill. Every inbound pointer from a fact that stays was repointed at the skill carrying the content.

**D-9 · `my human partner` phrasing ships as-is in skill bodies.** It reads as house voice rather than as a defect, on the `superpowers` precedent. A line carrying it is rewritten only where it is separately an imperative-form violation, and then for that reason.

**D-10 · The script detects, the body judges.** The probe checks only what no downstream gate reports before harm: the release preflight refuses a missing `MARKETPLACE_DIR` and a sandboxed run before anything public, naming the fix, so those are invoked, not pre-checked. `origin` is probed early anyway, because creating the remote is an outward-facing decision. The probe ships as an entry script plus a sourced lib to keep both under the 400-line cap. **Reopen-if** the toolkit or gitlore absorbs a step, as D-5's did: the body shrinks, and the probe keeps the check only if it still reports earlier.

**D-11 · A shipped hook annotates `claude --version`.** `claude --version` prints the installed binary's version, but a session keeps the version it launched with, so after an update the two differ and an agent that stamps an observation with the printed version records the wrong build. The prose rule existed and did not prevent it, since nothing makes an agent read it at the moment it runs the command, and the trigger is a keyword. The hook speaks only on a mismatch, through `additionalContext` alone; its matcher, its version sources and its timeout are in [references/claude-version-hook.md](references/claude-version-hook.md). This is the plugin's first shipped executable code, which is why FR-1 and the Architecture changed. **Reopen-if** Claude Code exposes the running version to hooks directly.

## Rejected alternatives

One line each; the argument behind each is in [references/rejected-alternatives.md](references/rejected-alternatives.md), read before re-proposing one.

- **Widening `toolkit-release` to cover setup** — D-5 scopes it to failure modes; setup is a route, a release failure a symptom.
- **Keeping the route in the `claude-plugin-dev` memory fact** — recall fires on a token the motivating session never held.
- **Prose only for the `claude --version` trap (D-11)** — the written rule did not stop the incident; a literal command suits a hook.
- **A `PermissionDenied` hook for the classifier's no-verdict (FR-5)** — its context never reaches the model. **Reopen-if** Claude Code delivers it.
- **Reading the version from `CLAUDE_CODE_EXECPATH`** — undocumented and install-layout dependent; the transcript field is documented.
- **Naming it `craft:plugin-dev`** — a third meaning for a word already naming the vendored directory and a skill namespace.
- **Shipping this content from the `claude-plugin-dev` repository** — a skill under a consumer's `plugin-dev/` never loads.
- **Folding it into `craft`** — different moment and audience; the two sets would compete in one description list.
- **Leaving the content in memory and splitting each body under the recall cap** — task-shaped triggers never match an index line.
- **A skill on `git subtree` grafting the wrong tree** — `plugin-dev/README.md` already ships the mechanism and symptom to every consumer (D-5).
- **`exit 2` plus stderr as the deny mechanism** — no `ask`, no `systemMessage`; uniform stdout JSON keeps every script one shape.
- **Treating the tier's existing `additionalContext` sentence as covering a deny** — it claimed only the allowed-then-failed case.
- **A separate skill for mods** — a mod is a hooks module; a `hook-authoring` reference and a description clause cost less.
- **Letting review alone enforce D-6** — the failure is silent; kept because this alternative keeps suggesting itself.

## Limitations

**L-1 · Nothing guarantees a symptom-shaped description fires.** FR-5's trigger is an observation with no keyword, so the description has to supply the vocabulary a session will be holding. Whether it matches is a property of the model at match time and is not testable from inside the repository.

**L-2 · The FR-7 check cannot see every dangling identifier.** It matches wikilinks, `memory/` paths and known fact filenames. Internal requirement or decision ids (`FR5a`, `(D14)`) and paths into another repository pass it and need a reader.

**L-3 · The `claude --version` hook has residual bounds.** Wrappers (`env X=1 claude -v`, `command claude -v`) a path-qualified `claude` and a command led by `time`, `{` or `if` are not matched, and a consumer without `jq` gets silence. Both are deliberate: a false annotation costs more than a missed one. Behaviour across a real mid-session update is untested.

## Non-goals

**N-1 · No agent-authoring skill.** Two tier facts share the moment "writing an agent definition" and both sit under the recall cap, so memory still reaches them. If another description earns its cost, they are its content.

**N-2 · No wording guidance.** The user-facing curtness style and the no-actionable-phrases deny rule are `craft`'s, per D-2.

**N-3 · No eval suite.** The skills are prose; `check-skill-text.sh` covers the one property that is mechanically checkable. Whether a description triggers is L-1.

## History

Git history is the record of change: the why of a design-significant change goes in the commit body or into this document and its `docs/references/` nodes, and no changelog is kept beside it.
