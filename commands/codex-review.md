---
name: codex-review
description: Review the current git diff with a fleet of Codex CLI reviewer subagents (tier-scaled).
argument-hint: "[light|med|high|xhigh|max] [--base BRANCH] [--dry-run]"
---

Run a Codex multi-reviewer code review of the current diff.

Arguments (may be empty): `$ARGUMENTS`

Use the `codex-review` skill for tier selection, invocation, and reporting rules.
Follow it, with these command-specific bindings:

- Pass `$ARGUMENTS` through to the script as given. When no tier is present,
  default to `med`. When a `--base` is absent and the repo has no upstream, say
  which range the script resolved rather than assuming it was right.
- Always pass `--out` to a temp file and read the findings from there, so the
  Codex transcript on stderr cannot corrupt the JSON.
- Run the review in the background and report when it finishes; high tiers take
  minutes.
- Report every finding that comes back, in the returned order, as
  `file:line` + summary + failure scenario + verdict. Do not fix anything unless
  asked — this command reviews, it does not edit.
