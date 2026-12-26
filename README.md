# Isolated E2E Reproduction: Stale Approval Ruleset Behavior

Non-production isolated test repository created solely to verify GitHub ruleset behavior for:
- `main`: `dismiss_stale_reviews_on_push: false`, `require_last_push_approval: false` (vulnerable mirror)
- `main-strict`: `dismiss_stale_reviews_on_push: true`, `require_last_push_approval: true` (remediated control)
