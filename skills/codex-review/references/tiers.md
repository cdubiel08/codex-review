# Tiers, sizing, and angles

Reference for how `codex-review` turns a diff into a reviewer fleet. Read this
when choosing a tier for a specific change, explaining the plan banner, or
predicting cost.

## Tier table

| tier    | model           | effort | reviewer floor–ceiling | verification                        | findings cap |
|---------|-----------------|--------|------------------------|-------------------------------------|--------------|
| `light` | `gpt-5.6-terra` | low    | 1–1                    | self-check only                     | 5            |
| `med`   | `gpt-5.6-terra` | medium | 2–4                    | self-check only                     | 7            |
| `high`  | `gpt-5.6-sol`   | high   | 6–10                   | 1 recall-biased verifier per candidate | 10        |
| `xhigh` | `gpt-5.6-sol`   | high   | 8–14                   | 2 independent refuters per candidate | 14          |
| `max`   | `gpt-5.6-sol`   | high   | 10–20                  | 3 refuters + one loop-until-dry finder round | 20  |

`--model` overrides the model without changing any other tier setting — useful
for running `max`'s fleet size and verification on the cheaper `terra` model.

## Surface measurement and reviewer scaling

The script measures the review surface before planning the fleet:

```
units     = changed_files + changed_lines / 80
reviewers = clamp(tier_floor + units / 3, tier_floor, tier_ceiling)
```

Changed files and lines come from the resolved range plus `git diff HEAD`;
untracked files count in full, since every line in them is new. Integer division
throughout, so small diffs sit at the tier floor.

Consequences worth knowing:

- Escalating the tier on a tiny diff raises the model, effort, and verification
  depth, but only lifts reviewer count to the tier's floor. `max` on a two-line
  change is not twenty reviewers' worth of cost.
- A large diff at `med` still caps at 4 reviewers. When a change spans many
  files, the tier — not the size — is what buys coverage.
- An empty diff exits non-zero with a message rather than calling Codex.

## Diff range resolution

In order: `--base BRANCH` → `@{upstream}` → `main` → `master` → `HEAD~1`.
Uncommitted changes (`git diff HEAD`) and untracked files are always folded in;
the plan banner reports `dirty=1` when they are present, and the prompt tells the
reviewers to read untracked files directly.

The banner always prints the range that was actually used. Check it before
trusting the scope — a repo with no upstream and no `main` silently reviews only
`HEAD~1`.

## The eight finder angles

Each reviewer is assigned one angle in this priority order. If reviewers
outnumber angles, the diff is sharded by file and extra reviewers get the
correctness angles on separate shards; if angles outnumber reviewers, each
reviewer takes adjacent angles.

**Correctness (A–C)** — outranks quality when the findings cap forces cuts:

- **A. Line-by-line diff scan** — every hunk plus its enclosing function; for
  each line, what input, state, timing, or platform makes it wrong. Inverted
  conditions, off-by-one, null deref, missing await, falsy-zero, copy-paste
  wrong variable, swallowed errors, unescaped regex.
- **B. Removed-behavior audit** — for every deleted or replaced line, name the
  invariant it enforced and find where the new code re-establishes it. Nowhere
  is a finding.
- **C. Cross-file tracer** — for each changed function, grep callers and callees;
  flag call sites broken by new preconditions, changed return shapes, new
  exceptions, or ordering dependencies.

**Quality (D–H)**:

- **D. Reuse** — new code re-implementing an existing helper; the helper is named.
- **E. Simplification** — redundant or derivable state, near-duplicate
  copy-paste, dead code; the simpler form is named.
- **F. Efficiency** — repeated I/O or computation, sequential independent
  operations, blocking work on hot paths; the cheaper alternative is named.
- **G. Altitude** — special cases patched onto shared infrastructure where the
  underlying mechanism should generalize.
- **H. Conventions** — `AGENTS.md` / `CLAUDE.md` rules governing the changed
  paths, flagged only when the exact broken rule can be quoted.

Each reviewer returns at most 6 candidates with file, line, one-line summary, and
a concrete failure scenario.

## Verification semantics

- **0 votes** (`light`, `med`) — no verifier pass. Each reviewer self-checks its
  candidates against actual file contents and drops anything it cannot anchor to
  a real line. Expect more noise at these tiers.
- **1 vote** (`high`) — one verifier per candidate, deliberately recall-biased.
  `PLAUSIBLE` is the default verdict; realistic-but-unproven states (races, rare
  paths, falsy-zero, boundary off-by-one) survive. Refutation requires quoting
  the line, invariant, or in-diff guard that kills the finding.
- **2–3 votes** (`xhigh`, `max`) — independent refuters, each working a different
  lens (correctness, reachability, blast radius). A candidate survives only if
  fewer than half refute it. `CONFIRMED` requires a verifier to have proved the
  failure path; otherwise `PLAUSIBLE`.

`max` adds one more full finder round after merging, with fresh reviewers told
what was already found and asked only for new findings, stopping when a round
adds nothing that survives verification.

Refuted candidates never reach the output — an empty `findings` array means
nothing survived, not that nothing was proposed.

## Execution model and cost

One `codex exec` call orchestrates the whole review. Reviewers run as native
Codex subagents under the `read-only` sandbox: they can read the repo and run
`git`, nothing else. The script raises `agents.max_threads` to `reviewers * 2 + 4`
to fit the fleet plus a verifier wave; if a spawn still hits the limit, the
prompt instructs Codex to run the remainder in waves, and to fall back to
sequential per-angle review if subagents are unavailable entirely.

Cost scales with tier. Measured on a small diff: roughly 23k tokens at `light`
(terra, 1 reviewer) and roughly 42k tokens at `high` (sol, 6 reviewers). `xhigh`
and `max` on a large diff cost substantially more — use `--dry-run` first to see
the planned fleet size before committing to one.
