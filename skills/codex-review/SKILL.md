---
name: codex-review
description: This skill should be used when the user asks to "run a codex review", "review this diff with Codex", "codex-review", "get a second opinion on my changes", "review my branch before I push", "run a deep multi-reviewer review", or names a tier ("light/med/high/xhigh/max review"). Runs a tiered, surface-scaled fleet of Codex CLI reviewer subagents over a git diff and reports schema-enforced findings. Use it for cross-model review of committed or uncommitted work; do not use it for reviewing a GitHub PR by number (that is /review) or for non-git code.
version: 0.1.0
---

# Codex Review

Run a multi-reviewer code review of a git diff through the OpenAI Codex CLI, then
report the findings. The bundled `codex-review` script measures the diff, sizes a
fleet of parallel Codex reviewer subagents to it, assigns each a finder angle,
verifies candidates, and returns schema-enforced JSON.

This is a **cross-model second opinion**: the reviewers are GPT-5.6 models, not
Claude. Use it alongside Claude's own `/code-review`, not as a replacement for
reading the diff.

## Preflight

Verify all three before running; each failure has a specific fix in
`references/troubleshooting.md`:

1. `command -v codex` — the Codex CLI must be installed (`npm i -g @openai/codex`).
2. `codex login status` — must be authenticated with GPT-5.6 access.
3. `git rev-parse --git-dir` — must be inside a git repository.

Resolve the script path once, then reuse `$CR`:

```sh
CR="${CLAUDE_PLUGIN_ROOT}/codex-review"; [ -x "$CR" ] || CR=codex-review
```

## Choosing a tier

Default to `med`. Escalate only when the user asks for depth or the change earns it.

| tier    | reviewers | verification            | reach for it when                                  |
|---------|-----------|-------------------------|----------------------------------------------------|
| `light` | 1         | self-check              | a quick sanity pass on a small diff                |
| `med`   | 2–4       | self-check              | the default; ordinary feature or fix work          |
| `high`  | 6–10      | 1 recall-biased verifier| pre-merge review, all 8 angles                     |
| `xhigh` | 8–14      | 2 adversarial refuters  | risky surface — auth, migrations, money, concurrency |
| `max`   | 10–20     | 3 refuters + loop-until-dry | "be exhaustive", release gates, incident follow-ups |

Reviewer count scales with diff size inside the tier's band, so an escalated tier
on a tiny diff still runs cheap. Full tier semantics, sizing math, and the eight
finder angles: `references/tiers.md`.

When the user names a tier, honor it. When the user says "thorough",
"exhaustive", or "before I ship", pick `high` or above and say which was chosen
and why.

## Running the review

Announce the tier and scope, then run. The review takes minutes at high tiers —
run it in the background rather than blocking, and never in a loop.

```sh
"$CR" high --base main --out /tmp/codex-review.json
```

Flags:

- `--base BRANCH` — diff against BRANCH. Omit to use the fallback chain:
  `@{upstream}` → `main` → `master` → `HEAD~1`. Pass it explicitly whenever the
  user names a comparison point; guessing wrong silently changes the review scope.
- `--out FILE` — write JSON to FILE. Prefer this over parsing stdout, because the
  Codex transcript streams to stderr and mixes into terminal output.
- `--model MODEL` — override the tier's model.
- `--dry-run` — print the computed plan and prompt without calling Codex. Use it
  to confirm the scope and cost before an `xhigh`/`max` run, and use it whenever
  the Codex CLI is unavailable but the user wants to see what would run.

Uncommitted and untracked work is included automatically — no need to stage or
commit first. Report the plan banner the script prints to stderr (tier, model,
range, surface, reviewer count) so the user knows what was actually reviewed.

## Reporting findings

The JSON is `{tier, reviewers_used, findings:[{file, line, severity, summary,
failure_scenario, verdict}]}`, already deduped, verified, and ranked most-severe
first.

Present findings in the user's terminal as prose, not as raw JSON:

- Lead with the count and the tier that produced it.
- List findings in the returned order — that ranking is the review's own
  severity judgment; do not re-sort or silently drop any.
- Give each as `file:line` (clickable), the summary, and the failure scenario.
- Carry `verdict` through: `CONFIRMED` means a verifier constructed the failure
  path, `PLAUSIBLE` means realistic but unproven. Do not present `PLAUSIBLE` as
  certain.
- An empty `findings` array is a real result. Report that nothing survived
  verification; do not re-run at a higher tier to manufacture findings unless
  the user asks.

Treat findings as claims from another model, not as verified defects. Before
acting on one, open the cited line and confirm it says what the finding says.
Fix only what the user asks to have fixed.

## Additional resources

- **`references/tiers.md`** — tier table, surface-unit math, reviewer scaling,
  the eight finder angles, verification semantics, cost expectations.
- **`references/troubleshooting.md`** — missing/unauthenticated Codex CLI, empty
  diff, wrong base, thread-limit spawn failures, schema or JSON parse problems.
- **`${CLAUDE_PLUGIN_ROOT}/codex-review`** — the script itself; `--help` prints
  its usage block.
