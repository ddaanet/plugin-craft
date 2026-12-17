# Brief: excellent plugin integration with Vibe, Codex and agy

From a handoff session, 2026-12-02, at my human partner's request: "brief in
plugin-craft: absorb mistral, codex, agy portability memories". The Codex and
agy facts were approved as stopgap memory until plugin-craft carries them.

## What to absorb

The aim is excellent integration with each host, not just porting from
Claude Code. My human partner, of an earlier wording of this brief: "'ported
claude code plugin' is not the right framing, it aims at excellent
integration, not just porting from claude." So the guidance starts from what
each host offers a plugin and how to use it well.

The memories below are the raw material, and they are written in the porting
frame: what survives from Claude Code and what drops. Reframe them while
absorbing them. They cover manifest detection, marketplace and install, skill
naming and script lookup, hook events and output channels, context files, and
driving a transition. No plugin-craft skill covers these hosts. Whether this
is a new skill or a reference under an existing one is this repo's call.

In the `ddaanet` memory tier (`memory/ddaanet/` in any repo that mounts it):

- Mistral Vibe: `vibe-native-plugins.md` (the hub), `vibe-plugin-detection.md`,
  `vibe-foreign-hooks.md`, `vibe-hook-io-channels.md`,
  `vibe-hooks-agents-spawn.md`, `vibe-plugin-bin-path.md`,
  `vibe-headless-probe-isolated.md`
- Codex CLI: `codex-plugin-portability.md`
- agy (Antigravity CLI): `agy-plugin-portability.md`

In handoff's own store, so not mounted here:
`/Users/david/code/handoff/memory/vibe-plugin-portability.md`.

`vibe-bg-process-stops.md` and `codex-plugin-bugs.md` are about working inside
or calling those tools, not about plugins for them.

## Evidence

The memories are condensed. The full Codex and agy findings, each fact tagged
with how it was checked and with a list of what stayed unverified:

- `/Users/david/code/handoff/plans/reports/2026-12-01-codex-platform-findings.md`
  (codex-cli 0.163.0)
- `/Users/david/code/handoff/plans/reports/2026-12-01-agy-platform-findings.md`
  (agy 1.5.18)

The Vibe facts are pinned to mistral-vibe 3.0.1.

## Once absorbed

Retire the tier's files and their index lines, so the facts have one owner.
handoff's `vibe-plugin-portability.md` is retired by a handoff session;
handoff's docs cite it (`docs/design/vibe-port.md`).

## Decisions at triage, 2026-12-17

- Home: a skill of its own. Not a reference under `plugin-creation`, which is
  only about creating a new Claude Code plugin.
- Name: `plugin-hosts`, chosen by my human partner 2026-12-17 from a
  `drill:brainstorm-name` round. It names the subject, like
  `session-transcripts`, and is host-neutral. Its risk is a misreading as the
  marketplace and install side only, so the description carries the trigger
  moments: adding a host to a plugin, a manifest not detected, a hook that
  runs and does nothing. `host-integration` was rejected as too vague.
- Name constraint: host-neutral. The skill must still make sense when read
  from Codex or agy, so a name defined against Claude Code (`other-hosts`,
  `non-claude-hosts`, `foreign-hosts`) is out. The skill's description names
  the hosts; the name does not.
- Trigger: my human partner's go, after the two evidence reports are read.
  The tier files stay until the skill is released and installed.
