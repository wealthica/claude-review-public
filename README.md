# claude-review-public

The Claude PR review used by Wealthica's **public** repositories. A public repository can't call a workflow that lives in a private one, so this repository holds a public copy of our internal review workflow. The internal workflow is the source of truth, and this copy is synced from it when the review changes.

It only runs for Wealthica repositories: the Anthropic federation rule behind it accepts nothing else.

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
