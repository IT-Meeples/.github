# IT-Meeples `.github`

Organisation defaults for every IT-Meeples repository that has no file of its own:

- `.github/ISSUE_TEMPLATE/`: issue forms for Epic, Feature, Task, Bug and ADR question. GitHub finds them
  only in this folder; the pull request template may stay at the top level.
  The forms are in German because issues are; the pull request template stays in English.
- `pull_request_template.md`: the pull request template.

GitHub uses these files only from a public repository named exactly `.github`. A repository with its own
`.github/ISSUE_TEMPLATE` folder ignores all issue forms of this repository.

The rules behind the forms are in the GitHub workflow of the root repository
(`docs/team/github_workflow.md`, sections 2 and 4). Change them by pull request.
