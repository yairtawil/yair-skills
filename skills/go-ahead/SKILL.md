---
name: go-ahead
description: Implement the ticket the current branch is named after. Reads the branch name, extracts the Jira issue key from it (e.g. `DEV-74`), fetches the issue, and starts implementing in the code. Use when the developer types `/go-ahead`, or says "go ahead", "start working on this branch's ticket", "implement this ticket", "you know what to do — go", while sitting on a ticket branch. For the full design-doc → breakdown → PR lifecycle use `/dev-task` instead; this one is just branch → ticket → code.
argument-hint: "[extra context] — optional; the ticket comes from the branch name"
effort: high
---

# /go-ahead — branch name → ticket → code

The developer is already on the right branch and has already decided this should be built. Your job is to figure out *what* from the branch name and start writing code. No design doc, no ticket breakdown, no gates — that's `/dev-task`.

## 1. Read the branch

```bash
git rev-parse --abbrev-ref HEAD
```

If this isn't a git repo, stop and say so.

If the branch is a base branch — `main`, `master`, `dev`, `develop`, `production`, `staging` — **stop**. There's no ticket in the name and you shouldn't implement on a base branch. Tell the developer and offer `/wt <ticket>` to spin up a proper branch.

## 2. Pull the ticket key out of the name

Branches follow `<type>/<KEY>-<slug>`, e.g. `feat/DEV-74-skip-loc-early-decline`, `fix/DEV-62-om-approval-smaller-line`.

Drop the `<type>/` prefix, then take the leading key:

- **Jira key** — a project key and a number, `[A-Za-z][A-Za-z0-9]+-[0-9]+`: the first two `-`-separated segments (`DEV-74-skip-…` → `DEV-74`). Branches are sometimes lowercased (`feat/dev-74-…`), so upper-case the key before fetching it.
- **Legacy ClickUp id** — branches made before the move to Jira look like `feat/869edetj2-…` (7–11 lowercase alphanumerics, often starting `869` or `1an60`, sometimes with a `CU-` prefix). These tickets were not renumbered, so fetch them from ClickUp (`clickup_get_task`, with description and comments) if that connector is still there. If it isn't, ask for the Jira key or for the ticket text.

If nothing ticket-shaped is there, don't guess from the slug — ask the developer for the Jira key in one line, and if they say there is no ticket, just implement from the slug + whatever they typed as the argument.

## 3. Fetch the issue

Use the Atlassian MCP connector (Jira):

1. The site is `bizcap.atlassian.net` (project `DEV` = "bizcap.tech Dev"). Pass that hostname as `cloudId`, no lookup needed. Only if it's refused, call `getAccessibleAtlassianResources` for the id.
2. `getJiraIssue(cloudId: "bizcap.atlassian.net", issueIdOrKey: "<KEY>", view: "evidence")`. The evidence view includes the comments (up to 20) and the issue links; if the comment total is over 20, page the rest with `listJiraIssueComments`. Read the summary, description, **comments**, acceptance criteria and the issue's parent/epic and linked issues. On 8fig tickets the real requirements often land in the comments, not the description. Follow any linked Confluence page, doc or attachment the ticket relies on. If the issue is a sub-task, read its parent too, for the bigger picture.

If the Atlassian connector isn't connected, say so (the developer adds it as a connector and signs in) and ask them to paste the ticket body rather than stalling.

Restate the ticket in 2–3 sentences so the developer can catch a misread early. That's a checkpoint, not a gate — keep going unless they interrupt. **Do** stop and ask if the ticket is genuinely ambiguous or if it implies a decision only they can make (product behaviour, schema shape, breaking change).

## 4. Check what's already done

The branch may not be fresh — someone may have started, or the dev may have local edits.

```bash
git status --short
git log --oneline <base>..HEAD
```

| Repo | Base branch |
|---|---|
| `app` | `dev` |
| `cbb-app` | `dev` |
| `data-extractors` | `master` |
| `e2e-tests` | `main` |
| `payments` | `master` |

Continue from what's there — don't redo or revert existing work on the branch.

## 5. Implement

1. **Orient first.** Read the repo's `AGENTS.md` / `CLAUDE.md` and the actual code paths the ticket touches. Grep for a nearby example rather than inventing a convention — design-system components, styled-components, `createApi`/`createWorker`/`createRpc`, TypeORM entity conventions, path aliases.
2. **Write the code.** Match the surrounding style. Track multi-step work with the task list so progress is visible.
3. **Write tests** for the change where the repo has a test story for that area.
4. **Run them** — except in `cbb-app`:
   - `app`: `nx test <project>` / `npm run test:affected`
   - `cbb-app`: **don't run any tests** (not `nx test`, `nx affected`, `nx run-many`, `jest` or `npm test`, in the main checkout or any worktree). It locks up the machine. Write the tests, then give the developer the exact command to run, e.g. `nx test <service>`.
   - `data-extractors`: `nx test <project>`
   - `payments`: `npm run test`, `npm run test:e2e`

   Fix until green. If integration tests need a private env, read it from `<workspace>/cbb-app/infra/.env` (`ENV_NAME=`).

## 6. Hand back

Report: the ticket (key + summary), what you changed (files + why), test results (or, for `cbb-app`, the command to run), and anything you deliberately left out.

**Stop there.** Don't commit, push, or open a PR — the developer runs `/commit` when they're happy. Don't touch the Jira issue either: no status transition, no comment, no assignee change.

## Guardrails

- Never implement on a base branch.
- Never `git push --force`, rebase, or rewrite history.
- The ticket is the scope. If you spot adjacent work that needs doing, mention it — don't silently widen the change.
- Report failing tests as failing. Don't call it done when it isn't.
