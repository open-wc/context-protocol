# Changelog

## 0.0.4

### Fixes

- `ProviderMixin` and `ConsumerMixin` now call `super.disconnectedCallback?.()`, so a host element's own `disconnectedCallback` is no longer skipped.
- `ProviderMixin` now removes its `context-request` listener and resets its data store when the element is disconnected.
- `ConsumerMixin` now unsubscribes from all context subscriptions when the element is disconnected and clears its list of subscriptions.

### Chores

- Added `playwright@^1.66.0` as a dev dependency for the test runner.
