# AGENTS.md

**This is the root instruction file for every coding agent working in this repo.** `CLAUDE.md` is a symlink to it, so Claude Code, Cursor, Codex and anything else that looks for one name or the other all load the same rules. Rules for one area or one kind of change live in `docs/agents/`, listed under [Topic files](#topic-files). Add a rule once, in the file for its topic; never copy it into a second file.

## Repo contract

The facts shared skills and agents read to work in this repo.

| Key        | Value |
| ---------- | ----- |
| Trunk      | `main` |
| Bootstrap  | None. |
| Validation | `git diff --check` is clean, `zizmor --pedantic --offline .` reports no findings, and `actionlint` and `scripts/shellcheck.sh` pass (CI's `actionlint` job; [GitHub Actions](docs/agents/github-actions.md#github-actions--pinned-to-a-commit-sha)) |
| Format     | None; there is no formatter. |
| Review     | [`REVIEW.md`](REVIEW.md): what reviewers and review agents check and how they report it |

## Non-negotiables

The rules that keep getting re-decided, and where the detail lives. Each is enforced by lint or by a documented contract — read the linked section before working in that area.

| | |
| --- | --- |
| **Actions pinned to a SHA, images to a digest, jobs least-privilege**; `zizmor` enforces it | [GitHub Actions](docs/agents/github-actions.md#github-actions--pinned-to-a-commit-sha) |
| **Skill scripts download only pinned, checksum-checked files; no `curl \| bash`**: customers run them on their own machines | [Skill scripts](docs/agents/skill-scripts.md#skill-scripts--pinned-and-checked-downloads) |

## Review guidelines

When you review a pull request in this repo, or are asked to, follow [`REVIEW.md`](REVIEW.md): what to report, the P1–P3 severities, how to review code behind a feature flag, and the comment format. It applies to every reviewer, Codex included.

## Topic files

Rules that apply to one area or one kind of change live in `docs/agents/<topic>.md`, one file per topic, and each file opens with a line saying when it applies. **Before you change an area, open its topic file and follow it.** Nothing loads these files for you: agent tools read instruction files differently and there is no standard (Codex reads only the `AGENTS.md` files on its path, and Claude Code and Cursor each have their own rule systems), so this index is how you find them. The non-negotiables above stay in this file so they are always loaded; the topic file holds the detail. Look a change up by topic or by the paths it touches, and open every file that matches.

**By topic**

| Topic | File |
| ----- | ---- |
| GitHub Actions | [`github-actions.md`](docs/agents/github-actions.md) |
| Skill scripts | [`skill-scripts.md`](docs/agents/skill-scripts.md) |

**By path**

| Changing | Open |
| -------- | ---- |
| `.github/` | [`github-actions.md`](docs/agents/github-actions.md) |
| A script or `SKILL.md` under `skills/` | [`skill-scripts.md`](docs/agents/skill-scripts.md) |
