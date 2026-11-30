---
name: bellosoft-epic-swarm
description: >
  Autonomous parallel delivery of planned work, for any project that uses the
  bellosoft planning skills. Runs one lead (developer agent + independent reviewer
  agent) per unit of work (an epic or a story), in parallel where the plan allows
  and stacked where it does not: planning, TDD implementation, code review, PR, and
  tracker transitions with structured test evidence (and screenshots for frontend
  changes), with no human approval gate until a task reaches "In Review".
  Deliberately overrides two global conventions (never touch the tracker without
  asking; leave changes unstaged) ONLY for the work explicitly named in the
  invocation, and never past "In Review". Triggers: /bellosoft-epic-swarm {EPIC}
  {EPIC}, /bellosoft-epic-swarm {EPIC} --unit story, "develop these epics/stories in
  parallel", "swarm the epics", "autonomous delivery", "let the agents run these end
  to end". Requires the work already decomposed via /bellosoft-plan-epic (plan file
  with Depends-on, and tracker keys in the planning status file unless --tracker none).
---

# Skill: bellosoft-epic-swarm

Ids in this file (`{EPIC}`, `{STORY}`, `{TASK}`, `{UNIT}`, `{RUN}`) are placeholders for
whatever the project's plan and tracker use. Numbers shown as defaults are defaults of the
**settings table**, not rules; every one can be overridden by a flag or by the run brief.

## ⚠️ Scope of override — read this before doing anything

Two of the user's global rules are intentionally suspended by this skill, and by nothing
else:

1. **"Never create, transition, or delete a tracker ticket without asking first"** —
   suspended. The swarm moves tasks/stories `To Do → In Progress → In Review` and posts
   test-evidence comments and attachments without per-action confirmation.
2. **"Leave changes unstaged... wait for review"** — suspended. The swarm commits, pushes
   and opens PRs, because "In Review" is meaningless if nothing is up for review.

**The override covers only the work named in the invocation.** It never:
- transitions anything to `Done` / `Closed`, or merges a PR
- touches an epic, story or task not named (or not part of a named epic/story)
- deletes anything (branches, tickets, comments, attachments, worktrees with unpushed work)
- creates tickets (new tracker items still need an explicit user request)

State the override and the concrete scope once at the start (Step 0). Auto Mode means no
stop-and-wait, but the scope must be visible and auditable.

---

## Invocation

```
/bellosoft-epic-swarm {EPIC} {EPIC}            epics, one lead per epic, in parallel
/bellosoft-epic-swarm {EPIC} {STORY} {STORY}   named stories of an epic
/bellosoft-epic-swarm {EPIC} --unit story      every story of the epic not yet built, one lead per story
/bellosoft-epic-swarm status | stop            read the state file | halt after each lead's current step
```

Options (all optional; defaults in the settings table):

```
--unit epic|story        who gets a lead
--pr task|story|group    PR granularity
--model <m>              lead model;   --reviewer-model <m>   reviewer model
--review-rounds <n>      max dev/review rounds per task
--max-parallel <n>       cap on concurrent leads
--tracker jira|plane|openproject|none
--brief <path>           run brief (see Step 0)
--evidence auto|off      screenshots for frontend changes (default auto)
--dry-run                print units, waves, branches, collisions; no side effects
```

**PR groups.** When stories depend on each other in both directions, a story cannot be one PR, yet one PR per task is too many. `--pr group` takes an ordered list of *groups* from the run brief (`references/run-brief-template.md`, section "PR groups"): each group is a run of tasks of one story, in dependency order, small enough to review (the brief states the size cap, default about 30h). A story that cannot be finished in one go is split into parts (`part 1/2`). Groups are stacked in order; manual tasks (`[QA]`) are attached to the group that holds the story's last coded task.

**Vocabulary.** *Task* = tracker sub-task (one coded change). *Story* = group of tasks.
*Unit* = what one lead owns end to end (an epic, with tasks sequential, or a story).
*Wave* = units that can run in parallel. *Run* = one invocation, named from its scope
(`{RUN}`), which keys the state file and the brief.

### Settings (defaults; override by flag or brief)

| Setting | Default | Notes |
|---|---|---|
| unit | `epic` for epic ids, `story` for story ids or `--unit story` | |
| PR granularity | `task` for epic units, `story` for story units | task = chained PRs; story = one PR per story, commits per task; **group** = one PR per brief-defined group of tasks (see below), commits per task |
| lead model / reviewer model | sonnet / sonnet | raise a lead (opus) only on request or via brief escalation list |
| review rounds | 2 | after the last round a failing task is blocked, not shipped |
| complexity limit | whatever `bellosoft-dev-review` defines | never restated here |
| max parallel leads | all units in the wave | cap with `--max-parallel` |
| base branch | the branch `bellosoft-github` opens PRs against; else the repo default | detect, never assume a name |
| worktree path | `../{repo}-{UNIT}` | |
| plan file | the path `bellosoft-plan-epic` writes for the epic | read from the planning status file |
| manual-task tag | `[QA]` | from the plan's tag vocabulary |
| frontend tag | `[FE]` | from the plan's tag vocabulary, plus the UI path globs below |
| UI path globs | `*.vue *.tsx *.jsx *.svelte *.html *.css *.scss` under the client tree | brief may replace them |
| screenshots per task | 6 | `--evidence off` disables, the brief may change the cap |
| state / brief / evidence dirs | `.omc/state/` / `.omc/swarm-briefs/` / `.omc/swarm-evidence/{RUN}/` | all local, ignored by git |

---

## Preconditions (halt entirely if any named item fails)

For every epic/story named:

1. A plan file exists (task order via `Depends on`, ACs, area tags, parent stories). It is
   the leads' operating spec.
2. Unless `--tracker none`: the planning status file shows the epic pushed with story and
   task keys, and the tracker is detected from the profile it names (Jira, Plane or
   OpenProject profile). Tickets already past the start state are reported, not re-run.
3. Anything already built (tracker says In Review/Done, or a merged PR exists) is excluded
   and listed as "skipped, already built".

If any named item fails → **halt**, say which and what to run first (`/bellosoft-plan-epic`,
push to the tracker). Never partially start: a parallel run that silently drops a unit is
worse than not starting.

---

## Step 0 — Pre-flight, brief, override statement

Do all of this before spawning anything.

1. **Expand scope to units and a wave plan.** Parents come from the plan's `Depends on`
   (story level) or the brief. Rules:
   - No unmerged parent → branches from the base branch.
   - **One** unmerged parent → stacks on that parent's branch; starts when the parent's PR
     is open and reviewed (the swarm never waits for a merge).
   - **Two or more** unmerged parents → cannot stack cleanly: **defer** to a later run after
     a human merges the parents, and say so.
   - A blocked parent blocks its dependents; independent siblings continue.
2. **Collision scan** between units of the same wave (they run concurrently, so find
   overlap now, not at merge). From the plans' task descriptions and file hints, flag shared:
   migrations (parallel branches share a parent schema snapshot, so whichever merges second
   regenerates its migration after rebasing), DTOs and API responses, i18n files, DI
   registration, route tables, test fixtures, shared enums. Tell each lead the colliding
   files, require additive minimal changes, and require a note in the PR.
3. **Baseline.** Run the project's test suites once on the base branch. If red, halt and
   report, unless the user lists known failures.
4. **Local-only guard.** Record `git status --short` of the main tree. Everything modified or
   untracked there is **never staged** by any lead (worktrees start from committed code, so
   local files are not copied; a lead that needs one copies it in and never commits it).
   Stage by path; never `git add -A` or `git commit -a`.
5. **Run brief.** Every run has one: the project facts a lead must not re-derive. Template:
   `references/run-brief-template.md`. Sources:
   `--brief`, else `.omc/swarm-briefs/{RUN}.md`, else build one from CLAUDE.md/AGENTS.md,
   the plan and any text the user gave. Show it in the Step 0 output; keep it verbatim in
   each lead's prompt. A user-supplied brief wins; add only what is missing.
6. **Evidence readiness** (when `--evidence auto` and any unit has frontend tasks): confirm
   the brief says how to start the app, the base URL, test accounts and seed data, and that a
   browser automation tool is available (the project's own, e.g. its end-to-end test
   runner, or the harness's). If not, say so now; the run continues with text-only evidence
   and states that in each comment.
7. **Print the override and the audit trail:** scope, units, waves, tracker keys, worktrees,
   branches, models, settings that differ from the defaults, and what is deferred or skipped.
8. `--dry-run` stops here.

---

## Step 1 — Isolate each unit in its own git worktree

Units never share a working tree.

```bash
git worktree add ../{repo}-{UNIT} {parent-branch-or-base}
```

Every git operation for a unit happens in its worktree. Nothing touches the main tree.

---

## Step 2 — Dispatch one lead per unit

Launch every unit of a wave in **one message with multiple Agent calls**, up to
`--max-parallel`; never one at a time. Default `subagent_type: oh-my-claudecode:executor`
with the configured lead model. A later wave starts when its parents' PRs are open and
reviewed.

Each lead's prompt carries: the unit and its plan file, the tracker key mapping, its
worktree and parent branch, the run brief verbatim, the per-task loop (Step 3) verbatim,
strict `Depends on` order, the override banner (headless, this unit only, ceiling "In
Review"), the evidence procedure (Step 4) and the report format (Step 6).

---

## Step 3 — Per-task loop (each lead, sequentially, in dependency order)

For every task:

0. **Manual tasks are not coded.** Tasks with the manual-task tag stay in the start state;
   their checks go into the PR description for a human. Skip to the next task.
1. **Branch.**
   - `--pr task`: the first task branches off the unit's parent (base or parent unit's
     branch), each later task off the previous task's branch: `feature/{TASK}/{short-slug}`.
   - `--pr story`: one branch per story, `feature/{STORY}/{short-slug}`; commits per task.
   - `--pr group`: one branch per group as named in the brief (`feature/{STORY}/{short-slug}[-part-N]`), cut from the previous group's branch; commits per task, `#{TASK}` of the task committed.
   Use `bellosoft-github`'s naming if it differs.
2. **Signal start:** task → "In Progress" (Step 7).
3. **Plan** — the structured plan `bellosoft-dev-plan` produces (test table before steps).
   Self-approved (headless) but written out. A task that needs re-planning gets an
   independent review of the new plan before building.
4. **Execute (TDD)** — `bellosoft-dev-execute`'s protocol exactly: RED (tests written,
   confirmed failing) → GREEN → REFACTOR (complexity above the limit is fixed before
   continuing). Never skip RED. Tests follow the task's scenarios; tests the plan lists as
   "existing tests to update" are updated by the task that breaks them.
5. **Commit + push** — `#{TASK} feat|refactor|chore|fix: Short description` (past tense),
   staged by path, then pushed (an unpushed branch cannot be "In Review"). Never
   `--no-verify`, never force-push.
6. **Independent review** — a genuinely separate agent (`oh-my-claudecode:code-reviewer` or
   `verifier`, never the context that wrote the code) runs `bellosoft-dev-review`'s
   AC-mapping and complexity audit.
   - ✅ READY → continue.
   - ⚠️/❌ → hand the specific gaps back to a dev pass, fix, re-review, up to
     `review rounds`.
   - Still failing → stop this task and its dependents, comment the blocker plainly on the
     ticket, continue with independent siblings. Never report In Review what is not ready.
7. **Collect evidence** (Step 4) for the task, on the reviewed commit.
8. **Open the PR** per `bellosoft-github` conventions:
   - `--pr task`: after each task; base = previous task's branch (or the unit's parent);
     title `[{TASK}] {task title}`.
   - `--pr group`: once, when every task of the group passes review; base = the previous group's branch (or the base branch for the first); title as given in the brief (`[{STORY}] {story title} (part n/m)`); the body lists the group's tasks, the `[QA]` checks attached to it, the collisions and the stack note.
   - `--pr story`: once, when all codable tasks of the story pass review; base = the
     story's parent branch; title `[{STORY}] {story title}`; the body lists the tasks, the
     manual checks, the known collisions, and "Stacked on #N; retarget to the base branch
     after it merges" when stacked.
9. **Signal review-ready** (after the PR exists, since the PR is what is in review): the
   task(s) → "In Review" with the evidence comment (Step 4); for `--pr group`, every task of the group once its PR exists. When every task of a story is
   In Review, the story → "In Review". The epic is never touched.
10. Next task (branching per step 1).

---

## Step 4 — Evidence: the ticket comment and screenshots

Every task that reaches "In Review" gets a comment built from
`references/evidence-comment.md`: result, acceptance criteria mapped to how each is met and
which test or screenshot shows it, how to verify on the shared/staging environment, caveats
(seed data, flags, env vars, ordering), PR and commit links. Freeform in wording, fixed in
what it must answer.

**Frontend tasks also get screenshots.** A task is a frontend task when it carries the
frontend tag or its diff touches the UI path globs, unless `--evidence off`. Procedure
(details and failure handling in `references/screenshot-evidence.md`):

1. Start the app from the task's worktree using the brief's commands; stop it afterwards.
2. Capture each screen and state the task's acceptance criteria name (default, loading,
   empty, error, success, validation; each theme and viewport the criteria mention), at most
   the screenshot cap, with a throwaway script kept in the evidence dir, never in the repo.
3. Check every image for secrets and real personal data; use seeded data only.
4. Attach the files to the ticket and list them in the comment with one caption each
   (screen, state, viewport, which criterion). Before/after pairs when the task changes an
   existing screen.
5. If the app cannot be started, login fails, or no browser tool exists: write that in the
   comment and the report, give the manual steps instead, and never substitute mocked
   or hand-made images as evidence.

Non-frontend tasks attach no images; the comment cites the passing tests per criterion.

---

## Step 5 — State and resume

After every task a lead updates the run's state file (`references/state-file.md`): per unit
worktree, branch, parent, current task, last commit, review result, PR URL, evidence
status, blockers, plan deviations. `status` reads it; `stop` writes `stop-requested`;
re-running the same invocation reads it, skips completed work and continues. **Resume,
don't respawn:** nudge an idle lead by name (`SendMessage`); relaunch only after
`ListAgents` confirms it is gone, then start it from the state file.

---

## Step 6 — Report

Report only real transitions (task done, blocked, decision needed), never "still waiting".
Each lead returns, per story or epic: tasks done / In Review, tasks blocked (reason + link
to the ticket comment), manual tasks skipped, every PR URL, evidence attached or why not,
and any deviation from the plan. The orchestrating session merges the reports into one
summary and lists what is deferred (multi-parent units) and what needs a human (merges,
manual checks, closing). It merges nothing and closes nothing.

---

## Step 7 — Tracker and git routing

- Tracker operations go through the tracker skill: `bellosoft-sync update` (routes to
  `bellosoft-jira` or `bellosoft-plane`; OpenProject has no sync route, so call
  `bellosoft-openproject` directly). Credentials resolve in those skills, never here. With
  `--tracker none`, skip transitions, comments and attachments; keep everything else.
- Attachments: `bellosoft-jira` has no attach operation yet. Use the REST call in
  `references/screenshot-evidence.md` with the credentials `bellosoft-jira` resolves, and
  treat adding an attach operation there as a follow-up. Plane and OpenProject: use their
  skill's attachment support if it has any, else list the files in the comment as local
  paths and say they were not uploaded.
- Git and PR operations follow `bellosoft-github` conventions; never invent a format.
- Never call tracker MCP tools directly from this skill.

---

## Hard rules (non-negotiable even headless)

- Never skip RED. Complexity above the limit blocks a READY verdict.
- Never force-push, never `--no-verify`, never `git add -A`, never commit local-only files
  or evidence files.
- Never transition to `Done`/`Closed`, never merge, never delete.
- The reviewer is a separate agent from the implementer; no self-approval.
- Do not start a unit whose parent is blocked; do not start a multi-parent unit.
- Evidence is real or absent: no mocked screenshots, no claimed checks that did not run.
- If blocked, say so (ticket comment and report); never claim readiness that is not there.
- Never touch anything outside the named scope, including other epics' tickets.

---

## Stopping

`/bellosoft-epic-swarm stop` (or `/oh-my-claudecode:cancel`) halts dispatch of further
waves. A lead mid-task finishes its current step (never abandons a task mid-commit), then
stops before its next tracker or git action.