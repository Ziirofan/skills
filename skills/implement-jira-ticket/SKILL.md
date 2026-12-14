---
name: implement-jira-ticket
description: Use when given a Jira ticket link or key (e.g. PROJ-482, atlassian.net/browse/...) and asked to implement it end-to-end — reads the ticket, presents one plan for approval, branches per repo convention, implements, reviews, and squashes to a single short-message commit left locally (no push, no PR).
---

# Implement a Jira Ticket End-to-End

## Core principle

One ticket becomes **one reviewed commit** on a correctly-named branch, left **locally**.
Investigate first, present **ONE** plan, get approval, then run autonomously to the end.
You stop at a local squashed commit — you do **not** push and do **not** open a PR.

## The flow

Run these in order. Steps 1–2 end at a single approval gate; steps 3–6 run autonomously.

1. **Read the ticket.** Extract the issue key from the link (the `PROJ-482` part) and read it with the Atlassian MCP (`getJiraIssue`). Capture the summary, full description, **acceptance criteria**, comments, and any linked issues or design links.
2. **Prepare + present the plan, then STOP.** Investigate the codebase enough to ground the ticket (where it mounts, what exists to reuse, any prerequisite outside this repo). Then present **one** concise plan and wait for approval. The plan states: the branch name, the files you'll touch, the approach, how each acceptance criterion is met, and **any blocker or prerequisite** (e.g. a CMS field that must exist first). Do not branch or edit before approval.
3. **Checkout the branch** per the repo's convention (see Convention detection).
4. **Implement**, committing as you go. Intermediate commits are checkpoints and will be discarded in step 6 — keep them short, don't agonize over them.
5. **Review** the diff with the repo's review skill (`/code-review`, or `kb-review` / `pre-push-reviewer` if present; otherwise self-review against the acceptance criteria). Run the repo's test + lint + build. **Address the findings** before step 6.
6. **Squash to one commit** (see Squashing). Leave it on the branch. Stop. Report what's done and the final commit message — do not push or PR.

## Hard rules

These override your defaults. Each exists because the default pulls the other way.

- **ALWAYS squash to exactly one commit (step 6). Non-negotiable.** "Clean conventional commits are fine" / "history rewrite is the maintainer's call" does **not** apply here — the user asked for one commit. Squashing is the final REQUIRED step, not an optional nicety.
- **STOP at the local squashed commit. Never push, never open a PR.** No `git push`, no `gh pr create`, no branch upstream. The user integrates it themselves.
- **One approval gate only.** Fold every question into the single plan at step 2. After approval, proceed through 3–6 without pausing — stop again only for a genuine newly-discovered blocker, not for confirmation or polish checks.
- **Final commit message is short:** one line, imperative, ≤ ~50 chars, no body. Use a Conventional-Commits type prefix (`feat:`, `fix:`, `chore:`) **only if** the repo uses commitlint/Conventional Commits. Drop scopes and detail — short wins.
- **Limit code comments.** Comment only to explain a non-obvious *why*; never narrate *what*. Prefer clear names over comments. No commented-out code, no TODO narration.

## Convention detection (this is a personal skill — detect per repo)

Do not assume; read the repo:

- **Base branch:** check `CONTRIBUTING.md` / repo docs for where feature branches start (`main` vs `develop`), else the default branch. Branch from there.
- **Branch name:** derive the prefix (`feat/`, `fix/`, `chore/`) from the ticket type and the repo's enforced convention (pre-push hook, `CONTRIBUTING.md`, recent `git branch -a`). Slug = short kebab-case of the ticket, **not** the whole summary. Include the Jira key in the branch only if the repo's existing branches do.
- **Commit style:** if commitlint / Conventional Commits is enforced, match it; otherwise a plain short message.

## Squashing

Non-interactive and reliable (interactive rebase flags are unavailable):

```bash
git reset --soft "$(git merge-base HEAD <base-branch>)"
git commit -m "<short message>"
```

This collapses every commit on the branch into one, keeping all the work staged. Verify with `git log --oneline <base-branch>..HEAD` — it must show exactly one commit.

## Red flags — STOP if you catch yourself about to

| Thought | Correction |
|---|---|
| "Three clean commits are fine, I'll leave them" | No. Squash to one. It's required. |
| "I'll push so it's backed up / open a draft PR" | No. Stop at the local commit. The user pushes. |
| "Let me confirm this one thing before continuing" | If it wasn't a blocker in the plan, don't. Proceed. |
| "A scope + a body makes the commit clearer" | Short wins. One imperative line. |
| "A comment here explains the logic" | Only if it's a non-obvious *why*. Otherwise delete it. |
| "I'll just start a branch and investigate as I go" | Investigate first; branch only after plan approval. |
