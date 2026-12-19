## Remaining

- Retire the nine Vibe, Codex and agy tier files and their `memory/MEMORY.md` index lines, repoint inbound pointers at `plugin-craft:plugin-hosts`, and drop a note in `~/code/handoff/inbox/` that its `vibe-plugin-portability.md` can be retired and `docs/design/vibe-port.md` repointed. The file list is in the plan's "After release" section. Trigger: the skill is released and installed in a session here.
- Check in a live session that `plugin-hosts` triggers on its moments (adding a host to a plugin, a manifest not detected, a hook that runs and does nothing). Trigger: the skill is released and installed in a session here.
- The node one-liner in `skills/session-transcripts/references/locating.md`, offered "for any path", throws ENOENT on a directory that no longer exists (`realpathSync`), the deleted worktree or temp directory case that section serves. Trigger: the next edit of `session-transcripts`.
