# Probing a host without touching the real install

How to test a plugin live on Mistral Vibe, Codex CLI or agy while leaving the
user's own configuration, credentials and checkout alone. Read it before any
live run.

## Cheapest check first

Each host answers the detection and registration questions without a model
call. Run these before spending a turn.

| Host | Check | What it shows |
| --- | --- | --- |
| Codex 0.163.0, 2026-12-01 | `codex debug prompt-input` | the skills and context files the model would get |
| Codex 0.163.0, 2026-12-01 | `hooks/list` over `codex app-server` | each registered hook, its trust status, and load warnings |
| agy 1.5.18, 2026-12-01 | `agy plugin validate <dir>` | the format detected, and components that never load |
| agy 1.5.18, 2026-12-01 | `agy -p /skills`, `agy -p /hooks` | the loaded skills and hooks |

An empty hook list is a result, not a pass: Codex reports zero hooks, no
warning and no error for an Agent Plugins tree that ships some (0.163.0,
2026-12-01).

No such listing was found for Vibe 3.0.1; its check is a headless run.

## Isolate the host's home

| Host | Isolation | Then |
| --- | --- | --- |
| Vibe 3.0.1, 2026-11-28 | `VIBE_HOME=<dir>` moves plugins, config, `.env`, trusted folders and logs | copy the plugin to `<dir>/plugins/<name>`, its dependencies beside it; copy `config.toml`; symlink the real `.env` rather than copying the key |
| Codex 0.163.0, 2026-12-01 | `CODEX_HOME=<dir>` | a model call needs `auth.json` in it: copy it, and delete the copy afterwards; install, `debug prompt-input` and `hooks/list` need none |
| agy 1.5.18, 2026-12-01 | `HOME=<dir>`, used for `agy plugin install` only | the live runs kept the real `HOME` and loaded the plugin from a scratch repository's `.agents/plugins/<name>/`, which needs no install |

Run in a scratch repository or a clone, so that the plugin's own writes land
there. A recursive clone of a repository whose submodule commit is not on the
remote can leave that submodule with every file staged as deleted: a clone
artifact, not the plugin's doing (seen 2026-11-28).

**Trust the scratch project, or the probe tests nothing.** An untrusted
project loses its context files and project hooks on Vibe (pass `--trust`) and
on Codex (`trust_level = "trusted"` for the project in `config.toml`). agy
took `--settings '{"trustedWorkspaces":["<dir>"]}'` for one session.

**Codex hooks need trust of their own.** Read `currentHash` for the hook from
`hooks/list`, write it as `trusted_hash` under `[hooks.state."<key>"]` in the
isolated `config.toml`, and list again: the status turns `trusted` (0.163.0,
2026-12-05). `--dangerously-bypass-hook-trust` exists on `codex` and `codex
exec`, not on `codex app-server`. Use either only in the isolated home.

A Codex home under the system temporary directory gets no PATH aliases, and
says so in a warning (0.163.0, 2026-12-05). The aliases are Codex's own
helpers, `codex-linux-sandbox` and `applypatch`, per the strings of the
installed 0.178.0 binary (2026-12-19), so a plugin command that fails by
bare name there is a real failure.

## Run it headless

- **Vibe**: `vibe --trust --auto-approve --max-price 1 --time-limit 420
  --output-dir <out> -p '/<namespace>:<skill> ...'`. Tool calls land in
  `<out>/session/journal/*.jsonl`, the cost and stop reason in `export.json`
  (3.0.1, 2026-11-28).
- **Codex**: `codex exec` for one turn. To drive several turns, a compaction or
  a `clear` start, speak JSON-RPC to `codex app-server`: its `hook/completed`
  notification carries the context text each hook returned (0.163.0,
  2026-12-05).
- **agy**: `agy -p`, then `agy --conversation <id> -p` for the next turn of the
  same conversation (1.5.18, 2026-12-01).

## Traps

- **A coding agent's command sandbox blocks the run.** From a sandboxed Claude
  Code shell, Vibe could not reach `api.mistral.ai` (2026-11-28), agy reported
  itself logged out because it could not write its own log (2026-12-01), and
  Codex could not create the user namespaces its own sandbox needs
  (2026-12-05). Run the probe outside the sandbox. Do not log in again on the
  strength of that agy message.
- **`agy plugin <subcommand> --help` runs the subcommand.** Only `validate`
  has a help page; `uninstall --help` took `--help` as a plugin name and tried
  to write the import manifest (1.5.18, 2026-12-01).
- **The outer agent's PATH leaks in.** Claude Code puts every enabled plugin's
  `bin/` on PATH, so a host launched from it finds the plugin's commands by
  bare name. Strip those entries first, or a pass proves nothing (agy probe,
  2026-12-01).
- **Prove the source, not the symptom.** A model can repeat a fact from a
  compaction summary. To show that a hook re-read a file, change the file
  after the compaction, using a word that appears nowhere else, and ask for
  that word (Codex probe, 2026-12-05).
- **The model's account of a run is not the run.** One reported that a command
  returned no result when it had exited 1 (Codex probe, 2026-12-05). Read the
  exit code and the files.

Delete the isolated home, with any credential copy in it, when the probe ends.
