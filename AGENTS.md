# Project instructions

## Agent skills

### Issue tracker

Use `gh` for [issues and specs](https://github.com/ruslandoga/testtwo/issues). When a skill asks you to publish a ticket, create an issue. To fetch a ticket, read the issue and its comments.

Run commands in your clone. Before filing the first issue in a session, run `gh repo view --json nameWithOwner`. Check that it returns `ruslandoga/testtwo`. Forks can point to an upstream repository. If the target differs, stop and confirm it with the user. Never file this project’s issues in `mattpocock/skills`.

#### Work with issues

Replace the example issue numbers and text with values for your task. Run only the command you need.

```sh
gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'
gh issue view 12 --json number,title,body,labels,comments
gh issue create --title "Describe the change" --body-file - <<'EOF'
Explain the problem.
Describe how to check the result.
EOF
gh issue edit 12 --remove-label needs-triage --add-label needs-info
gh issue comment 12 --body "Which command failed?"
```

Use `--label` and `--state` to filter the list. See the Triage labels section. To close an issue, explain the decision in a separate comment first, then run `gh issue close 12`. On a closed issue, `gh issue close --comment` can silently drop the comment.

#### Link related work

In these examples, issue 10 is the parent, issue 12 is its child and issue 11 blocks the child. With `gh` 2.94 or later, use `--parent 10` and `--blocked-by 11` when creating a child. For existing issues, run the relevant command.

```sh
gh issue edit 10 --add-sub-issue 12
gh issue edit 12 --add-blocked-by 11
```

With an older CLI, use the numeric database IDs from the API.

```sh
child_id=$(gh api repos/{owner}/{repo}/issues/12 --jq .id)
gh api --method POST repos/{owner}/{repo}/issues/10/sub_issues -F sub_issue_id="$child_id"
blocker_id=$(gh api repos/{owner}/{repo}/issues/11 --jq .id)
gh api --method POST repos/{owner}/{repo}/issues/12/dependencies/blocked_by -F issue_id="$blocker_id"
```

Count open blockers with `gh api repos/{owner}/{repo}/issues/12 --jq .issue_dependencies_summary.blocked_by`. Start work when the count reaches zero. If GitHub lacks these features, put `Part of #10` and `Blocked by: #11` at the top of the child’s body as needed. Check each listed blocker before starting.

#### Pull requests as a triage surface

**PRs as a request surface: no.**

If this changes to `yes`, use the same labels and states for external pull requests. A number can refer to either kind of work. Try `gh pr view 12` first, then `gh issue view 12` if needed.

```sh
gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'
gh pr view 12
gh pr view 12 --comments
gh pr diff 12
```

Use `gh pr comment`, `gh pr edit` and `gh pr close` for comments, labels and closure.

#### Wayfinding

For `/wayfinder`, create a map issue with the `wayfinder:map` label and sections for Notes, Decisions so far and Fog. Add each ticket as a sub-issue. Choose a label for its type from `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling` and `wayfinder:task`. Create any missing Wayfinder labels when first needed.

Take the first open, unassigned child in map order with no open blockers.

```sh
gh api --paginate repos/{owner}/{repo}/issues/10/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'
```

If sub-issues are unavailable, keep a task list in the map and use the same rules with the text links above. Claim the ticket as your first write with `gh issue edit 12 --add-assignee @me`. Post the answer in a comment, close the ticket and add a summary and link under **Decisions so far** in the map.

### Triage labels

When a skill names a triage role, apply the matching GitHub label.

| Skill role | GitHub label | Meaning |
| --- | --- | --- |
| `needs-triage` | `needs-triage` | A maintainer needs to review the issue. |
| `needs-info` | `needs-info` | The reporter needs to provide more information. |
| `ready-for-agent` | `ready-for-agent` | An agent can implement the issue without further guidance. |
| `ready-for-human` | `ready-for-human` | A person needs to implement the change. |
| `wontfix` | `wontfix` | The team has decided against the change. |

If a label changes, update the GitHub label column.

### Domain docs

This repository has one domain context.

Before exploring the code, read `GLOSSARY.md` at the repository root and any architecture decision records (ADRs) in `docs/adr/` that apply to your task. If either is missing, continue silently. Let `/domain-modeling` create these files when the team agrees on a term or makes a decision.

Use the glossary’s terms in issues, proposals, hypotheses and test names. Avoid synonyms the glossary rules out. If a term is missing, check whether an existing term fits. Flag real gaps for `/domain-modeling`.

If a proposal conflicts with an ADR, cite the record and explain why the team should revisit the decision.

## Use Matt Pocock’s skills in Codex

Open a terminal in your clone. You need the Codex CLI and GitHub CLI (`gh`). Run `gh auth status` and sign in with `gh auth login` if needed.

If you haven’t installed [Matt Pocock’s plugin](https://github.com/mattpocock/skills), run these commands once.

```sh
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

Start a new Codex session with `codex`. These commands install the current release. These project settings follow version 1.3.2 and are ready to use. Skip the setup skill.

Track work in [GitHub Issues](https://github.com/ruslandoga/testtwo/issues).
