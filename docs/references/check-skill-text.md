# The skill-text check (FR-7)

The mechanism behind FR-7 and D-6 in [../design.md](../design.md).

`scripts/check-skill-text.sh` walks `skills/**/*.md` NUL-delimited and fails on three patterns: a `[[wikilink]]`, a `memory/` path, and a bare `.md` filename matching a known source fact. Only the wikilink check skips code, since `[[ ... ]]` is bash syntax that skill prose must be able to name: it ignores code spans, which may cross a line break within a paragraph, and fenced blocks. The memory-path and filename checks read every line. The skipping is a line scanner rather than a Markdown parser, and its header states the residual bounds: block boundaries that are not blank lines can mispair a span across list items, indented code blocks are not recognised, a fence may be indented by any amount, and an unclosed fence runs to the end of the file. It prints `file:line:text` for each hit and exits non-zero.
