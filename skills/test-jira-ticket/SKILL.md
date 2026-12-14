---
name: test-jira-ticket
description: Use when given a Jira ticket link or key and asked to test, verify, QA, or recette it — confirming an already-committed fix meets the ticket's acceptance criteria by running the app. This is the testing counterpart to implement-jira-ticket (which writes the fix); use that one to implement, this one to verify.
---

# Test a Jira Ticket

## Core principle

**Testing a ticket means proving each acceptance criterion holds in the _running
app_** — not reading the diff and reasoning the fix looks correct.
A code trace, a green `tsc`/`lint`/unit run, and "the id is now unique in the
source" are **supplements**, never the verification itself.

Acceptance criteria come from the ticket.
When the ticket has none — the normal case for bugs — you **deduce** them from
the description and comments and **get the user to confirm them before
testing**.

## The flow

Run in order.
Step 3 ends at a confirmation gate; everything else runs through.

1. **Read the ticket.** Extract the key from the URL (the `PROJ-123` part) and
   read it with the Atlassian MCP (`getJiraIssue`, include `comment` in fields).
   Capture the summary, description, any **acceptance criteria**, and —
   critically — **the comments**.
   For bugs the real test scope (which pages/URLs) and the caveats that decide
   pass/fail live in the comment thread, not the description.
2. **Locate the change on `develop`.** `git log develop --grep="<KEY>"
   --oneline`.
   - **Found** → that commit is what you test.
     `git show`/`git diff` it to see which pages and components it touches —
     that is your test surface.
   - **Not on `develop`** → say so and resolve which ref actually carries the
     fix (an unmerged feature branch?
     not built yet?) with the user.
     Do **not** silently test whatever happens to be checked out.
3. **Establish acceptance criteria — then STOP if you had to deduce them.**
   - Ticket has explicit criteria → use them as written.
   - No formal criteria (typical bug) → write concrete, checkable criteria from
     the description + comments:
     the exact pages to check, the exact condition per page, and any caveat that
     flips a pass/fail.
     **Present these to the user and wait for confirmation before testing.**
     This is the one approval gate.
4. **Test by running the app.** Launch it with the `run` / `verify` skills.
   For each criterion, exercise it on the relevant page(s) and record
   **pass/fail with the evidence you observed** (the DOM you inspected, the
   value you saw, the interaction you performed).
   If a criterion genuinely cannot be exercised, mark it **blocked** and say why
   — do not substitute a code trace and call it a pass.
5. **Report a per-criterion verdict.** One line per criterion:
   ✅ / ❌ / ⬜ blocked, each with its evidence.
   State the ref you tested and anything you could not reach.

## Hard rules

These override your defaults.
Each exists because the default pulls the other way (see the baseline failures
these come from).

- **You MUST run the app to verify.** Tracing the source and reasoning that the
  fix is correct is NOT testing, no matter how confident the trace.
  "Needs live Algolia/Contentful/PIM", "too heavy to stand up", "I'll just read
  the code" → stand up what you need and run it.
  If you truly cannot, **STOP and report the criterion as blocked** — never
  relabel static review as a pass.
- **Static checks don't count as the test.** `tsc`, `eslint`, and the unit suite
  are a supplement.
  Passing them while the app is never launched is a non-answer.
- **Confirm deduced criteria before testing.** When the ticket has no formal
  acceptance criteria, infer them, then STOP and get the user to confirm.
  Do not invent criteria and proceed silently.
- **Test the ref that carries the fix.** Find it via `git log --grep` on
  `develop`; never assume the current checkout is the right thing to test.
- **Report pass/fail per criterion with evidence.** No blanket "looks good" or
  "the fix resolves the ticket."

## Why the comments decide the verdict (worked example)

PROJ-123 ("duplicate ids") has no acceptance-criteria field — just screenshots
and "correct the errors".
The real criteria are only reconstructable from the thread:

- The **scope** (which URLs to check) is listed in a QA comment, not the
  description.
- A dev noted that on **`develop` every form mounts on the page at once**, so
  duplicate form ids appear there but **cannot occur in production** (one form
  per page).
  A naive "load the page on develop, count duplicate ids → KO" verdict is
  therefore **wrong for the form ids** — and the QA tester filed it KO three
  times while the devs kept rejecting it.
- The **latest** comment is the actual current state (forms OK; a `3d_view` /
  `heroBar` / `mask` regression remains).

Read like this, the criteria are environment-sensitive and non-obvious — which
is exactly why step 3 makes you confirm them with the user before you spend time
testing the wrong thing.

## Red flags — STOP if you catch yourself about to

| Thought | Correction |
|---|---|
| "Running the live app needs backends — too heavy, I'll verify statically" | That is not testing. Stand up the app, or report the criterion **blocked**. Don't pass it on a code trace. |
| "The source clearly makes each id unique, so it's verified" | Reasoning ≠ observing. Verify it in the rendered app. |
| "tsc + lint + unit tests pass, so the ticket passes" | Those supplement runtime verification; they don't replace exercising the criteria in the app. |
| "No acceptance criteria — I'll infer them and just proceed" | Infer, then STOP and confirm with the user before testing. |
| "The branch is already checked out, I'll test this" | Find the ticket's commit on `develop` first; confirm you're testing the right ref. |
| "The comment thread is long, the description is enough" | For bugs the real scope and the pass/fail caveats live in the comments. Read them. |
