---
name: wt
description: Create a git worktree for a Jira ticket without having to invent the branch name. Fetches the issue, derives a conventional branch name from its key + summary (e.g. `feat/DEV-74-skip-loc-early-decline`), and runs the local `wt` CLI to create the worktree and open it in a new VS Code window. Use when the developer types `/wt`, pastes a Jira key (DEV-74) or issue URL and says "worktree this", "start working on this ticket", "make me a worktree for this", "checkout this ticket", "wt this ticket", or any request to spin up a fresh worktree/branch for a ticket. Also handles teardown ("remove that worktree", "wt_delete").
argument-hint: "[jira-key-or-url] [repo]  — both optional; the skill asks for what it needs"
effort: low
---

# /wt — Jira ticket → named worktree

The developer has a `wt` shell function (defined in `~/.zsh/worktree.zsh`) that does all the mechanical work: creates the worktree under `<repo>-worktrees/<branch>`, copies `.env` + `infra/` config, symlinks `node_modules`, and opens a new VS Code window. The one thing it can't do is **think of the branch name**.

That is this skill's whole job: turn a Jira ticket into a good branch name, then hand off to `wt`.

Keep it fast. This is a 30-second operation, not a workflow. One confirmation, then go.

## Workflow

### 1. Get the ticket

Take the key from the argument if given: `DEV-74`, `dev-74`, or a URL like `https://bizcap.atlassian.net/browse/DEV-74` (the last path segment; for a board URL with `?selectedIssue=DEV-74`, take that parameter). Upper-case it. If nothing was given, ask: *"Paste the Jira key or URL."*

Fetch it lean — the summary is what matters:

```
getJiraIssue(cloudId: "bizcap.atlassian.net", issueIdOrKey: "<KEY>")
```

Read the summary and the issue type (Bug vs Task/Story), and skim the description if the type alone doesn't tell a feature from a bug. If the Atlassian connector isn't connected, don't stall — ask the developer for the ticket title in one line and carry on.

A legacy ClickUp id (`869cf1vc4`, `1an60…`) still works: fetch it with `clickup_get_task` if that connector is there, and keep the id as it is in the branch name.

### 2. Pick the target repo

`wt` must run **inside** the repo it's creating a worktree for — it resolves paths from `git rev-parse --show-toplevel`.

- If the current directory is inside a git repo, use it.
- Otherwise infer from the ticket (which service/area does it touch?) and check against the repos under `~/Desktop/dev/8fig/` — `app`, `cbb-app`, `data-extractors`, `payments`.
- If it's genuinely ambiguous, ask. Don't guess between two plausible repos.

Never run `wt` from inside an existing worktree — always from the main repo checkout.

### 3. Derive the branch name

Format, matching the repos' existing convention:

```
<type>/<KEY>-<slug>
```

- **type** — `feat` for new functionality, `fix` for a bug, `chore` for refactors/maintenance/cleanup.
- **KEY** — the Jira key in upper case, as Jira shows it (`DEV-74`). Jira's GitHub integration links a branch to the issue by this key, so keep it intact.
- **slug** — 2–5 words from the ticket summary: lowercase, hyphenated, no filler words.

**Example 1:**
Input: `DEV-74` (Task) — "Embedded LOC: skip the early decline when bank revenue is $10k/month or more"
Output: `feat/DEV-74-skip-loc-early-decline`

**Example 2:**
Input: `DEV-123` (Bug) — "OPT stuck in preProcess when reconciliation webhook is late"
Output: `fix/DEV-123-opt-stuck-preprocess`

Before running, check for collisions in the target repo:

```bash
git -C <repo> branch -a | grep -iE '(^|[/ ])<KEY>(-|$)'
git -C <repo> worktree list
```

Match the key exactly: `DEV-74` must not match `DEV-740`. Also note that some repos (`cbb-app` among them) still have branches from an **earlier Jira** whose keys were `DEV-1175`, `DEV-291`… If a branch with this key turns up, check its last commit date (`git log -1 --format=%cd <branch>`) before treating it as this ticket's — an old one is a different ticket, so pick a new branch name and say why.

If a branch already exists for this ticket, say so and offer to reuse it — `wt` will happily create a worktree on an existing branch. If a **worktree** already exists at that path, `wt` fails; point the developer at the existing one instead of forcing it.

### 4. Confirm, then run

Show the branch name in one line and get a yes. Skip this gate if the developer already supplied the branch name or told you to just do it.

```bash
cd <repo> && wt <branch-name>
```

`wt` is a zsh function and is normally already loaded. If the shell reports `command not found`, source it first:

```bash
cd <repo> && source ~/.zsh/worktree.zsh && wt <branch-name>
```

Report back what it printed — the worktree path, which config files were copied, and whether `node_modules` was symlinked. A new VS Code window opens on the worktree; the developer continues there. Your shell stays in the main repo by design.

That's the end of the skill. Do **not** start implementing the ticket — the new window is where that happens (`/dev-task` there if they want the full workflow).

## Teardown

To remove a worktree the same CLI created:

```bash
wt_delete <branch-name>
```

It removes the worktree, deletes the local branch, and cleans up the symlinked `node_modules`. Run it from the main repo (it also works from inside the worktree — it walks up on its own). Because it deletes a branch, confirm with the developer first and check the work is pushed or merged.

## Things to know

**Slashes in the branch name nest the folder.** `feat/DEV-74-foo` lands at `<repo>-worktrees/feat/DEV-74-foo`. Git creates the intermediate directory and everything works, including `wt_delete` — an empty `feat/` folder may be left behind, which is harmless.

**`wt` refuses `master`, `main`, and `develop`** on purpose: a branch can only be checked out in one worktree at a time, and those must stay in the main repo. Never try to work around this.

**The `.env` and `node_modules` handling is `wt`'s job, not yours.** Don't copy files or run installs by hand after it succeeds — it already did what it needed to.

## Quick reference

| Situation | Command |
| --------- | ------- |
| Fetch the ticket | `getJiraIssue(cloudId: "bizcap.atlassian.net", issueIdOrKey: "<KEY>")` |
| Check for an existing branch | `git -C <repo> branch -a \| grep -iE '(^\|[/ ])<KEY>(-\|$)'` |
| Check for an existing worktree | `git -C <repo> worktree list` |
| Create the worktree | `cd <repo> && wt <type>/<KEY>-<slug>` |
| If `wt` isn't loaded | `source ~/.zsh/worktree.zsh` first |
| Tear it down | `wt_delete <branch-name>` |
