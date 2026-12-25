# LIP-8 Android Launch [IN-PROGRESS]

- **Status:** In progress
- **Created:** 25 December 2026
- **Owner:** Ashish Patel
- **Scope:** First public Android beta through GitHub Releases, launch readiness, announcement, tester feedback, and follow-up distribution decisions
- **Out of scope:** iOS launch, Google Play production launch, paid distribution, and new product features not required for a safe beta

## Summary

LibreMiles will launch first as a free Android beta distributed as a signed APK attached to a published GitHub Release. The first published release is the real beta launch: it must give users a downloadable, installable, upgradeable build; deploy the production backend changes tied to that release; and switch public messaging from “coming soon” to a clear invitation for Android beta testers.

The goal is not a large launch. The goal is to get the first 20 genuine Indian points-and-miles users to install LibreMiles, try adding or syncing an account, and report what works, what breaks, and which programmes they need next.

## Why now

LibreMiles has public community channels and a growing feature set, but no published release or publicly downloadable APK yet. Current public messaging therefore asks people to follow, star, or join a community for an app they cannot try. That limits interaction and feedback.

An Android beta changes the call to action from passive interest to direct use:

> LibreMiles Android beta is live. We are looking for 20 Indian points collectors to try it and tell us what breaks.

GitHub Releases is the initial distribution channel because it is free, fits the open-source project, and does not require a store account. F-Droid, PhonePe Appstore, and Google Play can be evaluated after the beta proves installability, upgrade safety, and basic user demand. The same permanent Android signing key should be preserved for later channels wherever possible.

## Current state

As checked on 25 December 2026:

- Android APK release support was added in PR #49 and merged on 24 December 2026.
- `docs/android-release.md` documents the intended release flow, signing setup, public build configuration, checksum, and installation steps.
- `.github/workflows/release-apk.yml` is still missing because the GitHub App used to prepare PR #49 lacked workflow-file permission; it must be created through an authorised route.
- Releases v0.1.1 through v0.1.5 exist only as drafts. No release has been published and no public APK is downloadable yet.
- Permanent Android signing secrets and production public build variables must be confirmed before the first public APK. Without signing secrets, the documented fallback is a debug-signed APK, which would prevent clean in-place upgrades to later release-signed builds.
- Publishing a release is also the production deployment gate for Supabase changes. The first published release therefore needs backend verification, not only APK verification.
- Public copy still broadly says LibreMiles is coming soon to iOS and Android. It must not claim Android availability until the APK is published and tested.

## Launch principles

1. **No announcement before download.** Do not announce Android availability until a public release page contains the APK and checksum and the APK has been installed successfully from that public page.
2. **Upgrade safety over speed.** The first public APK must use the permanent release signing key. Do not invite public testers onto a debug-signed build.
3. **Beta honesty.** Call it a beta, state supported programmes accurately, label demo data, and explain known limitations.
4. **Privacy remains the differentiator.** Users log in to loyalty programmes themselves. LibreMiles must not store loyalty passwords, parse Gmail, or ask testers to share credentials, OTPs, full account numbers, or unmasked balance screenshots.
5. **Feedback is the launch metric.** Downloads alone are not success. The launch should produce installs, account-add or sync attempts, bug reports, programme requests, and repeat use.
6. **Free distribution first.** Keep the beta free and avoid paid store or infrastructure commitments until there is evidence of demand.

## Beta scope

### Included

- Public GitHub Release with:
  - signed `libremiles-vX.Y.Z.apk`
  - matching `.sha256` checksum
  - clear release notes
  - installation instructions, including allowing installation from the browser or files app when Android prompts
  - known limitations and feedback links
- Production Supabase deployment associated with the published release, verified after deployment.
- Android build configured with production public values only. No server secrets, service-role keys, loyalty credentials, or private tokens in the APK or release notes.
- Existing supported programme flows that are ready for beta testing. Current adapter coverage includes Air India, IndiGo, Accor, Marriott, KrisFlyer, Qatar Airways, and Virgin Atlantic, subject to final release verification.
- Manual account entry as a fallback where available.
- Feedback routes through GitHub Issues or Discussions, Reddit, and Slack.
- Updated website, GitHub organisation/repository copy, X profile and pinned post, Reddit pinned/community copy, and Slack announcement after the APK is live.

### Not included

- iOS availability or TestFlight.
- Google Play, F-Droid, or PhonePe Appstore listing.
- A promise that every loyalty programme or bank-points programme is supported.
- Automatic background sync promises beyond what is implemented and verified in the release.
- Paid promotion.

## Release readiness checklist

### Build and signing

- [ ] Add `.github/workflows/release-apk.yml` through an authorised route.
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
- [ ] Test at least one supported programme sync flow using an owner-controlled account, without exposing credentials or unmasked personal data in screenshots or logs.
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

1. Complete signing, workflow, and production configuration.
2. Choose the release version. Do not reuse a version that has already been publicly distributed.
3. Review release notes and known limitations.
4. Confirm the release will trigger the intended Supabase deployment and APK build.
5. Publish the GitHub Release.
6. Wait for the APK workflow and backend deployment to finish. Do not announce during this window.

### Phase 2: Verification

1. Open the release page while signed out or in a private browser window.
2. Download the APK and checksum from the public page.
3. Verify checksum, install, launch, and complete the smoke tests above.
4. If verification fails, fix forward with a new patch release. Do not quietly replace a public APK with a different binary under the same version.
5. Record the verified version, release URL, APK filename, checksum, and verification date in the community metrics log.

### Phase 3: Announcement

Publish one coordinated announcement after verification:

- Founder-led X post inviting 20 Android beta testers.
- LibreMiles X post with demo-labelled screenshots or a short demo video.
- r/LibreMiles launch post with installation and feedback instructions.
- Slack `#announcements` post.
- Website and GitHub copy updates.
- External community posts only where rules and moderator permission allow. Do not repost into a community that has refused promotion.

Suggested core message:

> LibreMiles Android beta is live. It is a free, open-source, privacy-first wallet for tracking Indian miles, hotel points, and expiries. You log in to each programme yourself; LibreMiles does not store loyalty passwords or read your Gmail. We are looking for 20 Android beta testers to install it, add or sync an account, and tell us what breaks or which programme we should support next.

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
- At least 10 testers open the app and add, manually enter, or sync an account.
- At least 5 pieces of actionable feedback are received, covering bugs, programme requests, confusing flows, or missing expiry information.
- No unresolved blocker prevents installation, sign-in, basic wallet use, or safe upgrade to the next beta.
- Public copy accurately distinguishes Android beta availability from future iOS and store availability.

If downloads happen but activation is low, the next problem is onboarding or trust, not more promotion. If activation is good but feedback is low, add a direct in-app or release-notes feedback prompt. If sync failures dominate, prioritise adapter reliability and partner-status visibility before adding new programmes.

## Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| Users distrust APK sideloading | Explain GitHub Releases distribution, publish checksum, keep source open, avoid asking for unnecessary permissions, and evaluate F-Droid or store distribution after beta validation. |
| Debug-signed first build blocks upgrades | Require permanent release signing before public announcement. |
| Signing key is lost | Back it up securely before launch and document recovery ownership without storing secrets in the repo or wiki. |
| Release publishes but APK workflow fails | Do not announce until the APK asset is present and verified; fix with a patch release if needed. |
| Supabase deployment fails or breaks the app | Treat backend deployment as part of launch verification and keep a rollback or fix-forward plan. |
| Testers share sensitive screenshots | Repeat masked-data guidance in release notes, bug template, Reddit, and Slack. |
| Programme sync breaks because provider pages change | Set beta expectations, keep manual entry available, collect programme-specific reports, and use partner sync status where available. |
| Launch post is removed by community moderators | Follow subreddit rules, seek permission where required, and rely on owned channels plus helpful participation rather than repeated promotion. |
| Too many feature requests distract from reliability | Rank requests, publish the ranking, and prioritise install, sign-in, sync, expiry accuracy, and upgrade safety first. |

## Decisions

- **Initial channel:** GitHub Releases APK.
- **Launch label:** Android beta, not full public launch.
- **Initial audience:** Indian points-and-miles users willing to sideload an APK and give feedback.
- **Initial tester target:** 20.
- **Signing:** Permanent release key required before public distribution.
- **Announcement timing:** Only after public download and install verification.
- **Later channels:** Reassess F-Droid, PhonePe Appstore, and Google Play after beta feedback and upgrade-path validation.

## Open questions

- Which exact version will be the first public beta?
- Which supported programmes are reliable enough to name in launch copy?
- Is guest mode sufficient for first use, or is sign-in required for the main beta path?
- What is the minimum Android version supported by the release build?
- Should the first announcement ask testers to join Slack, GitHub Discussions, or both?
- What feedback form or issue template will be the single preferred route for non-GitHub users?
- When should F-Droid be attempted: immediately after the first stable beta, or after several successful patch releases?

## Related work

- PR #49: Android APK build and attachment on published GitHub Release.
- `docs/android-release.md`: Android release and signing runbook.
- LIP-5 Observability: error reporting and status visibility.
- LIP-6 Testing Strategy: release and regression testing.
- LIP-7 Session Extension and Auto Sync: future sync experience.
- Community metrics log: launch downloads, tester feedback, programme requests, and channel performance should be recorded there after announcement.