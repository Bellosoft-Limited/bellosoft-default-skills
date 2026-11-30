# Screenshot evidence for frontend tasks

Goal: a reviewer or QA person sees the changed UI on the ticket without checking out the
branch. Evidence is real or absent.

## When
A task is a frontend task when it carries the frontend tag or its diff touches the UI path
globs (settings table in SKILL.md; the brief may replace them), and `--evidence` is not off.
Capture on the reviewed commit, after the independent review passes.

## What to capture
- Each screen and state named by the task's acceptance criteria. Common states: default,
  loading, empty, error, success, validation failure, disabled, destructive confirmation.
- The viewports and themes the criteria mention (the brief lists the defaults, for example a
  desktop and a phone width, light and dark). Do not multiply variants the task does not touch.
- Before/after for a changed existing screen: take the "before" from the unit's parent
  branch checkout (or the base branch) with the same data.
- At most the screenshot cap per task (default 6). Prefer fewer, well-chosen images.

## How
1. Read the brief's **Evidence** section: start commands for the API/client, base URL,
   test accounts, seed data, routes, and any feature flags. Start the app from the task's
   worktree (the project's `run` skill if it has one). Stop everything you started.
2. Drive it with the project's browser tooling: if the project depends on Playwright, use
   it through the project's own installed version; otherwise use whatever browser tool the
   harness provides. A browser binary that is not installed may be installed once only when
   the brief allows it; otherwise treat it as "no browser".
3. Write a throwaway script in `.omc/swarm-evidence/{RUN}/{TASK}/` (never in the repo), for
   example:
   ```js
   import { chromium } from '@playwright/test'
   const browser = await chromium.launch()
   const page = await browser.newPage({ viewport: { width: 1280, height: 800 } })
   await page.goto(`${baseUrl}${route}`)            // after logging in with the seeded account
   await page.screenshot({ path: `${dir}/${task}-${screen}-${state}-desktop.png` })
   await browser.close()
   ```
   Name files `{TASK}-{screen}-{state}-{viewport}[-light|-dark].png`.
4. Look at every image (open it) before attaching: correct state, no error overlay, no
   secrets, no real personal data, no dev-only banners that confuse QA.

## Attach to the ticket
Jira (no attach operation in `bellosoft-jira` yet; credentials resolved as in its Step 1a):
```bash
curl -s -u "$JIRA_USER:$JIRA_TOKEN" -X POST \
  -H "X-Atlassian-Token: no-check" \
  -F "file=@{path-to-png}" \
  "{JIRA_URL}/rest/api/3/issue/{TASK}/attachments"
```
The response lists each attachment (`id`, `filename`, `content`). Reference the files by name
in the comment captions; inline embedding in the comment is optional and only when the
tracker skill can build the media node reliably. Do not attach the same file twice; on a
re-run, delete nothing, name the new file with a `-v2` suffix.
Plane/OpenProject: use that skill's attachment support if it exists; otherwise list the file
names and local paths in the comment and say they were not uploaded.

## Failure handling (never fake it)
- App will not start, login fails, seed data missing, or no browser: do not block the task.
  Post the text evidence, state "No screenshots: <reason>" and give manual steps, and record
  `evidence: skipped (<reason>)` in the state file and the report.
- Upload fails: retry once; then keep the files local, say so in the comment and the report.
- Never use mocked, edited or hand-made images, and never screenshot a different build than
  the commit under review.

## Housekeeping
Evidence files live under `.omc/swarm-evidence/` (ignored by git) and are never committed.