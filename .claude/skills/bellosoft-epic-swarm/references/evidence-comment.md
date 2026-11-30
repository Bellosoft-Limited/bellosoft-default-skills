# Evidence comment (tracker, when a task reaches "In Review")

Posted once per task, after the PR exists. Wording is freeform; the sections are fixed so QA
can verify without opening the code. Keep it short: a table and a few bullets, not prose.
Build the comment body as the tracker skill expects (Jira: ADF built as one raw JSON
string, as `bellosoft-jira` requires).

```
Result: <one line: what now works, in user terms>. PR: <url>. Commit(s): <sha or range>.

Acceptance criteria
| Criterion (from the task) | How it is met | Evidence |
|---|---|---|
| <AC 1> | <one line> | <test name(s)> / <screenshot file> |
| <AC 2> | ... | ... |

Screenshots (frontend tasks only)
- <file name>: <screen> · <state> · <viewport/theme> · shows <criterion>
- Before/after pairs are named <name>-before / <name>-after.
(or: "No screenshots: <reason>. Manual steps below.")

Verify on the shared environment
1. <steps, starting from a seeded account>
Seed data / flags / env vars / order of operations: <what QA must have in place>

Caveats
- <known limits, deviations from the plan, things deliberately not done, follow-ups owned by other tickets>
- Collisions: <files shared with parallel stories and how they merge> (if any)

Tests: <suites run and the result, with counts>. Complexity audit: <pass/limit>.
```

Rules
- Every criterion of the task appears in the table, including ones met by an existing test.
- Name tests by their real names; never write "all tests pass" without the suite and counts.
- State what was *not* verified (for example "not run against a real payment sandbox").
- No secrets, tokens, real customer data or internal URLs that are not already in the ticket.
- For a story-level PR, post this comment on each task that was built, and a short rollup on
  the story: tasks included, PR link, manual checks still open.