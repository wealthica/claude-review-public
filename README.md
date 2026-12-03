# claude-review-public

The Claude PR review used by Wealthica's **public** repositories.

## Turn it on in a public Wealthica repository

Add `.github/workflows/claude-review.yml`:

```yaml
name: Claude review
on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened, labeled, unlabeled]
jobs:
  review:
    uses: wealthica/claude-review-public/.github/workflows/claude-review.yml@main
    permissions:
      contents: read
      pull-requests: write
      issues: write
      id-token: write
      statuses: write
```

Repository-specific review rules go in that repository's `REVIEW.md` and `CLAUDE.md`.

## Labels

- `skip-review`: no automatic review for this PR.
- `claude-review`: review now, including drafts and docs-only PRs. Removed after the run.
- `claude-blocker-accepted`: a developer's sign-off on the latest BLOCKER/MAJOR findings (explain why in a PR comment).

The `Claude review / blockers` status fails while the latest review has a BLOCKER or MAJOR, unless signed off. It fails open when a review does not complete.
