---
name: implement-review-push
description: Use when given a Jira ticket link or key (e.g. PROJ-482, atlassian.net/browse/...) and asked to implement it AND push the branch AND open a pull request — reads the ticket, presents one plan for approval, branches per repo convention, implements, reviews, squashes to one commit, pushes to origin, and opens a PR with a synthetic bullet-point body. The push-and-PR counterpart to implement-jira-ticket (which stops at a local commit).
---

# Implement a Jira Ticket, Review, Push, and Open a PR

## Core principle

One ticket becomes **one reviewed commit** on a correctly-named branch, **pushed to origin**, with **one pull request** opened against the repo's integration branch.
Investigate first, present **ONE** plan, get approval, then run autonomously to the end.
Unlike `implement-jira-ticket`, you **do** push and you **do** open the PR.

## The flow

Run these in order. Steps 1–2 end at a single approval gate; steps 3–7 run autonomously.

1. **Read the ticket.** Extract the issue key from the link (the `PROJ-482` part) and read it with the Atlassian MCP (`getJiraIssue`). Capture the summary, full description, **acceptance criteria**, comments, and any linked issues or design links.
2. **Prepare + present the plan, then STOP.** Investigate the codebase enough to ground the ticket (where it mounts, what exists to reuse, any prerequisite outside this repo). Then present **one** concise plan and wait for approval. The plan states: the branch name, the files you'll touch, the approach, how each acceptance criterion is met, the **PR target branch**, and **any blocker or prerequisite**. Do not branch or edit before approval.
3. **Checkout the branch** per the repo's convention (see Convention detection).
4. **Implement**, committing as you go. Intermediate commits are checkpoints and will be discarded in step 6 — keep them short, don't agonize over them.
5. **Review** the diff with the repo's review skill (`/code-review`, or `kb-review` / `pre-push-reviewer` if present; otherwise self-review against the acceptance criteria). Run the repo's test + lint + build. **Address the findings** before step 6.
6. **Squash to one commit** (see Squashing), then **push** to origin (`git push -u origin <branch>`).
7. **Open the PR** against the integration branch (see PR target). Title < 70 chars. Body follows the PR body recipe below. Report the PR URL.

## PR body recipe

The PR body **is** these four bullet sections, in this order. Every bullet is one line. No pasted diffs, no file trees, no test pseudo-code, no restating the implementation line by line — link the ticket and let the diff speak.

```
<One-line summary of what this does> — <PROJ-KEY link>

**Scope**
- <what the change covers / surface area touched, in a line or two>

**Impact**
- <effect on users or behavior; what improves, what could break, risk level>

**Focus**
- <where the reviewer should look / what to verify>

**Notes**
- <anything else that matters: tests run, deploy notes, follow-ups, migrations — omit the bullet if there is nothing>
```

Worked example (ticket NSKBR-642, stale dashboard lot counts):

```
Fix stale partner-dashboard lot counts after a sale — [NSKBR-642](https://…/browse/NSKBR-642)

**Scope**
- Invalidate the lot cache from the sale webhook and add a `status` dimension to the lot query key (4 files, ~60 lines).

**Impact**
- Dashboard shows live availability immediately after a sale instead of stale-until-TTL.
- Query-key shape change: other lot consumers take one cold refetch on first read post-deploy, then warm — no data loss.

**Focus**
- Confirm no consumer builds the old `["lots", programId]` key outside the factory.

**Notes**
- `npm run test` + lint green. Two-way door, revert-safe. Targets `develop`.
```

**Synthetic means each section is a glance, not a read.** If a section runs past ~3 bullets or any bullet wraps to a paragraph, cut it down.

## Hard rules

These override your defaults. Each exists because the default pulls the other way.

- **ALWAYS squash to exactly one commit before pushing. Non-negotiable.** "Clean conventional commits are fine" does **not** apply — the user asked for one commit. Squash, then push.
- **Push the branch and open the PR. That is the finish line.** Do not stop at a local commit "to be safe" — this skill's whole point is the PR. But do **not** merge the PR; opening it is where you stop.
- **PR body is the four-section bullet recipe.** Not a diff dump, not a wall of prose, not the repo's default "Summary / Test plan" template. Synthetic bullets: Scope, Impact, Focus, Notes.
- **One approval gate only.** Fold every question into the single plan at step 2. After approval, proceed through 3–7 without pausing — stop again only for a genuine newly-discovered blocker, not for confirmation or polish checks.
- **Final commit message is short:** one line, imperative, ≤ ~50 chars, no body. Use a Conventional-Commits type prefix (`feat:`, `fix:`, `chore:`) **only if** the repo uses commitlint/Conventional Commits.
- **Limit code comments.** Comment only to explain a non-obvious *why*; never narrate *what*. No commented-out code, no TODO narration.

## Convention detection (this is a personal skill — detect per repo)

Do not assume; read the repo:

- **Base branch:** check `CONTRIBUTING.md` / repo docs for where feature branches start (`main` vs `develop`), else the default branch. Branch from there.
- **Branch name:** derive the prefix (`feat/`, `fix/`, `chore/`) from the ticket type and the repo's enforced convention (pre-push hook, `CONTRIBUTING.md`, recent `git branch -a`). Slug = short kebab-case of the ticket, **not** the whole summary. Include the Jira key in the branch only if the repo's existing branches do.
- **PR target:** the branch features merge into (`CONTRIBUTING.md` — e.g. feature → `develop`). Not necessarily the base you branched from.
- **Commit style:** if commitlint / Conventional Commits is enforced, match it; otherwise a plain short message.

## Squashing

Non-interactive and reliable (interactive rebase flags are unavailable):

```bash
git reset --soft "$(git merge-base HEAD <base-branch>)"
git commit -m "<short message>"
```

This collapses every commit on the branch into one, keeping all the work staged. Verify with `git log --oneline <base-branch>..HEAD` — it must show exactly one commit. Then `git push -u origin <branch>`.

## Red flags — STOP if you catch yourself about to

| Thought | Correction |
|---|---|
| "Three clean commits are fine, I'll leave them" | No. Squash to one, then push. |
| "I'll paste the diff / a file tree so the PR is thorough" | No. Four bullet sections. The diff is already attached. |
| "The repo's Summary/Test-plan template is the safe default" | No. Use the Scope/Impact/Focus/Notes recipe. |
| "I'll also merge it so it's done" | No. Open the PR and stop. The user merges. |
| "Let me confirm this one thing before continuing" | If it wasn't a blocker in the plan, don't. Proceed. |
| "A scope + a body makes the commit clearer" | Short wins. One imperative line. |
| "I'll just start a branch and investigate as I go" | Investigate first; branch only after plan approval. |
