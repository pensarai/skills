# GitHub Actions

**When this applies:** changing anything under `.github/` — workflows, reusable workflows, or composite actions.

## GitHub Actions — pinned to a commit SHA

A tag such as `@v4` can be repointed by whoever controls the action's repository, and the next run then executes their code with the job's token and secrets. So nothing a workflow runs is referenced by a movable name. The `zizmor` job in `.github/workflows/ci.yml` enforces this on every PR.

- **Actions are pinned to a full commit SHA with the full version in a comment**: `uses: owner/repo@<40-character SHA> # v4.2.2`. This includes GitHub's own `actions/*`. The comment must be the release the SHA belongs to (`# v4` is rejected); upgrade tooling and the advisory check read the version from it.
- **Container images** (`container:`, `services.*.image`, `docker://`) carry a digest: `name:tag@sha256:<digest>`.
- **Find the SHA from the release tag**: `gh api repos/<owner>/<repo>/git/ref/tags/<tag> --jq .object`. When `.type` is `tag`, follow it with `gh api repos/<owner>/<repo>/git/tags/<sha> --jq .object.sha`. Pin a release that has been out for at least 7 days.
- **Reach for `gh` or a few lines of shell before adding a third-party action.** Every action is code that runs with the job's token.
- **Check locally** with `zizmor --pedantic --strict-collection .` (`brew install zizmor`). Set `GH_TOKEN` to include the checks that need the GitHub API.
- **Permissions start empty.** Every workflow sets `permissions: {}`, and each job (or reusable-workflow call) lists only what it uses. Each write, `id-token` or non-`contents` grant carries a comment saying what needs it: `pull-requests: write # comments the preview URL`.
- **Expressions never go inside a script.** Pass `${{ … }}` values to `run:` steps through `env:` and quote them (`"$BRANCH"`); in `github-script`, read from `context`. Default variables like `$GITHUB_EVENT_NAME` and `$GITHUB_SHA` are already in the environment.
- **Checkouts set `persist-credentials: false`** unless a later step runs git against the remote. Prefer `gh api` for tags and refs, which needs no saved credential.
- **Reusable-workflow calls pass named secrets, never `secrets: inherit`.** The callee declares them under `on.workflow_call.secrets`.
- **In-repo actions and workflows use the self-repository form**, `uses: $/.github/workflows/lint.yml`, not `./`.
- **CI workflows set a `concurrency` group** that cancels superseded PR runs. Event handlers that must not cancel each other are listed under `concurrency-limits.ignore` with the reason.
- **PRs run zizmor offline; the online audits run every morning.** A new advisory on a pinned action must not turn every PR red, so `ci.yml` sets `online-audits: false`. `security-scan.yml` runs zizmor with its online audits (known-vulnerable actions, impostor commits, version comments that do not match their SHA) from the pinned release binary, in the daily scan (`security-daily.yml`), where a finding fails the run. This repo is public, so its copy sets `redact: true`: the logs and summary show only pass or fail and counts, and no findings artifact is kept. A flagged action is fixed by opening its update from Renovate's dependency dashboard.
- **No comment on a version an action pins for you.** `zizmor-action` installs only the zizmor versions its commit bundles a hash lock for, so its `version:` is `latest`, which resolves to that bundled lock, and zizmor moves with the action SHA. A `# renovate:` comment there would propose a zizmor release the pinned action cannot install.
- **Workflows are linted for correctness** by the `actionlint` job in `ci.yml`: actionlint on every workflow, including shellcheck at warning severity on the scripts in `run:` steps. Run it locally with `SHELLCHECK_OPTS=--severity=warning actionlint`, at the actionlint and shellcheck versions pinned there. actionlint's config is `.github/actionlint.yaml`; it ignores only GitHub syntax actionlint does not know yet: the self-repository `uses: $/…` form, exempted call by call with its exact target so a typo in one still fails. A new `$/` call adds its own entry there.
- **Never disable an audit or add an ignore to get a check green.** Each inline `# zizmor: ignore[...]` comment says why the finding is safe. A new one needs the same, and a review. Otherwise fix the finding, or ask.
