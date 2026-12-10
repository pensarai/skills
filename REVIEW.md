# REVIEW.md

How to review a pull request in this repo, for people and for review agents. Claude Code Review, Devin Review and CodeRabbit read this file directly. Codex reaches it through the [Review guidelines](AGENTS.md#review-guidelines) section of `AGENTS.md`.

This file says what to look for and how to report it. The rules themselves live in [`AGENTS.md`](AGENTS.md) and the topic files in [`docs/agents/`](docs/agents/). Hold the change to those rules, and link the rule in a finding instead of restating it here.

## What to report

- **Report only what the change introduces.** A defect in code the PR did not touch is out of scope. The exception is new code that makes an old defect reachable, depends on it, or ignores an existing contract. Then report it against the new line and name the old behavior it exposes.
- **Say how sure you are.** Mark a finding _verified_ when you traced both the defect and the path that triggers it. Mark it _theoretical_ when you did not.
- **Don't repeat the PR discussion.** Skip a finding already raised, fixed or declined in a thread, including resolved threads. Raise it again only with new evidence or when the fix does not cover it.
- **Skip what CI already enforces.** The `zizmor` job fails the build on its own (unpinned actions and images, template injection, persisted credentials, `secrets: inherit` and the other audits it runs). Spend the review on what no check can see: intent, what a skill makes an agent run on a customer's machine, failure paths and missing pieces.
- **No praise and no summary of the diff.**

## Severity

| Level | Meaning                                                                                                                                                                                    |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| P1    | Must fix before merge. The change breaks its own core guarantee, opens a security or authorization hole, loses or corrupts data, crashes on a normal path, or leaks another tenant's data. |
| P2    | A real bug whose trigger is an edge case, a failure path or a race, or whose impact is limited.                                                                                            |
| P3    | A broken repo convention, unclear UX, a missing test for a minor path, or a cleanup.                                                                                                       |

A severity label doesn't change with how likely the code is to run today, and that includes code behind a feature flag.

## Code behind a feature flag

**Review flag-gated code to the same depth as code that ships on.** A PR that adds or changes behavior behind a default-off flag is the only review that code gets. Nobody reviews it again when the flag is turned on, so turning it on should need no further review.

- **Review the flag-on path as if it were live for every user.** Hold it to every check below. "It's behind a flag" or "only internal users have it" never lowers a finding's severity or makes it a follow-up.
- **Check the flag-off path too.** With the flag off, behavior must match the trunk exactly, including the data the code writes. A flag that changes a stored shape or a shared code path changes it for everyone. Check that such a change is additive and still works for data the flag-on path wrote, in case the flag is turned back off.
- **Check the gate itself.** The flag is read in one place, not re-checked in different shapes at each call site, and its default fits what it controls. A gate that only hides an entry point never stands in for a check on the path it guards.
- **Tests cover the flag-on path.** A test suite that only runs the flag's default doesn't test the new behavior. Ask for tests that run with the flag on, and for one that shows the flag-off path is unchanged when the change touches shared code.
- **Flag "before enabling" debt.** A TODO, a "fine for now", a stub or a missing piece the code needs before the flag can go on is a finding. Ask the author to finish it in the PR or to name it in the PR body as a blocker for turning the flag on.
- **Review a flip as a launch.** A PR that changes a flag's default or removes the flag puts every PR that built the gated path in front of all users. Check that those PRs had tests for the flag-on path and that no "before enabling" blockers are still open. Say so in the review if you could not check.

## What to check

This repo is public. Customers install these skills, and an agent that loads one runs its scripts and the commands its `SKILL.md` gives on the customer's machine. Open the topic file for each area the diff touches ([by topic and by path](AGENTS.md#topic-files)) and hold the change to it. The checks below are the ones `zizmor` cannot see.

**Skill scripts and the commands a `SKILL.md` gives** ([skill scripts](docs/agents/skill-scripts.md#skill-scripts--pinned-and-checked-downloads))

- Nothing a script or a `SKILL.md` command downloads is piped to a shell or an interpreter (`curl | bash`, `irm … | iex`).
- A script that downloads at runtime pins the version in the URL and checks the file with `sha256sum -c` (or `shasum -a 256 -c`) before using it, and a mismatch fails closed.
- A changed version and its hash change together, in one commit, and the hash matches the release's published checksums.
- A tool a `SKILL.md` installs from npm names an exact version, with the `# renovate: datasource=npm depName=<pkg>` comment directly above it in the same code block. A bare name, a range, `@latest` or a CLI's own `upgrade` command is a finding.
- A Homebrew install comes from a tap formula that checks each download's SHA-256.

**GitHub Actions** ([GitHub Actions](docs/agents/github-actions.md#github-actions--pinned-to-a-commit-sha))

- Each job lists only the permissions it uses, and each write, `id-token` or non-`contents` grant carries a comment saying what needs it.
- A new third-party action is justified over `gh` or a few lines of shell, and its pinned release has been out for at least 7 days.
- A new `# zizmor: ignore[...]` comment says why the finding is safe. An audit disabled or ignored only to get a check green is a finding.
- The daily scan keeps `redact: true`, because this repo is public.
- `zizmor-action` keeps `version: latest` with no `# renovate:` comment.

**New skills** ([creating a new skill](README.md#creating-a-new-skill))

- A new skill is a folder under `skills/` with a `SKILL.md` whose frontmatter has a `name` (lowercase, hyphens, at most 64 characters) and a `description` (at most 1024 characters) that says what the skill does and when to use it.

## Reporting

One comment per finding, anchored on a line the PR changed:

```markdown
**P1 · verified: <the defect, as one claim>.** <Why it happens, naming the code.> <The trigger, in one sentence.>

Fix: <one line>.
```

When the diff is clean, say so in one line. Don't invent findings.
