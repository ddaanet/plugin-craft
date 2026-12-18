# How each skill was split (D-7)

The argument behind D-7 in [../design.md](../design.md).

`hook-authoring`'s merged source is roughly 48 KB, past the point where one file reads as a routing document.

`skill-authoring` was a single file until the conditionals rule pushed it past the ~200-line hub cap; the bundled-scripts material, the largest block and the one a reader needs only when a skill must run a script, moved to `references/bundled-scripts.md`, leaving a short routing summary. `verifying-plugin-changes` went the same way when the toolkit's byte cap on a `SKILL.md` hub caught it: the per-scope pinning and lazy-release material, needed only to pin which version ran, moved to `references/which-version-runs.md`; the plugin-dir edit failure and the loading symptoms followed into references of their own, each needed only on its symptom, and `plugin-creation`'s install and settings symptoms likewise. `toolkit-release` is a single file and does not need the hop.
