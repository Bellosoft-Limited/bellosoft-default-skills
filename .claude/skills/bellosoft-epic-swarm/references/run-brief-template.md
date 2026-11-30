# Run brief template

One brief per run, kept verbatim in every lead's prompt. Save it as
`.omc/swarm-briefs/<run>.md` (local, ignored by git; or pass `--brief <path>`). Use ids and
commands from the project; nothing here is specific to one project. It carries what
a lead must not re-derive from the codebase. Keep it factual and short; the plan file stays
the source for task detail.

```markdown
# Swarm brief: <run name>

## Scope
- Epics/stories/tasks in scope, with tracker keys (epic, story, task ranges) and their status.
- Out of scope: items already built, or deferred (and why).
- Tracker: jira|plane|openproject|none. Items start in "<start state>"; ceiling is "In Review".

## Waves and parents
| Unit | Tasks/keys | Parent unit (branch it stacks on) | Wave |
|------|-----------|------------------------------------|------|
- Units with two or more unmerged parents: deferred to a later run.

## PR groups (only with `--pr group`)
| PR | Story | Part | Tasks in order | Hours | Branch | PR title |
|----|-------|------|----------------|-------|--------|----------|
- Generate the groups from the plan's Depends-on: consecutive tasks of one story, respecting dependencies, capped at about 30h; split a story into parts when a later story's task must come in between. Attach manual tasks to the PR of the story's last coded task. State checkpoints (a PR number after which the lead stops for review and merge).

## Known collisions between parallel units
- <file or contract> touched by <unit A> and <unit B>: <rule, e.g. additive change only; whichever merges second re-adds its migration>. Say it in each PR description.

## Before starting
- Baseline command(s) and expected result on the base branch.
- Local-only files the main tree has (never staged), and any file a lead must copy in by hand (never committed).

## Evidence (frontend tasks)
- How to start the API and client from a worktree, the base URL, and how to stop them.
- Test accounts per role and the seed data that makes each screen non-empty.
- Routes for the screens the stories change, and any flags or env vars they need.
- Viewports and themes to capture by default, the screenshot cap if not 6, UI path globs if
  different from the defaults, and whether installing a browser binary is allowed.

## Project rules
- Boundaries and invariants from CLAUDE.md/AGENTS.md and the plan that every task must respect
  (architecture boundaries, security and tenancy rules, i18n, migration naming, test layout).
- Commit/staging rules: stage by path; never force-push; never --no-verify.

## Decided, don't relitigate
- Product and design decisions already made, one line each.

## Not planned, don't fix quietly
- Known gaps owned by other epics or tickets. A lead notes them in the report; it does not fix them.

## Models and cost
- Lead model, reviewer model, any task ids that deserve an escalation and why.
- Resume idle leads by name; relaunch only after ListAgents confirms they are gone.

## Reporting
- Real transitions only. Per story: tasks done/blocked, PR URL, keys moved to In Review, plan deviations.
```