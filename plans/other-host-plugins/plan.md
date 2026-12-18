# Plan: the `plugin-hosts` skill

Draft 2026-12-17, for my human partner's go. Input: `brief.md` beside this
file, the Codex and agy evidence reports in `~/code/handoff/plans/reports/`
(2026-12-01, read in full), the nine tier facts the brief lists and handoff's
`vibe-plugin-portability.md`. Three later reports in the same directory, which
the brief predates, are sources too:

- `2026-12-05-codex-live-smoke.md`: hook trust, the read-only `.git`,
  escalation. Its inline corrections win over the text they correct.
- `2026-12-08-harness-marketplace-survey.md`: catalogs and install routes for
  all three hosts. Its other hosts (pi, opencode, Copilot CLI) stay out.
- `2026-12-14-codex-live-probes.md`: driving a running Codex TUI.

## What the evidence says, before the shape

Seen across the three reports, these are the facts a plugin author trips on.
The skill is organised around them, not around "what drops from Claude Code".

- **Manifest detection is where a plugin silently becomes something else.**
  Vibe and Codex both take a root `plugin.json` carrying the Agent Plugins 1.0
  `$schema` ahead of `.claude-plugin/`. agy installs the same tree natively but
  converts a Claude tree (lossily, dropping a mod with no warning). Codex then
  drops every hook of an Agent Plugins plugin with no error. agy alone lets a
  host-specific manifest (`.antigravity-plugin/plugin.json`) win over the root
  one. Vibe refuses a tree matching several non-native formats.
- **Distribution differs by host.** Codex reads a user-added catalog,
  `.agents/plugins/marketplace.json` ahead of Claude's, with no dots in its
  name. agy has Google's catalogs only, and otherwise installs from a GitHub
  URL or a local directory. Vibe has no installer: the tree is placed by hand.
- **Hooks are the divergent surface.** Vibe: plugin hooks parsed, never run;
  three foreign points; one text channel. Codex: Claude-shaped `hooks.json`,
  trust-gated by `/hooks`. agy: root `hooks.json`, six events, `injectSteps`.
- **Skills are the portable surface.** All three load them; the namespace
  spelling and the script lookup differ (`autodrive_handoff:` vs
  `autodrive-handoff:`; no `bin/` on PATH anywhere observed; no
  `CLAUDE_PLUGIN_ROOT` in the model's shell).
- **Context and driving differ most.** `@` import exists on agy only, as
  `@[label](path)`; Codex has app-server driving, which a running TUI
  reflects, except `/clear`; a running Vibe or agy session is driven only by
  typing (agy takes `/compact` headless, through `--conversation <id> -p`).
- **The host's sandbox can refuse a plugin's script.** Codex
  `workspace-write` and agy's terminal sandbox both blocked a commit inside a
  submodule's `.git`. Codex asks for escalation only if the model requests it,
  so the plugin's text has to say the command needs it.

## Shape

One skill, `skills/plugin-hosts/`, a hub under 10000 bytes plus references,
each read only on its question. Reference names keep the host names; the hub
and the cross-host file name no host as the baseline.

| File | Holds | Read when |
| --- | --- | --- |
| `SKILL.md` | one matrix (host × manifest, plugin hooks, skill name, script lookup, context file, driving), the three trigger symptoms routed to a file, the rule that every fact carries its pin | always |
| `references/one-tree.md` | shipping one tree to several hosts: manifest coexistence and which wins, hook placement per host, matcher and tool names, namespace spelling, finding scripts without a PATH entry | adding a host, a manifest not detected |
| `references/mistral-vibe.md` | detection, foreign `hooks.toml` scopes and sandbox, authorable points, I/O channels per point, `agents.spawn`, base-directory anchor, digest | any Vibe question |
| `references/codex-cli.md` | manifests and order, marketplace, skills, hook events/stdin/outputs, trust gate, app-server driving, AGENTS.md, sandbox | any Codex question |
| `references/agy.md` | plugin format and install, converter behaviour, skills, hook events and `injectSteps`, driving, `@[...]` includes | any agy question |
| `references/probing-a-host.md` | isolating a probe (`VIBE_HOME`, `CODEX_HOME`, an isolated `HOME`), sandbox off for model calls, the `agy ... --help` trap, PATH contamination by Claude Code's own plugin bin | before any live probe |

The description names the hosts (Mistral Vibe, Codex CLI, agy / Antigravity)
and the three trigger moments from the brief: adding a host to a plugin, a
manifest not detected, a hook that runs and does nothing.

## Tasks

Each is a contract; the content comes from the sources named, restated as what
the host offers a plugin first and what a Claude-shaped tree loses second.

1. **Hub and matrix.** Done when `SKILL.md` is under 10000 bytes, the matrix
   cells each carry a host version pin, and no cell asserts a fact the
   reports mark unverified.
2. **Three host references.** Done when each file carries the report's
   evidence tags reduced to a version and date, and the items of its "not
   verified" list that no later probe settled. Settled since: Codex's Agent
   Plugins hook drop (§7), the TUI reflecting outside driving and the Stop hook
   queueing its own next turn (2026-12-14); agy's missing include, and an
   include re-read between turns (follow-up parts 2 and 3). The Codex and agy
   files each state the sandbox refusal with its remedy.
3. **`one-tree.md`.** Done when the viable placements for hooks under an Agent
   Plugins tree (report §8) and the `<skill dir>/../../bin` fallback appear as
   choices with their cost, not as a recommendation, and the catalog or
   install route of each host is stated.
4. **`probing-a-host.md`.** Done when each isolation variable is named with
   the host and the version it was measured on.
5. **Gates.** `just precommit` passes, including `check-skill-text.sh` (no
   memory path, wikilink or fact filename in the skill) and `check-size`.
6. **Design doc.** `docs/design.md` gains one FR (the skill carries the three
   hosts' plugin surface), one decision (separate skill, host-neutral name;
   rejected: a `plugin-creation` reference) and the architecture sentence for
   the new files; `docs/references/rejected-alternatives.md` gets the names
   rejected at triage. Same commit as the skill.
7. **Review.** `drill:review` after each content commit.

## After release

Triggers, in order: the skill is released and installed in a session here.

- Delete the nine tier files and their index lines in `memory/MEMORY.md`;
  repoint any inbound pointer from a fact that stays (`codex-plugin-bugs`,
  `vibe-bg-process-stops`, `claude-plugin-dev` are the likely ones: grep the
  tier) at `plugin-craft:plugin-hosts`. Memory commit goes through
  `gitlore:commit`.
- Drop a note in `~/code/handoff/inbox/` that `vibe-plugin-portability.md` can
  be retired and `docs/design/vibe-port.md` repointed. No edit in that repo.

## Open, with defaults

1. **Split of Vibe's content.** Default: one `mistral-vibe.md` of about 8 KB.
   It splits only if it exceeds the 20000-byte cap.
2. **Handoff's `vibe-plugin-portability.md` facts** (hook-surface events,
   matcher non-renaming, `post_agent` deny retry, AGENTS.md verbatim, no
   native memory, no symlink into the Claude cache). Default: absorbed, since
   the brief names the file; where it overlaps the tier facts, the newer
   tier fact wins.
3. **Pins.** Vibe 3.0.1, Codex 0.163.0, agy 1.5.18 (probes on 1.5.21 and the
   survey's 1.5.22 noted as such). Default: stated per fact, not once at the top, so a stripped
   paragraph keeps its date (FR-8).
4. **Execution.** Default: dispatch the three host references in parallel to
   sonnet agents, each given its sources and the contract above; the hub,
   `one-tree.md` and the design edit stay on the main thread, because they
   need all three in view.
