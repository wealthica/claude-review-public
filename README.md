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
