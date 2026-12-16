# Changelog

## 1.0.0

### Breaking Changes

- Reverts commit d121faed6f8c096febf0772d64aad66916cfe1fa, which restores the TypeScript interface changes from commit 545112b9c4aa506f363083be418b432caa7585c5. This is a breaking change.

## 0.0.11

### Fixes

- Reverts commit 545112b9c4aa506f363083be418b432caa7585c5, which was an unreleased breaking change.

## 0.0.10

### Fixes

- `ProviderMixin` and `ConsumerMixin` now call `super.disconnectedCallback?.()`, so a host element's own `disconnectedCallback` is no longer skipped.
- `ProviderMixin` now removes its `context-request` listener and resets its data store when the element is disconnected.
- `ConsumerMixin` now unsubscribes from all context subscriptions when the element is disconnected and clears its list of subscriptions.

### Chores

- Added `playwright@^1.66.0` as a dev dependency for the test runner.
