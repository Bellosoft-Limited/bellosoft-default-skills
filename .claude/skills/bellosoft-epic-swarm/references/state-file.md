# Swarm state file

Path: `.omc/state/swarm-<run>.md` (ignored by git; each lead writes only its own unit block). Updated after every
task, and on every block, stop and resume. `status` reads it; a re-run resumes from it.

```markdown
# Swarm state: <run>
run: <name>            started: <iso>      status: running | stopping | done | halted
tracker: <jira|plane|openproject|none>     pr-granularity: task|story     lead-model: <m>
stop-requested: false

## Units
### <unit id> (epic {EPIC} | story {STORY})
- worktree: ../{repo}-<unit>
- parent: <base branch> | <parent unit branch>
- branch: feature/<KEY>/<slug>
- wave: 1
- state: pending | running | blocked | in-review | deferred | skipped
- current task: <KEY or none>
- last commit: <sha> <subject>
- tasks: <KEY> done+in-review | <KEY> blocked: <reason> | <KEY> manual (not coded) | <KEY> pending
- pr: <url or none>
- evidence: <attached N files | text only (<reason>) | not a frontend task>
- review: <last verdict, round>
- blockers: <ticket comment link or none>
- plan deviations: <list or none>

## Deferred
- <unit>: waits for parents <a, b> to be merged.
```

## Variant for `--pr group`

Keep the same header, then one `### PR n: <title>` block per group instead of one block per unit: `state`, `story`/`part`/`hours`, `branch`, `parent` (previous PR's branch), `pr`, `review`, `evidence`, `blockers`, the tasks in order as checkboxes (`- [ ] <task> | <tracker key> | <tag> | <hours> | <state> | <title>`), the manual checks attached to that PR, and the checkpoint line when the brief defines one. Add `## Session start` and `## Human prerequisites` checklists, a `## Progress` counter line (PRs, tasks, hours), `## Deferred / blocked`, `## Deviations from the plan` and a newest-first `## Log`. Seed the file from the brief's PR group table before the first run (see `.omc/state/swarm-E15.md` for a worked example).