# Session Extension and Auto Sync

This page records the design for extending partner sessions and keeping partner data in sync automatically, within strict privacy and terms-of-service boundaries.

[LIP-9: Sync All](https://github.com/LibreMiles/libremiles/wiki/LIP%E2%80%909-Sync-All-%5BPROPOSED%5D) proposes the user-triggered Wallet refresh queue first. This proposal covers opt-in automatic triggers and session retention; it can reuse the same queue later.

## How sessions persist

- Cookies persist in the WebView cookie store. They stay where the partner site set them, on the user's device.
- LibreMiles never reads or exports cookies. Cookie values are not inspected, copied out of the WebView store, sent to a server, or replayed elsewhere.
- A session therefore lasts only as long as the partner's own cookies and server-side session allow. When it expires, the user signs in again themselves.

## Extending sessions: remember-me

- Where a partner sign-in page offers a "remember me" (or equivalent) checkbox, LibreMiles may auto-tick that checkbox via JavaScript injection into the WebView.
- Only the checkbox is touched. LibreMiles never auto-submits the sign-in form, never fills in credentials, and never clicks through the rest of the sign-in flow for the user.
- The user still enters their own credentials and submits the form themselves.
- This behaviour must be disclosed, and the user must consent to it, before it is enabled. The disclosure should say plainly that the remember-me box will be ticked for them so the partner keeps them signed in for longer, and they can turn it off.

## Session lifetimes are unknown

- How long each partner's session actually lasts (with and without remember-me) is currently unknown, and partners may change it without notice.
- We should measure real lifetimes rather than assume them, using anonymous telemetry only: for example, aggregate, non-identifying signals such as time since last successful sync per partner and whether a sync found the session still valid.
- Telemetry must not include cookie values, credentials, account identifiers, or partner account data. It exists to tell us how often reconnects are needed, not who anyone is.

## Foreground auto-sync

- On app open, if a partner's data is stale by more than 24 hours, LibreMiles can auto-sync it in the foreground.
- The sync runs in a hidden WebView, using the existing signed-in session in the WebView cookie store, and partners are synced one at a time through a queue so syncs do not pile up or run in parallel.
- Auto-sync is opt-in per partner: the user chooses which partners may sync this way, and can withdraw that choice at any time.
- If the session has expired, sync stops for that partner and the app shows a reconnect badge, with a notification where appropriate, so the user knows to sign in again. It must not silently retry in a loop or attempt to sign in on the user's behalf.

## Background sync

- Background sync is a bonus, not something to rely on. Background task scheduling is unreliable, especially on iOS, where the system decides if and when the app may run and may defer or skip it entirely.
- The design must work well with foreground auto-sync alone; anything a background task manages to do is an improvement, not a guarantee of freshness.

## Known gap: Android clear session

- There is a gap on Android around clearing a session: it is not yet confirmed that "clear session" / sign-out reliably removes all partner cookies and WebView storage on Android, in the way users would expect.
- Until this is verified and fixed, this remains a known gap to close, and the UI should not promise more than the platform actually delivers.

## Privacy and terms-of-service boundaries

These are hard boundaries, not preferences:

- No credential storage: LibreMiles does not store partner usernames or passwords.
- No cookie replay: cookies are never read, exported, or replayed outside the WebView store they live in.
- No CAPTCHA bypass: LibreMiles does not solve, bypass, or work around CAPTCHAs or other human-verification checks. If a partner presents one, the user deals with it themselves in the visible WebView.
- No auto-submit of sign-in forms, and no signing in on the user's behalf.
- Respect each partner's terms of service: session extension and auto-sync must stay within what the partner permits, and a partner's own session expiry, rate limits, and verification steps are to be honoured, not circumvented.
- Everything above is opt-in and disclosed: remember-me auto-tick and per-partner auto-sync only happen with the user's informed consent.
