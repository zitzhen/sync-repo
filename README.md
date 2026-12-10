# sync-repo

GitHub Actions workflow for syncing every public repository in the `zitzhen`
GitHub organization to same-name repositories on Gitee and GitLab. The workflow
runs three times a week, at 00:00 UTC on Monday, Wednesday, and Saturday.

## Required setup

Create the same repositories under these organizations or groups before the
workflow runs:

- GitHub source organization: `zitzhen`
- Gitee target organization: `zitzhen`
- GitLab target group: `zitzhen`

Configure these repository secrets in this repository:

- `GITEE_USERNAME`: Gitee username used for HTTPS pushes
- `GITEE_TOKEN`: Gitee personal access token or password/token with push access
- `GITLAB_USERNAME`: GitLab username used for HTTPS pushes
- `GITLAB_TOKEN`: GitLab personal access token with push access

Optional configuration:

- Repository secret `GH_PUBLIC_REPO_TOKEN`: GitHub token used to list source
  repositories. If omitted, the workflow uses the built-in `GITHUB_TOKEN`.
- Repository variable `GITLAB_HOST`: GitLab host, defaults to `gitlab.com`.

## Schedule

The workflow runs at **00:00 UTC every Monday, Wednesday, and Saturday**
(`cron: "0 0 * * 1,3,6"`) and can also be started manually from the GitHub
Actions page.

## Configuration lists

Two comma-separated lists at the top of `.github/workflows/sync-public-repos.yml`
control which repositories are synced where:

- `SKIP_REPOS`: repositories excluded from **all** targets (matrix job is not
  created at all). Default: `sync-repo,.github`.
- `GITEE_SKIP_REPOS`: repositories excluded from **Gitee only**; GitLab still
  syncs them. Default: `BlockIDE` (its ~1.4 GiB history made the Gitee mirror
  clone stall for over an hour).

Empty repositories are detected automatically and excluded from the matrix
(`EMPTY_PROBE_TIMEOUT`, default 60s, bounds the per-repo probe).

## Notes

- The workflow syncs branches and tags only. GitHub pull request refs such as
  `refs/pull/*` are intentionally not pushed because target platforms may reject
  hidden refs.
- GitLab synchronization fetches all Git LFS objects from GitHub and uploads
  them to GitLab before pushing branches and tags. Git LFS must be enabled for
  target projects, and the GitLab token must have permission to upload LFS
  objects.
- Archived GitHub repositories are skipped.
- Empty GitHub repositories (no branches and no tags) are skipped during the
  scan. The check uses `git ls-remote --heads --tags --exit-code` on each
  repository, not the GitHub API `size` field — `size` is reported in KB and is
  `0` for some repositories that do have commits, while real empty repositories
  return no refs at all. Probe failures (timeout, network, auth) count as
  non-empty, so a transient error can never silently drop a repository.
- Transient failures are retried automatically. Rate limiting (HTTP 429),
  server errors (5xx), and network interruptions are retried up to 3 times with
  exponential backoff and randomized jitter (roughly 30–60s, then 60–120s).
  Permanent errors — bad credentials, a missing target repository, a target
  quota being exceeded, or a rejected pre-receive hook — fail immediately
  without retrying.
- This repository is skipped by default through `SKIP_REPOS: sync-repo` in
  `.github/workflows/sync-public-repos.yml`.
- Target repositories must already exist. If a target repository is missing,
  that repository sync will fail so the error is visible in Actions.
- Gitee credentials are only required for repositories that are not listed in
  `GITEE_SKIP_REPOS`.
