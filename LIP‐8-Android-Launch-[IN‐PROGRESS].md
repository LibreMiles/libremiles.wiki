# LIP-8 Android Launch [IN-PROGRESS]

- **Status:** In progress · next implementation priority · beta not published
- **Created:** 25 December 2026
- **Owner:** Ashish Patel
- **Scope:** Milestone 1 is the manual-first Android beta through GitHub Releases. Milestone 2 brings existing iOS partner sync to Android.
- **Out of scope:** iOS launch, Google Play production launch, paid distribution, and unrelated product features.

## Summary

LibreMiles will launch first as a free Android beta distributed as a signed APK attached to a published GitHub Release. The first published release is the real beta launch: it must give users a downloadable, installable, upgradeable build; deploy the production backend changes tied to that release; and switch public messaging from “coming soon” to a clear invitation for Android beta testers.

The goal is not a large launch. The goal is to get the first 20 genuine Indian points-and-miles users to install LibreMiles, try adding a manual account and tracking its balance and expiry, and report what works, what breaks, and which programmes they need next.

## Why now

LibreMiles has public community channels and a growing feature set, but no published release or publicly downloadable APK yet. Current public messaging therefore asks people to follow, star, or join a community for an app they cannot try. That limits interaction and feedback.

An Android beta changes the call to action from passive interest to direct use:

> LibreMiles Android beta is live. We are looking for 20 Indian points collectors to try it and tell us what breaks.

GitHub Releases is the initial distribution channel because it is free, fits the open-source project, and does not require a store account. F-Droid, PhonePe Appstore, and Google Play can be evaluated after the beta proves installability, upgrade safety, and basic user demand. The same permanent Android signing key should be preserved for later channels wherever possible.

## Current state

As checked on 25 December 2026:

- **Product blocker:** after [PR #66](https://github.com/LibreMiles/libremiles/pull/66), named partner setup is iOS-only, and the custom manual Add account button cannot open its editor in the current Android code. This is a code-inspection finding, not a native test result. Guest demo data and restoring an existing wallet do not let a new Android user add their first account.
- **Release blocker:** the [manual release workflow](https://github.com/LibreMiles/libremiles/pull/58) is on main, but the [last manual dispatch](https://github.com/LibreMiles/libremiles/actions/runs/51771503627) could not push the version-bump branch. No GitHub Release or public APK has been published. The workflow runs smoke on the exact merged version commit and creates a draft only after success. It does **not** build or attach the APK; the [Android release runbook](https://github.com/LibreMiles/libremiles/blob/main/docs/android-release.md) documents that separately.
- Permanent signing and public production build configuration still need release verification. Publishing the release also triggers the production Supabase workflow. Validate the candidate against separate staging first, and do not announce availability until the public download and backend are verified.

## Milestone 1: Manual-first Android beta

1. On Android, route **Add manually** from supported named catalog rows to a prefilled manual editor (program, category and points unit). Keep an explicit custom-program entry. Do not expose iOS-only Connect actions as working Android controls, and do not change the iOS sign-in flow.
2. Reuse Wallet's existing save rules. A first-time signed-in user with an empty Wallet can add an account, edit balance and expiry, reopen the app with the data intact, and delete the account. Preserve exact-day versus month-only expiry; do not invent a date. Keep the guest sample read-only and clearly labelled.
3. Add a regression test for named and custom entry from a fresh Android Wallet (an exhaustive modal routing check is preferable to an orphaned CTA). Align Maestro with the actual Android flow. On a physical phone, verify add, relaunch, edit, expiry display and delete; run TalkBack and large-text checks. Record the exact commit, build, device/OS and test backend using the [native release checklist](https://github.com/LibreMiles/libremiles/blob/main/docs/native-release-testing.md).
4. The first beta is manual-first. Milestone 2 does not block its release.

## Milestone 2: Android partner sync parity

**Goal:** Android users can connect and refresh the same supported programmes as iOS users, with the same Wallet behavior. Use the existing React Native flow rather than building a second one. This milestone is planned; it is not included in the first beta.

1. **Port one partner first.** Pick an existing partner with verified permission and run its current React Native WebView flow on a physical Android phone. Reuse the screens, sign-in and Continue flow, parsers, and Wallet write checks. Change only what Android testing shows is platform-specific. The member signs in and completes any verification on the official partner site; LibreMiles does not collect credentials or bypass challenges.
2. **Handle sessions safely.** Verify sign-in, reconnect and account switching on Android, including how the embedded browser retains and clears sessions. Add Android-specific code only if needed. Do not clear another person's sign-in. A cancelled, failed or mismatched sync must leave the saved balance unchanged. Keep manual entry available.
3. **Expand to the rest of the iOS catalogue.** Track each supported partner on both platforms. Verify sign-in, refresh, the correct linked membership, and balance, tier and expiry where the partner provides them. Use synthetic fixtures for regressions and member-controlled checks on signed builds for live compatibility. Verify the shared Wallet, Feed, Expiries and Profile flows on both platforms, including Google sign-in, cloud restore, account deletion and accessibility.
4. **Exit criteria.** Mark partner sync parity complete only when the same supported partner flows pass on both platforms. Document any partner-specific limitation instead of claiming parity early. Keep [LIP-9 Sync All](https://github.com/LibreMiles/libremiles/wiki/LIP%E2%80%909-Sync-All-%5BPROPOSED%5D) separate and build it on the shared single-account flow once that works on both platforms.

## Launch principles

1. **No announcement before download.** Do not announce Android availability until a public release page contains the APK and checksum and the APK has been installed successfully from that public page.
2. **Upgrade safety over speed.** The first public APK must use the permanent release signing key. Do not invite public testers onto a debug-signed build.
3. **Beta honesty.** Call it a beta, state supported programmes accurately, label demo data, and explain known limitations.
4. **Privacy remains the differentiator.** Users log in to loyalty programmes themselves. LibreMiles must not store loyalty passwords, parse Gmail, or ask testers to share credentials, OTPs, full account numbers, or unmasked balance screenshots.
5. **Feedback is the launch metric.** Downloads alone are not success. The launch should produce installs, account-add or sync attempts, bug reports, programme requests, and repeat use.
6. **Free distribution first.** Keep the beta free and avoid paid store or infrastructure commitments until there is evidence of demand.

## First beta scope (Milestone 1)

### Included

- Public GitHub Release with:
  - signed `libremiles-vX.Y.Z.apk`
  - matching `.sha256` checksum
  - clear release notes
  - installation instructions, including allowing installation from the browser or files app when Android prompts
  - known limitations and feedback links
- Production Supabase deployment associated with the published release, verified after deployment.
- Android build configured with production public values only. No server secrets, service-role keys, loyalty credentials, or private tokens in the APK or release notes.
- Manual account entry as the main Android Wallet flow, including named and custom programs, manual balance/expiry updates and ordinary Wallet persistence. Do not list iOS partner sync adapters as Android features.
- Feedback routes through GitHub Issues or Discussions, Reddit, and Slack.
- Updated website, GitHub organisation/repository copy, X profile and pinned post, Reddit pinned/community copy, and Slack announcement after the APK is live.

### Not included

- iOS availability or TestFlight.
- Google Play, F-Droid, or PhonePe Appstore listing.
- A promise that every loyalty programme or bank-points programme is supported.
- Android partner sign-in and automatic balance retrieval (Milestone 2); Sync All and scheduled sync are separate proposals.
- Paid promotion.

## Release readiness checklist

### Build and signing

- [ ] Confirm the release workflow can open the version-bump PR with the authorized release credentials; keep the exact-commit Android smoke requirement for tag/draft.
- [ ] Build the release-signed APK and checksum from that exact tested commit and attach both to the draft before publishing, following the Android release runbook.
- [ ] Generate the permanent Android release keystore outside the repository.
- [ ] Back up the keystore and passwords securely in at least two owner-controlled locations.
- [ ] Add all four Android signing secrets to the GitHub `production` environment.
- [ ] Confirm partial signing configuration fails the build rather than silently producing a debug-signed APK.
- [ ] Confirm the public APK filename does not contain `debug-signed`.
- [ ] Record the signing certificate fingerprint in internal release notes without recording secrets.

### Production configuration and backend

- [ ] Set `EXPO_PUBLIC_SUPABASE_URL` in the GitHub `production` environment.
- [ ] Set `EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY` in the GitHub `production` environment.
- [ ] Set `EXPO_PUBLIC_SENTRY_DSN` only if error reporting is intended for the beta and privacy scrubbing has been verified.
- [ ] Review pending Supabase migrations included in the release.
- [ ] Confirm migrations are backward-compatible where required and safe to deploy on release publication.
- [ ] Publish the release only when the Supabase deployment path is ready to run.
- [ ] After publication, verify the Supabase deployment completed and the production project is healthy.
- [ ] Verify authentication, wallet reads/writes, account deletion, and any feed or partner-status features included in the release against production-safe test data.

### App verification

- [ ] Download the APK from the public GitHub Release page, not from a local build or Actions artefact.
- [ ] Verify the SHA-256 checksum.
- [ ] Install on at least one physical Android device.
- [ ] Test first launch, guest or sign-in flow, manual account creation, expiry display, settings, and account deletion where applicable.
- [ ] On a fresh Android Wallet verify named and custom manual add, relaunch, edit, expiry and removal. Device testing must not rely on iOS partner sync or a pre-populated wallet.
- [ ] Verify [account deletion](https://github.com/LibreMiles/libremiles/pull/64) against staging before onboarding signed-in beta testers.
- [ ] Test upgrade installation over the previous beta build once a second public build exists.
- [ ] Confirm error reporting does not include balances, membership IDs, email addresses, passwords, OTPs, tokens, page HTML, screenshots, or raw user IDs.
- [ ] Confirm the app version shown to users matches the GitHub Release version.

### Public copy and support

- [ ] Write release notes in plain language: what LibreMiles does, what is supported, what is beta, how to install, how to report bugs, and what data not to share.
- [ ] Add or update a bug-report template asking for app version, Android version, device model, programme, steps to reproduce, expected result, actual result, and masked screenshots only.
- [ ] Update libremiles.com with an Android beta download link.
- [ ] Update GitHub repository and organisation copy from generic “coming soon” to “Android beta available; iOS coming later” only after publication.
- [ ] Prepare X, Reddit, and Slack launch posts, but publish them only after the public APK passes verification.
- [ ] Pin the launch post where the platform supports it.
- [ ] Prepare a short FAQ covering APK safety, checksum verification, why GitHub Releases is used, supported programmes, privacy model, iOS status, and how updates work.

## Launch sequence

### Phase 1: Release candidate

1. Restore and test Android manual entry. Complete signing, release workflow access, production build configuration, and staging backend checks.
2. Choose an unused version. Let the exact merged version commit pass Android smoke; confirm the resulting draft points to it.
3. Build and attach the signed APK and SHA-256 checksum from that revision. Verify the signature, checksum, clean physical-device install and staged app flows before publication. For the first beta, rehearse upgrade on two consistently signed candidates where practical.
4. Review release notes and the production backend deploy plan. Deliberately publish the ready draft, which triggers the Supabase deployment. Do not announce during deployment.

### Phase 2: Public verification

1. Open the release page signed out; download the APK and checksum and verify both.
2. Install the public binary on a physical device and check onboarding, a fresh manual Wallet and expiry display. Verify production deployment and health with approved test data.
3. If verification fails, hold the announcement and fix forward with a new patch release. Do not silently replace a public APK under the same version.
4. Record the verified version, release URL, checksum, device and verification date.

### Phase 3: Announcement

Publish one coordinated announcement after verification:

- Founder-led X post inviting 20 Android beta testers.
- LibreMiles X post with demo-labelled screenshots or a short demo video.
- r/LibreMiles launch post with installation and feedback instructions.
- Slack `#announcements` post.
- Website and GitHub copy updates.
- External community posts only where rules and moderator permission allow. Do not repost into a community that has refused promotion.

Suggested core message:

> LibreMiles Android beta is live. It is a free, open-source, privacy-first wallet for tracking Indian miles, hotel points, and expiries. The Android beta uses manual entry, so you do not need to sign in to a loyalty programme. We are looking for 20 Android beta testers to install it, add an account, and tell us what breaks or which programme we should support next.

### Phase 4: First-week feedback loop

- Reply to every genuine launch comment or issue.
- Triage bugs daily during the first week.
- Convert repeated programme requests into a ranked list.
- Publish a short “what we heard / what we fixed” update after the first week.
- Ship patch releases for blocking install, sign-in, sync, crash, or data-loss issues.
- Track downloads if GitHub exposes them, but prioritise tester activation and feedback quality.

## Success criteria

The Android launch is successful if, within the first two weeks after announcement:

- A public signed APK remains downloadable from GitHub Releases with a matching checksum.
- At least 20 people download or attempt to install the beta, if download data is available.
- At least 10 testers open the app and add a manual account.
- At least 5 pieces of actionable feedback are received, covering bugs, programme requests, confusing flows, or missing expiry information.
- No unresolved blocker prevents installation, sign-in, basic wallet use, or safe upgrade to the next beta.
- Public copy accurately distinguishes Android beta availability from future iOS and store availability.

If downloads happen but activation is low, the next problem is onboarding or trust, not more promotion. If activation is good but feedback is low, add a direct in-app or release-notes feedback prompt. If manual onboarding or expiry issues dominate, fix those before expanding beta distribution or taking on new partner work.

## Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| Users distrust APK sideloading | Explain GitHub Releases distribution, publish checksum, keep source open, avoid asking for unnecessary permissions, and evaluate F-Droid or store distribution after beta validation. |
| Debug-signed first build blocks upgrades | Require permanent release signing before public announcement. |
| Signing key is lost | Back it up securely before launch and document recovery ownership without storing secrets in the repo or wiki. |
| Release publishes but APK workflow fails | Do not announce until the APK asset is present and verified; fix with a patch release if needed. |
| Supabase deployment fails or breaks the app | Treat backend deployment as part of launch verification and keep a rollback or fix-forward plan. |
| Testers share sensitive screenshots | Repeat masked-data guidance in release notes, bug template, Reddit, and Slack. |
| Fresh Android Wallet cannot be populated | Make named and custom manual entry release blockers, with a native test on an empty Wallet. Do not substitute demo data, cloud restore or iOS sync. |
| Launch post is removed by community moderators | Follow subreddit rules, seek permission where required, and rely on owned channels plus helpful participation rather than repeated promotion. |
| Too many feature requests distract from reliability | Rank requests, publish the ranking, and prioritise install, sign-in, sync, expiry accuracy, and upgrade safety first. |

## Decisions

- **Initial channel:** GitHub Releases APK.
- **Launch label:** Android beta, not full public launch.
- **Initial audience:** Indian points-and-miles users willing to sideload an APK and give feedback.
- **Initial tester target:** 20.
- **Wallet scope:** Manual-first on Android. Named and custom Add manually paths must work. Partner sync remains iOS-only.
- **Signing:** Permanent release key required before public distribution.
- **Announcement timing:** Only after public download and install verification.
- **Later channels:** Reassess F-Droid, PhonePe Appstore, and Google Play after beta feedback and upgrade-path validation.

## Open questions

- Which exact version will be the first public beta?
- Which named programs should the beta highlight for manual tracking?
- Is guest mode sufficient for first use, or is sign-in required for the main beta path?
- What is the minimum Android version supported by the release build?
- Should the first announcement ask testers to join Slack, GitHub Discussions, or both?
- What feedback form or issue template will be the single preferred route for non-GitHub users?
- When should F-Droid be attempted: immediately after the first stable beta, or after several successful patch releases?

## Related work

- [PR #49](https://github.com/LibreMiles/libremiles/pull/49): Android APK release groundwork.
- [PR #58](https://github.com/LibreMiles/libremiles/pull/58): manual version bump, exact-commit smoke, tag and draft.
- `docs/android-release.md`: Android release and signing runbook.
- LIP-5 Observability: error reporting and status visibility.
- LIP-6 Testing Strategy: release and regression testing.
- LIP-7 Session Extension and Auto Sync: future sync experience.
- Community metrics log: launch downloads, tester feedback, programme requests, and channel performance should be recorded there after announcement.