# Implementation report, issue 60

Rewrote old roots of moved repositories to their new place (rewrite tool, --apply --claude-md).

Counts: the tool rewrote 4 lines in 2 files (2 CLAUDE.md lines, 2 lines in blog/permission-friction-in-claude-code.html). The survey said the same.

Restored: the 2 blog lines (171 and 191). They are quoted command records inside a published post, shown as they were run, so the old spelling is meant. The tool would change them again on a new run.

Net change: CLAUDE.md lines 8-9 rewritten; the agy copy .agents/rules/repo-claude-md.md regenerated from it and its check is clean.

No .claude/settings.json or code changed.
