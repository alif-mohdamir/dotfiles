---
name: review-diff
description: Review code changes on the current branch compared to a base (default trunk/origin/main). Detects jj vs git automatically. Pass an optional branch/bookmark as the argument to diff against instead.
disable-model-invocation: false
allowed-tools: Agent Bash Read Grep Glob
---

# Review Code Diff

Orchestrate a code review of the branch diff via parallel sub-agents and a validator. Bugs
& Logic and Generalist always run; Security and Test Coverage run only when triage detects
signal.

**Read `~/.claude/review-pipeline.md` now** and run its stages against the diff below. This
file supplies only what is specific to reviewing a branch diff.

## Diff

Capture the diff. `$ARGUMENTS`, if given, overrides the default base: a jj revset/bookmark
(`main@origin`, `my-feature`) or git revision (`origin/develop`, `feature-x`). Empty falls
back to `trunk()` / `origin/main`.

```
!`BASE="$ARGUMENTS"; if jj root >/dev/null 2>&1; then jj diff --no-pager --from "fork_point(${BASE:-trunk()} | @-)" --to '@-'; else git --no-pager diff "${BASE:-origin/main}...HEAD"; fi`
```

The diff ends at the last commit, so working-copy changes are left out:

```
!`if jj root >/dev/null 2>&1; then [ "$(jj log --no-pager -r @ --no-graph -T empty)" = true ] && echo "Left out: none" || echo "Left out: $(jj diff --no-pager -r @ --stat | tail -1)"; else n=$(git status --porcelain | wc -l | tr -d ' '); [ "$n" = 0 ] && echo "Left out: none" || echo "Left out: $n uncommitted paths"; fi`
```

When it names changes, add them to the `Depth:` line (for example `excludes working copy: 2
files changed`). Reviewers read the working copy, so they may see lines the diff omits.

## Slim target

Launch the `review-slim` agent (`subagent_type: review-slim`) with the pruned diff and the
Overrides below, format per the pipeline's Aggregation stage, then stop unless the Size gate
says to escalate.

## Overrides

None. Reads target the current working copy, and no change description accompanies the
diff, so skip the parts of Triage and Aggregation that compare the diff against one.
