# ziirofan-skills

Personal [Claude Code](https://docs.claude.com/en/docs/claude-code) skills,
packaged as a plugin.

## Install

```
/plugin marketplace add Ziirofan/skills
/plugin install ziirofan-skills@ziirofan-skills
```

## Skills

- **implement-jira-ticket** — given a Jira ticket, implement it end-to-end into
  one reviewed local commit (no push, no PR).
- **implement-review-push** — implement a Jira ticket, then push the branch and
  open a PR with a synthetic bullet-point body.
- **test-jira-ticket** — verify an already-committed fix meets a ticket's
  acceptance criteria by running the app (the testing counterpart to
  implement-jira-ticket).
- **webapp-testing** — Playwright-based web app testing and automation (E2E, UI,
  forms, visual regression, API mocking, mobile).

## Layout

```
.claude-plugin/
  marketplace.json   # marketplace listing (source: "./" — repo root is the plugin)
  plugin.json        # plugin manifest
skills/
  <name>/SKILL.md    # one directory per skill
```

## Adding a skill

Drop a new `skills/<name>/SKILL.md` (kebab-case dir, YAML frontmatter with
`name` + `description`), commit, push.
Re-run `/plugin` to pull the update.
