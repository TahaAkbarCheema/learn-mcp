# Step 00 notes: Are You Ready? Readiness Check

Route: On my own
Hours: at home 1 · total 1 (estimate — replace with your actual time)

## Tool versions

Checked in my fork's folder on Windows (Command Prompt):

- `node --version`: v26.15.1 (Step 00 needs 24.22.1 or later)
- `npm --version`: 11.19.0
- `git --version`: 2.51.0.windows.1
- `npx cf --version`: 1.2.0
- `python --version`: 3.13.7 (runs the bootcamp skills' scripts)

## My setup

- Fork: `https://github.com/TahaAkbarCheema/learn-mcp`, cloned with GitHub Desktop (origin = my fork, upstream = panaversity/learn-mcp).
- AI agent: **OpenCode** in the repo root (instead of a Claude project). It reads `AGENTS.md`, which includes the rule that the agent never commits or pushes. I review, commit, tag and push in GitHub Desktop.
- Skills: the 5 skills are available from the repo's `.claude/skills/` automatically in OpenCode — `build-mcp-server`, `build-mcp-app`, `build-mcpb`, `work-checker`, `practice-questions`.
- Skill self-tests (run with Python on Windows):
  - `work-checker`: 35 of 38 passed. Failed: `--run reports a passing typecheck`, `a saved report carries a valid seal`, `a review below the seal doesn't count as an edit`.
  - `practice-questions`: self-test crashed with `FileNotFoundError` on `step-24-timed-practice/work/mock-c/my-answers.md`.
  - These look like Windows bugs in the bootcamp's Python scripts (path separators / line endings), not a setup problem. To report as an issue in `panaversity/learn-mcp`. Until fixed, treat the skills' code half with caution (as their docs say).

## The seven checks

| Check | Passed? | What I read / note |
| --- | --- | --- |
| 1. Git and GitHub | Yes, when this commit is tagged `step-00-done` and pushed with GitHub Desktop | Forked and cloned; review diff, commit, tag, push in GitHub Desktop |
| 2. The terminal | Yes | `node`, `npm`, `git` print versions; set `STOCKROOM_ENV=dev` and echoed `%STOCKROOM_ENV%` (prints `dev`); a new Command Prompt window prints `%STOCKROOM_ENV%` literally because a `set` variable only lives in that session |
| 3. Reading TypeScript | Yes, on second try | Reviewed the test explanations (async/await; Zod `int()` vs whole number; `res.ok` for 404). Fixes: `safeParse` returns `success: false`; `checkStock` returns `{ ok: false, message: "sku and a positive whole quantity are required" }`; 404 returns `{ ok: false, message: "Stock service answered 404" }` |
| 4. HTTP, JSON and APIs | Yes | GitHub API: `200 OK`, `content-type: application/json; charset=utf-8`, `"default_branch": "main"`; a missing repo returns `404 Not Found` |
| 5. SQL basics | Yes, on second try | Query returns one row: `Karachi Foods \| 500`. `WHERE o.total > 100` removes Lahore Traders' only order (50) before `GROUP BY`, so Lahore doesn't appear. `orders.customer_id` is a foreign key pointing at the primary key `customers.id` |
| 6. Keeping secrets safe | Yes, on second try | Locally `NEON_URL` comes from `.dev.vars` (in `.gitignore`; commit `.dev.vars.example` instead). In production: `cf workers secrets update NEON_URL`, run in my own terminal. If a real key reaches a public fork, create a new key and revoke the old one first — deleting the commit isn't enough |
| 7. Working with the agent in a project | Partly | OpenCode session in the fork root reads `AGENTS.md`; all 5 skills available from the repo. Still to do: add command/permission rules in `opencode.jsonc` and never start with `--auto`. Self-tests fail on Windows (see above) |

## Practice

No practice questions for Step 00.

## Reflection

- What I learned: How `async`/`await` works and why `await` is needed before `fetch`; the difference between an integer and a float and why validation catches `2.5`; and how to read a SQL query with `JOIN`, `WHERE` and `GROUP BY`, plus primary and foreign keys.
- What was hard, and how I got past it: TypeScript and SQL were harder than the other checks. I got past them by reading the test explanations and working through each question until I could say why each answer was right.
- What I will learn next on my own: How to build MCP servers, deploy them to solve actual business problems, and then sell them.
