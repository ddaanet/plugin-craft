---
name: toolkit-release
description: "What goes wrong when releasing a plugin with the vendored `claude-plugin-dev` toolkit, and what to do about it: the sandbox and classifier failures that leave a release half-landed, what `error: uncommitted changes` actually excludes, the push-route rewrite no preflight catches, and the post-pull check that catches a silently broken justfile. Use when running `just release` or `just update-plugin-dev`, when either half-lands, refuses a tree that looks clean, or fails in its gate before publishing anything. The happy path is in `plugin-dev/README.md`."
---

# Toolkit release failure modes

Installing, updating, the two-tag scheme, the install block, the release
conventions, and the mandatory `prerelease` recipe are documented in
`plugin-dev/README.md`, which ships with the vendored toolkit in every
consumer. A release that publishes the `dist` branch has its happy path in
`plugin-dev/manual/dist-branch.md`. This skill covers only what goes wrong —
the part those files do not carry.

## `just release` must run unsandboxed

The marketplace bump is the recipe's last step and its only write outside the
repo. From toolkit 0.5.1 a sandboxed `just release` refuses in preflight, before
anything public, and a sandboxed `just resume-release` refuses at the same
probe (`… is not writable`), whose message names the fix. Unsandboxed,
`just resume-release` completes a release that stopped after its public steps
and is idempotent.

The fix is the `sandbox.excludedCommands` entries and the call form
`plugin-dev/README.md` prescribes in its Conventions: `cd <repository root> &&
just release …`, with nothing else in the call. The entry covers that call only
when the path is absolute, unquoted and already the current directory: from
anywhere else it stays sandboxed and preflight refuses it. A root containing a
space is released from the `!` prompt. Without the `cd`, a subagent's call
releases whichever repository the main session is in. An entry sets the
unsandboxing flag on the call it covers unconditionally. It does **not** auto-approve: an excluded command still goes
through full permission validation. What it buys is that the exclusion is
static, so nothing depends on an agent choosing to pass an override flag.

What the README does not carry. Under auto mode,
`cd <plugin root> && just release; echo …` with `dangerouslyDisableSandbox`
was denied as a safety-bypass flag although the user had named the release, and
nothing started; the bare `just release` ran to completion, marketplace push
included (Claude Code 2.1.296, one run, 2026-10-15). The denied call also
carried a trailing `; echo` and the flag, neither of which the README's form
has; which of the differences drew the denial was not isolated.

The `allowed_domains` parameter on the Bash tool tests whether a call would run
excluded, under auto mode only. A rejection there means that the exclusion
applies, and nothing ran. No rejection means that the call ran sandboxed, where
preflight refuses it. In any other mode the parameter is ignored, so an excluded
call releases and publishes: do not test there, and test only a release the
user has already asked for.

The classifier also weighs whether the release is what the user asked for.
Reached for on the agent's own initiative — mid-way through executing a task
file, with no user message naming a release — `just release minor` was denied
outright as *[Create Public Surface]*, with the exclusion in place; a denial,
not a prompt, so nothing had started and nothing half-landed. The recovery is
to report it and let the user re-instruct, naming the release. Two runs are the
whole evidence, from different repositories ten days apart, so read this as the
shape of the risk rather than a decision rule.

Validation applies to the command as invoked. With that exclusion in place and
no `/add-dir` on the marketplace repo, `just release` completed including the
marketplace push — the nested `git push` inside `release.sh` is not classified
in its own right (verified against Claude Code 2.1.263). Issuing a cross-repo
push directly is the case that gets refused, as an *external repo outside the
trusted source control org*; `/add-dir` on that repo, or an allow rule, is
what clears it. Reaching for `dangerouslyDisableSandbox` on such a call does
not help, since that route is itself subject to the same validation.

## The push-route check has a stated gap

`common_preflight` refuses when `remote.origin.pushurl` is set, because it
sends every `git push origin` somewhere `git ls-remote origin` does not read.
It does not check `branch.<name>.pushRemote` or `remote.pushDefault`: each
picks the remote only for an unqualified `git push`, and every push the
release runs names origin and a refspec. A `url.<base>.pushInsteadOf` rewrite
does split the push from the probes and is **not** checked either: the release publishes to the rewritten repository while every probe
reads the original. Checking it was declined deliberately — the rewrite fires
only when its base prefixes origin's URL, a non-matching base is inert, and a
global rewrite is an ordinary thing to have configured, so refusing on presence
would be wrong. Rule it out by hand before releasing on a machine that carries
one. Plain `url.<base>.insteadOf` needs no check: it rewrites fetch and push
alike.

## A failing gate is not a failed release

`release` depends on `prerelease`, so a gate failure aborts the run before
anything public happens — correct behaviour that looks identical to a release
that broke. Piping the recipe through `tail` compounds it by masking the real
exit status. Re-run the gate on its own before concluding anything about the
tree or the toolkit.

## `error: uncommitted changes` names its own exemptions

The refusal prints the dirty paths and the exclusions it actually applied — for
the plugin repo and for `MARKETPLACE_DIR` alike, the latter with what a dirty
marketplace repo means for a run that already got that far — so read it rather
than reconstructing the rule. From toolkit 0.11.0 a gitlore memory submodule is
exempt. From 0.17.1 the plugin repo also exempts the root `TASK.md` and
`TODO.md`, and the release commit takes them as they are on disk, a deletion
included, and an untracked one git does not ignore: leave a handoff written
before `just release` in the tree. An
unmerged one refuses, and a first release or `--resume` makes no commit, so
neither carries them. The marketplace repo has no such exemption. Any other
tracked path that differs from HEAD, staged or not, refuses the release,
`.claude/settings.json` included; other untracked and gitignored files are not
checked.

## Check `just --list` after a subtree pull

A toolkit version that requires a consumer-side change (the `prerelease`
recipe was one) makes `just` refuse to compile *any* recipe, so the breakage
is invisible until the next unrelated recipe run. Land the consumer-side fix
as its own commit, separate from the subtree-pull merge commit: the merge
commit is toolkit content, the fix is the consumer repo's own. The `just --list`
check stands regardless of the migration notes, which nothing enforces.

## Read the migration notes, then the source log

The source repo keeps no changelog: the notes in `plugin-dev/migrations/`,
one per release that needs a consumer step, are the shipped signal, and
`update.sh` prints the ones for the crossed range after the pull. For the why
behind a note, or for a release without one, read the source history from a
local clone of the source repo: `git -C <source-checkout> log
<old-tag>..<new-tag>` over the crossed source tags (`vX.Y.Z`, not
`dist-vX.Y.Z`), which needs no checkout.

The clone's tags lag the remote until fetched, so run
`git -C <source-checkout> fetch --tags` first. That fetch writes into another
repository, so it is not an agent call: print the command verbatim, with the
real checkout path substituted, in a code block for my human partner to run in
their own terminal, and wait before reading the log.
