# Troubleshooting

Failure modes of `codex-review`, keyed to what the user sees.

## `codex: command not found`

The Codex CLI is not installed. Install and authenticate:

```sh
npm i -g @openai/codex
codex login
```

Authentication is interactive — it cannot be completed from a tool call. Ask the
user to run `codex login` themselves (in Claude Code, `! codex login` runs it in
the session). While waiting, `--dry-run` still works and shows exactly what would
have been sent.

## `codex-review: command not found`

The script was not found on `PATH` and `${CLAUDE_PLUGIN_ROOT}` was not set or not
exported into the shell. Invoke it by absolute path from the plugin directory, or
install it standalone:

```sh
curl -fsSL https://raw.githubusercontent.com/cdubiel08/codex-review/main/codex-review \
  -o ~/.local/bin/codex-review && chmod +x ~/.local/bin/codex-review
```

## `codex-review: not a git repository`

The working directory is outside a git repo. Change into the repo first. The
script reviews git diffs only; it has no mode for loose files.

## `codex-review: empty diff for range <range>`

Nothing changed in the resolved range and the working tree is clean. Check the
range in the message — this most often means the base was wrong, not that there
is no work. Confirm with `git log --oneline -5` and `git status --short`, then
re-run with an explicit `--base`.

## The review covered the wrong changes

The plan banner reports the range actually used. When it shows `HEAD~1`, the
fallback chain found no upstream and no `main`/`master`, so only the last commit
was reviewed. Re-run with `--base` naming the real comparison point.

When `dirty=0` but the user expected their in-progress work reviewed, the
changes are already committed and inside the range — that is fine. When `dirty=1`
unexpectedly, uncommitted work is being folded into the review scope alongside
the branch diff.

## Output is JSON mixed with transcript text

The Codex transcript goes to stderr and the findings JSON to stdout; a terminal
interleaves them. Use `--out FILE` and read the file instead of parsing captured
stdout. If a captured stdout must be parsed, the JSON object is the last thing
written to it.

## Empty `findings` array

A real result, not an error: every candidate was refuted during verification, or
no reviewer proposed one. Report it as a clean review at that tier. Escalating a
tier to force findings is only appropriate when the user asks for a deeper pass.

## Spawn failures / thread-limit messages in the transcript

The script sets `agents.max_threads` to `reviewers * 2 + 4`, but completed
threads can keep counting against the limit. The prompt instructs Codex to wait
for running reviewers and run the remainder in waves, so this self-recovers — the
run takes longer and `reviewers_used` in the output reports what actually ran.
Compare it against the banner's planned count when coverage matters.

## The run takes too long

High tiers spawn many subagents at high reasoning effort. Run in the background
and report when it completes rather than blocking. To bound the cost up front,
run `--dry-run` and check the planned reviewer count, then drop a tier or pass
`--model gpt-5.6-terra` to keep the fleet and verification depth at lower cost.

## Unknown argument

`codex-review: unknown arg '<x>'` — the tier must be a bare positional
(`light`, `med`, `high`, `xhigh`, `max`) and everything else takes the documented
flags. `codex-review --help` prints the usage block.
