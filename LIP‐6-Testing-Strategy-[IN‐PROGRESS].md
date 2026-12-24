# Testing Strategy

Start with the failures that could expose another user's data, overwrite a good Wallet balance, publish a private draft, or prevent an upgrade. Keep broad coverage in fast tests and reserve native runs for behavior that needs a device. Use synthetic data, free/open-source tooling, and no production credentials or real member data in test fixtures, logs, screenshots, or CI artifacts.

## What runs today

| Check | Status | What a pass proves |
|---|---|---|
| [Mobile CI](https://github.com/LibreMiles/libremiles/blob/main/.github/workflows/mobile.yml) | Runs on matching PRs | Expo dependency compatibility, TypeScript, `node:test` logic tests, and iOS/Android/web bundle export. It does not install an app or run a database suite. |
| [Design CI](https://github.com/LibreMiles/libremiles/blob/main/.github/workflows/design.yml) | Runs on matching PRs | Playwright checks the design gallery and demo flows in Chromium, not the native app. |
| [Handbook CI](https://github.com/LibreMiles/libremiles/blob/main/.github/workflows/deploy-docs.yml) | Runs on matching PRs | The handbook builds. The separate `make docs-test` smoke suite is runnable locally. |
| [Feed SQL fixture and browser smoke](https://github.com/LibreMiles/libremiles/blob/main/docs/feed-publish-backend.md) | Runnable locally | The isolated SQL fixture exercises the Feed migration against PGlite; the Expo web smoke uses synthetic Auth and transport. Neither proves real Supabase Auth, PostgREST, or native behavior. |
| [Full-stack Feed smoke](https://github.com/LibreMiles/libremiles/blob/main/docs/feed-publish-backend.md#full-stack-smoke-test-disposable-local-supabase-only) | Manual, disposable local Supabase | Checks the actual local API, Auth, and access boundaries. This is not hosted staging or physical-device evidence. |
| Dedicated database CI, component tests, native smoke automation, and [lint/format CI](https://github.com/LibreMiles/libremiles/issues/20) | Planned | Do not count these as required checks until they run and are enforced. |

Start locally with `make mobile-typecheck`, `make mobile-test-unit`, and `make docs-test` as relevant. If a check did not run, record **not run**, **skipped**, or **blocked**, rather than **passed**.

## First priority: database CI

Add a required PR job for changes to migrations, database configuration, RPCs, or the clients that call them. Run it against a disposable, version-pinned local Supabase stack with synthetic users and no hosted credentials. Use the same test entry point locally and in CI. Have the required check explicitly report why it skipped an unrelated change; it must not silently skip a database change.

- **Migrations:** Apply the checked-in history from an empty database. Separately upgrade from the last deployed schema (once one exists), with synthetic rows that must survive. Include required extensions and verify the intended failure when a prerequisite such as Cron is absent, where applicable.
- **Wallet:** Test isolation with two users and an anonymous request. Verify restore/relaunch, reconnect with out-of-order partner observations, revision conflicts, deletion without resurrection, and preservation of month-only versus exact-day expiry. Verify that deleting one account leaves the other account's data intact.
- **Feed:** A Reporter can create a private draft but cannot approve or publish it. Only an authorized Editor can publish the current revision. An anonymous reader and a normal signed-in reader see nothing before approval; role removal stops future editorial actions. Cover rejection and corrections in the existing suite.
- **Partner sync status, if shipped:** Bind each submission to its original session and test an account switch while sync is running. If the five-account threshold is adopted, check four versus five distinct accounts and ensure repeat reports from one account do not increase the count. Verify the public output contains only the intended aggregate and that account deletion follows the retention policy.
- **Use both test layers:** Inspect stored role grants directly and use pgTAP or equivalent for SQL behavior. Then verify the important permissions over Auth/PostgREST using ordinary client sessions, not a superuser or service-role client.

## App tests and fixture rules

- **Unit and parser tests:** Keep the current `node:test` runner. Make test discovery automatic so a new test file cannot be omitted from the manually maintained list. Require a regression test for behavior changes. For provider parsers, add or update a sanitized fixture when the input or expected behavior changes; explain when an existing fixture already covers it. Cover a valid page, missing or changed layout, member mismatch, and ambiguous expiry precision where relevant.
- **Component tests:** Start with behavior, not a screen-coverage percentage. Use React Native Testing Library for loading/error/retry, Wallet preservation after a failed sync, and Feed Editor permissions and review states. Choose a compatible component runner after a small trial; a unit-runner migration is not a prerequisite.
- **Native smoke:** Start with a small Maestro suite: guest/manual Wallet entry, the expiry view, sign-in and restore, and fixture-based sync success plus failure that preserves the previous balance. Run on Android emulator nightly once stable. Keep live airline sign-ins out of unattended CI. Use manual iOS testing until native automation earns its maintenance cost.
- **Visual and accessibility:** Keep light/dark screenshots as evidence of layout, not of interaction or accessibility. Use large text and VoiceOver/TalkBack for the release checks. Add a changed-code coverage ratchet only after coverage reporting is reproducible.

## Release checklist

Test a release-mode candidate against **separate staging**, using synthetic Wallet data and approved test accounts. Do not use production as staging. Test each platform being shipped:

- **iPhone:** Install the native candidate; verify Google sign-in, Wallet restore after relaunch, and a VoiceOver/large-text pass.
- **Android:** Install the APK on a real phone; verify upgrade from a prior build with the same signing identity without losing Wallet data. Check the intended signing certificate before public distribution and run a TalkBack/large-text pass.
- **Changed features:** Smoke-test guest and signed-in entry, Wallet and Feed as applicable, and one offline/reconnect path. Run the actual migration and API suite before promoting a backend change.

Record the commit or tag, build/artifact, device and OS, backend, flows exercised, and result. Label simulator, emulator, browser fixture, local Supabase, and hosted staging evidence separately. A successful bundle export is not a device pass. Do not publish a platform or backend change with an applicable release check still unverified.

## Rollout order

1. Wire the existing Feed SQL fixture into CI. Run the partner-status SQL suite with [its PR](https://github.com/LibreMiles/libremiles/pull/40) before merge. Add disposable Supabase API and migration checks around the highest-risk Wallet, Feed, and partner-status boundaries.
2. Add targeted component tests and fix unit-test discovery. Track lint/format separately in [#20](https://github.com/LibreMiles/libremiles/issues/20).
3. Add the small native smoke suite. Use the manual release checklist in the meantime.
4. Revisit test-runner consolidation and coverage thresholds only if they solve a measured problem.
