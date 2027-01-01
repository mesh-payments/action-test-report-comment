# Threat model: action-test-report-comment

Last reviewed: 2026-12-29, at commit fcfeee2. Releases updated 2027-01-01, for v1.1.1. It describes the intended
boundary, not open weaknesses.

## What it is

A JavaScript GitHub Action. A CI job calls it after its tests. It reads coverage and JUnit files from the runner's
disk, renders a Markdown summary, and creates or updates one "sticky" comment on the pull request. In append mode it
adds a Playwright report link to that comment. It has no server and no storage. Consumers run the committed bundle
`dist/index.js` at a version tag: `v1` moves with every release, `vX.Y.Z` names one release.

The repository is public. Its consumers are other repositories of the organization, directly or through shared
workflows.

## What is exposed

| Entry point | Who can reach it | What guards it |
| --- | --- | --- |
| Action inputs | the author of the calling workflow | the calling repository's review |
| Coverage and JUnit files | the code under test, so any author of a pull request in the calling repository | parsed as data, never executed |
| CI on a pull request here | anyone on GitHub, through a fork | GitHub-hosted runner, read-only token, approval for first-time contributors |
| Release on a push to `master` | whoever may merge | one approval by someone other than the last pusher, a required check, and a second approval by the `release` environment's reviewers before the release job starts |
| Version tags `v*` | anyone with write access here | a tag ruleset: only a deploy key may create, move or delete them. The only such key belongs to the `release` environment, which accepts jobs from `master` only |

## What we protect

- **The code consumers run.** It executes inside their CI jobs, next to their source, their job token and whatever
  the runner can reach. This is the most valuable thing here.
- The job token the action receives. It can write to pull requests, and has whatever else the calling job grants.
- The truth of the comment. Reviewers read it as the result of their tests.

## What is trusted, and what is not

Trusted: the action's inputs, the calling workflow, the runner, GitHub's API, the code on `master`, and the
dependencies the lockfile names.

Not trusted: the contents of the report files, file paths inside them, comments on the pull request, pull requests from
forks, and commit messages.

## What counts as a vulnerability here

1. Changing what a consumer runs without a reviewed merge to `master`: through a tag, the release workflow, `dist/`,
   or a dependency.
2. Content of a report file, a comment or a commit message that runs as code or as a shell command.
3. The token, or a file outside the report, reaching a comment, an output or a log.
4. Using the action to write somewhere other than the calling pull request's own sticky comment.
5. A pull request from a fork that gets a write token, a secret, or a runner of ours.
6. Content that gives someone a comment under the bot's name that they could not post under their own, with a real
   effect on a reader.

## What does not count

- Wrong numbers from someone who can already change the tests in the calling repository. They can make the tests say
  anything.
- A caller that passes a dangerous path, header or note. The caller's workflow is trusted.
- What the calling job's token and runner may do. That belongs to the calling repository and to `gh-workflows`.
- Text from a report file that shows up as formatting in the comment. In every current consumer, whoever writes the report
  can already post with the same token from the same pull request.
- A hostile file that makes this step slow or makes it fail. The job belongs to the author of that file.
