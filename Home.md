Welcome to the LibreMiles wiki.

## LibreMiles Improvement Proposals (LIPs)

**Status checked: 25 December 2026.** Home reflects current scope and status; proposal URLs stay stable. Done means the agreed scope is complete, not that a public app release has shipped.

### In progress

- [LIP-8: Android Launch](https://github.com/LibreMiles/libremiles/wiki/LIP%E2%80%908-Android-Launch-%5BIN%E2%80%90PROGRESS%5D): **not published.** The [release pipeline](https://github.com/LibreMiles/libremiles/pull/58) is on main, but the last [manual dispatch](https://github.com/LibreMiles/libremiles/actions/runs/51771503627) could not push the version-bump branch. It drafts a release; the [signed APK and checksum](https://github.com/LibreMiles/libremiles/blob/main/docs/android-release.md) are separate. After [PR #66](https://github.com/LibreMiles/libremiles/pull/66), named partner setup is iOS-only and the manual Add account button does not open its editor in the current code. Restore manual account entry for the Android beta, align Maestro with that path, and verify add, relaunch, edit/delete and expiry display on a physical Android. Keep partner sign-in iOS-only until independently verified on Android. Before public beta: pass smoke on the exact release commit, follow the permanent [native release-testing checklist](https://github.com/LibreMiles/libremiles/blob/main/docs/native-release-testing.md) for signing, install and accessibility, finish [account deletion](https://github.com/LibreMiles/libremiles/pull/64) for signed-in users, and validate the backend. Verify in-place upgrade as soon as two consecutively signed beta builds are available.
- [LIP-5: Observability](https://github.com/LibreMiles/libremiles/wiki/LIP%E2%80%905-Observability-%5BDONE%5D): Better Stack is the chosen destination and privacy-scrubbed mobile error reporting is wired in code. [Issue #34](https://github.com/LibreMiles/libremiles/issues/34) is open. Verify a staging test event with a readable stack trace and alert delivery before relying on it for beta operations. The design decision is done; operational acceptance is not.

### Proposed (recommended implementation order after the Android beta gates)

1. [LIP-9: Sync All](https://github.com/LibreMiles/libremiles/wiki/LIP%E2%80%909-Sync-All-%5BPROPOSED%5D): first prove quiet, on-demand refresh with one approved iOS partner. Finish eligible accounts, then show one list for sign-in or verification. The pilot does not imply Android availability.
2. [LIP-7: Session Extension and Auto Sync](https://github.com/LibreMiles/libremiles/wiki/LIP%E2%80%907-Session-Extension-and-Auto-Sync-%5BPROPOSED%5D): reuse the proven LIP-9 queue for separately consented automatic triggers. Enable one partner at a time; defer scheduled background work until justified.
3. [LIP-3: Funding](https://github.com/LibreMiles/libremiles/wiki/LIP%E2%80%903-Funding-%5BPROPOSED%5D): keep in-app badges, leaderboards and other recognition for after early beta feedback and the sync work above. A simple website or GitHub donation link can proceed in parallel once the public destination is verified and approved. Donations are not a launch gate.

### Done (agreed scope)

- [LIP-1: Feed Design](https://github.com/LibreMiles/libremiles/wiki/LIP%E2%80%901-Feed-Design-%5BDONE%5D): design scope complete.
- [LIP-2: Feed Low Level Design](https://github.com/LibreMiles/libremiles/wiki/LIP%E2%80%902-Feed-Low-Level-Design-%5BDONE%5D): technical design scope complete.
- [LIP-4: Design Improvements](https://github.com/LibreMiles/libremiles/wiki/LIP%E2%80%904-Design-Improvements-%5BIN%E2%80%90PROGRESS%5D): the approved polish-only scope merged in [PR #56](https://github.com/LibreMiles/libremiles/pull/56). The broader redesign is not active. Large-text and assistive-technology device checks are release gates, not claimed as passed.
- [LIP-6: Testing Strategy](https://github.com/LibreMiles/libremiles/wiki/LIP%E2%80%906-Testing-Strategy-%5BIN%E2%80%90PROGRESS%5D): CI rollout merged in [PR #50](https://github.com/LibreMiles/libremiles/pull/50), including disposable database tests, unit/component checks, mobile lint/format tooling and Android smoke automation. A green nightly, physical-device tests and staging are not implied. Track Android release evidence under LIP-8 and broader lint work in [issue #20](https://github.com/LibreMiles/libremiles/issues/20).
