# Reading PR review comments with gh

Read only. Never post, reply, react or resolve.

Check first: `gh auth status`. Get owner and repo with
`gh repo view --json owner,name -q '.owner.login + "/" + .name'`.

## Unresolved review threads (line comments)

```sh
gh api graphql -F owner=OWNER -F name=REPO -F number=NUMBER -f query='
query($owner: String!, $name: String!, $number: Int!, $cursor: String) {
  repository(owner: $owner, name: $name) {
    pullRequest(number: $number) {
      reviewThreads(first: 100, after: $cursor) {
        pageInfo { hasNextPage endCursor }
        nodes {
          isResolved
          isOutdated
          path
          line
          comments(first: 50) {
            nodes { author { login } body diffHunk }
          }
        }
      }
    }
  }
}' --jq '.data.repository.pullRequest.reviewThreads'
```

Keep threads with `isResolved: false`. If `hasNextPage` is true, run again
with `-F cursor=<endCursor>`. Outdated threads still count: the pattern can
exist elsewhere. Each kept thread is one finding: `path:line`, the first
comment as the reason, the replies as context, `diffHunk` as the code.

## Review bodies and PR conversation comments

These have no resolved state. Read them too, since review bots often post
their findings here:

```sh
gh pr view NUMBER --json reviews,comments \
  --jq '{reviews: [.reviews[] | {author: .author.login, body}], comments: [.comments[] | {author: .author.login, body}]}'
```

Split a body that lists several issues into one finding per issue. Skip
bodies with no code issue (approvals, summaries, CI notices).

## Authors

People and bots both count. A bot's comment is a finding like any other; the
filter in step 1 decides whether it is enforceable.
