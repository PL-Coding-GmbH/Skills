---
name: review
description: Review a diff with custom reviewer agents (bug, simplicity, and security when needed), validate every finding independently, and report only provable blockers and major issues, either locally or as inline comments on a GitHub pull request.
argument-hint: "[<PR number or URL>] [--comment]"
disable-model-invocation: true
---

# Review

Review one change and report only **provable BLOCKER and MAJOR findings**. No opinions, no style, no nits. An empty report is a good result.

**Never ask the user anything.** This skill also runs headless in CI, where nobody can answer. When something is missing or ambiguous, use the default given here. When there is no sensible default, stop with a one-line message that says what's missing.

Don't change any code. This skill only reports.

**Run each shell command as its own Bash call**, without `&&`, `;` or `|` chains, `$(...)` or shell variables. Copy values such as the temp folder path from the previous output instead. In CI only single commands from an allowlist are permitted, so a chained command is denied. The local `diff_command` below is the one exception.

## Agents

| Agent | Runs | Job |
|---|---|---|
| `skip-checker` | always | Can review be skipped? Is the diff security-relevant? |
| `bug-reviewer` | unless skipped | Provable logic bugs |
| `simplicity-reviewer` | unless skipped | YAGNI per unit (class, its abstractions, helpers and call sites): unneeded abstractions, just-in-case code, premature optimization, big code for rare edge cases, spec decisions whose code cost outweighs their gain |
| `security-reviewer` | only when `security_relevant` | Security, behavior deviation, missing coverage of spec'd behavior |
| `issue-validator` | once per finding | Independent check; drops anything it can't confirm |

If one of these agents is missing, stop with a message naming it.

## 1. Resolve the target

Parse `$ARGUMENTS`:

- A number, `#<number>` or a GitHub PR URL → **PR mode** for that pull request.
- `--comment` → post the result to the pull request. With no PR given, use the PR of the current branch (`gh pr view --json number`). If there is none, fall back to a local report and say so in its first line.
- Nothing → **local mode**.
- Anything else → stop: `Unknown argument: <arg>. Usage: /review [<PR number or URL>] [--comment]`.

Make a temp folder with `mktemp -d` and keep every intermediate file there.

### Local mode

- `repo_root` = `git rev-parse --show-toplevel`.
- Base branch: `git symbolic-ref --short refs/remotes/origin/HEAD` without the `origin/` prefix. If that fails, the first of `main` and `master` that exists.
- `base` = `git merge-base HEAD <base branch>` (prefer `origin/<base branch>` when it exists).
- The review covers committed **and** uncommitted work, including untracked files:
  - `diff_command` = `cd <repo_root> && git diff <base>; git ls-files --others --exclude-standard -z | xargs -0 -I{} git diff --no-index /dev/null {}`
  - `changed_files` = `git diff --name-only <base>` plus `git ls-files --others --exclude-standard`.

### PR mode

- `gh pr view <pr> --json number,url,headRefOid,baseRefName,state`. If `gh` fails (not installed, not authenticated, no access), stop and quote its error.
- `diff_command` = `gh pr diff <number>` (run from the current repository folder).
- `changed_files` = `gh pr diff <number> --name-only`.
- `repo_root`: if `git rev-parse HEAD` equals `headRefOid`, the current checkout. Otherwise fetch the head and use a detached worktree, so reviewers read the PR's code and not whatever is checked out (in CI this is usually a merge commit):
  ```
  git fetch origin pull/<number>/head
  git worktree add --detach <temp>/pr-head <headRefOid>
  ```
  Remove that worktree at the end, also when the run fails (`git worktree remove --force <temp>/pr-head`).

If `changed_files` is empty, report `Nothing to review.` and stop.

## 2. Skip check

Run `skip-checker` with `diff_command`, `changed_files` and `repo_root`. Parse its JSON line. If it isn't valid JSON, treat it as `{"skip": false, "security_relevant": true}`. A missing `security_relevant` counts as `true`.

If `skip` is true, the result is `SKIPPED — <reason>`. Go to step 6.

## 3. Context

- `discovered_files`: the project rules and the change's own spec documents, as absolute paths:
  - `CLAUDE.md` and `AGENTS.md` at `repo_root` and in the folders of changed files, when present.
  - Spec documents for this change: files under `openspec/changes/<change>/` when the branch name or the changed files name a change, `specs/<feature>/`, `contracts/`. Include only those that exist. Don't search further than that.
- `diff_summary`: run `diff_command` yourself and write 5–10 factual lines on what changed (which modules, which types and functions are new or changed). No judgment.

## 4. Review

Start the reviewers **in parallel, in one message**:

- `bug-reviewer` and `simplicity-reviewer`, always.
- `security-reviewer`, only when `security_relevant` is true.

Give each one `diff_command`, `repo_root`, `changed_files`, `diff_summary` and `discovered_files`. Don't add your own view of what might be wrong.

Collect the `issues` arrays. Drop any issue that:

- isn't `BLOCKER` or `MAJOR`,
- has no `file` and `line`,
- points to a file not in `changed_files`.

If a reviewer's output isn't valid JSON, note `<agent> returned no usable result` in the report and go on with the others.

When two issues point to the same file and nearly the same line and describe the same problem, keep one: the higher severity, then the clearer evidence.

## 5. Validate

Run one `issue-validator` per remaining issue, **all in parallel in one message**, with the issue JSON and `repo_root`, and nothing else.

Keep an issue only when the validator returns `valid: true` with `confidence: HIGH`. Everything else is dropped. Count the dropped issues; the report says how many.

## 6. Report

Sort findings: BLOCKER before MAJOR, then by file and line.

Each finding has:

- severity, category (`bug`, `security/<subcategory>`, `simplicity/<subcategory>`), `file:line`, title
- the explanation
- for bugs, the `trigger`; for simplicity, the `proof`, the `simpler_alternative` and what it `removes`
- for simplicity findings with `cost` and `gain`, the lines `Cost: <cost>` and `Gain: <gain>`
- for simplicity findings with `contradicts_spec: true`, the lines `Needs a spec change: <spec_reference>` and `Proposed: <spec_change>`. These findings challenge a planning decision now that its code cost is known; the spec stays the source of truth until the user changes it.

### Local report

Print as markdown, in this order:

```
## Review: <target — branch vs base, or PR #N>

Verdict: <N blockers, M major> | No blocker or major findings | SKIPPED — <reason>
Reviewers: bug, simplicity[, security] · <K> findings dropped by validation

### Findings
1. **BLOCKER · bug** `path/File.kt:42` — <title>
   <explanation>
   Trigger: <trigger>
...
```

Leave out the Findings section when there are none.

### PR comments (`--comment`)

Post **one** review to the pull request, also when there are no findings or the review was skipped, so CI runs leave a visible result. `--comment` is the user's go-ahead to post, so don't ask before posting.

1. From `diff_command`'s output, work out for each file which new-side line numbers fall inside a hunk (added or context lines, from the `@@ -a,b +c,d @@` headers).
2. A finding whose line is in that set becomes an inline comment. Any other finding goes into the review body with its `file:line`.
3. Write the payload with the Write tool to `<temp>/review.json`:
   ```json
   {
     "commit_id": "<headRefOid>",
     "event": "COMMENT",
     "body": "<verdict line, reviewers line, findings that couldn't be placed inline>\n\n🤖 Generated with [Claude Code](https://claude.com/claude-code)",
     "comments": [
       {"path": "<file>", "line": <line>, "side": "RIGHT", "body": "**BLOCKER · bug** — <title>\n\n<explanation>\n\n<trigger, or proof + simpler alternative>"}
     ]
   }
   ```
4. Post it: `gh api repos/{owner}/{repo}/pulls/<number>/reviews --method POST --input <temp>/review.json`.
5. If GitHub rejects it with `422` (usually a line it won't accept), move every inline comment into the body, empty `comments`, and post once more. If that fails too, print the local report and quote the error.
6. Print the local report too, followed by the review's URL (`html_url` in the response).

Always use event `COMMENT`. Never `APPROVE` or `REQUEST_CHANGES`, and never merge.

## 7. Clean up

Remove the PR worktree if you made one, and the temp folder.
