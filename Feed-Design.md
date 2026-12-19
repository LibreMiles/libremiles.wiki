# Feed Design — Live offers, deals and expiry nudges

> Companion doc: [Feed low-level design](Feed-Low-Level-Design) — technical spec for
> implementing this. Mobile architecture context: [mobile.md](https://github.com/LibreMiles/libremiles/blob/main/docs/mobile.md).

## Problem

The current Feed screen (`apps/mobile/src/screens/FeedScreen.tsx`) is a static
prototype: four hardcoded sections with sample data and an inline "Add wallet"
form. It doesn't answer the core user question — *what should I do with my
points right now?* — and it doesn't help the business: no reason to return, no
expiring-points urgency, no discovery of high-value redemptions.

A good loyalty feed does three jobs:

1. **Surface time-sensitive value** — expiring points, transfer bonuses ending,
   limited-time offers. This is the hook that brings users back.
2. **Recommend the best use of what the user already holds** — personalised to
   their balances, home airport and goal trips.
3. **Inspire discovery** — sweet-spot redemptions, partner offers, editorial
   content that makes points feel valuable.

## Principles

- **Personalised by default.** Every card that can be computed from the user's
  wallet should be. Generic content is a fallback, not the main event.
- **Every card has one action.** Tap → deep link (add program, open program,
  view offer, set reminder). No dead-end cards.
- **Honest urgency.** Countdowns and expiry warnings only when the date is real.
  No fake scarcity — trust is the product.
- **Value in rupees.** Show what points are worth (₹) using our valuations, so
  "45,000 points" reads as "₹90,000 of flights".
- **Works with an empty wallet.** A brand-new user still sees a useful feed
  (trending offers, starter guides, "add your first program" prompts).
- **Offline-tolerant.** Cached feed renders instantly; stale content is labelled,
  never blank.

## Feed composition

The feed is a single vertical scroll of cards, ranked. Sections are not fixed —
card types are interleaved by score, with diversity rules so no two cards of
the same type sit adjacent. Initial card types:

| Card type | Source | Personalised? | Action |
|---|---|---|---|
| Expiry alert | User wallet + program expiry rules | Yes | Redeem / extend |
| Transfer bonus | Partner offers feed | Filtered by holdings | Transfer now |
| Limited-time offer | Partner offers feed | Filtered by holdings | View offer |
| Best redemption | Valuations + balances | Yes | View program |
| Goal progress | User goals | Yes | View goal |
| Balance milestone | User wallet | Yes | View program |
| Sweet spot | Editorial catalogue | Filtered by holdings | View guide |
| Program spotlight | Editorial catalogue | No | Add program |
| Starter guide | Editorial catalogue | New users only | Read guide |

### Ranking

Score = urgency × relevance × value, decayed by age:

- **Urgency**: days until expiry/offer end (≤7d = max, >90d = low).
- **Relevance**: user holds the program (strong), holds a transfer partner
  (medium), holds neither (low — discovery only).
- **Value**: estimated ₹ value at stake, log-scaled so a ₹2L balance doesn't
  drown everything else.
- **Diversity**: after ranking, enforce max 2 cards per type in the top 10 and
  no adjacent duplicates.
- **Dismissals**: swiped-away cards are suppressed for 30 days; "not interested
  in this program" suppresses the program entirely.

## Card designs

### Expiry alert (highest priority)

> ⚠️ **12,400 KrisFlyer miles expire in 23 days**
> Worth ~₹24,800. Transfer in from HDFC to extend, or book a saver award.
> [See options] [Remind me later]

- Red accent ≤30 days, amber ≤90 days.
- "Remind me later" snoozes 7 days (max 3 snoozes, then stays pinned).
- If the program supports activity-based extension, say exactly what activity
  extends it.

### Transfer bonus

> 🔥 **30% bonus: HDFC → KrisFlyer** ends in 4 days
> Your 60,000 HDFC points become 78,000 miles (~₹1.56L in flights).
> [Transfer] [Dismiss]

- Only shown if the user holds the source program (or a path to it).
- Show the maths with *their* balance, capped at the offer's max transfer.

### Best redemption

> ✈️ **Your 85,000 Avios can book DEL → LHR in business**
> That's ₹1.7L of value at 2.0¢/point — our top-rated use of Avios from India.
> [See how]

- Generated from the sweet-spot catalogue × user balances: only show
  redemptions the user can afford today (or within 10% — "almost there").

### Goal progress

> 🎯 **Bali honeymoon: 72% there**
> 58,000 / 80,000 KrisFlyer miles. One HDFC transfer bonus gets you there.
> [View goal]

### Empty-wallet feed

New users get: welcome card → "add your first program" (top 5 Indian programs
as quick-add chips) → trending offers (generic) → starter guides. The moment
they add one program, the feed re-ranks around it.

## Notifications tie-in

The feed is the in-app surface; push/email is the re-engagement surface. Same
ranking engine, stricter bar:

- Push only for: expiry ≤30d, transfer bonus ending ≤48h on a held program,
  goal reached.
- Max 2 pushes/week. Every push deep-links to the corresponding feed card.
- Quiet hours 22:00–08:00 IST.

## Data requirements

| Data | Source | Freshness |
|---|---|---|
| User balances | Wallet sync / manual entry | On open |
| Expiry rules per program | Curated catalogue | Weekly review |
| Transfer bonuses & offers | Curated offers feed (manual v1) | Daily |
| Point valuations (₹/point) | Editorial | Monthly |
| Sweet-spot catalogue | Editorial | Monthly |

v1 is deliberately manual-curation-first: an admin-curated offers table beats a
scraper we can't trust. Automate ingestion only after the feed proves
engagement.

## Success metrics

- **Feed DAU / WAU** and cards tapped per session.
- **Expiry saves**: points redeemed/extended after an expiry alert (the
  trust-building metric).
- **Offer CTR** by card type — feeds back into ranking weights.
- **D7/D30 retention** of users who added ≥1 program vs. not.

## Rollout

1. **Phase 1** — Replace static sections with ranked cards from local data:
   expiry alerts, best redemption, goal progress. No backend changes.
2. **Phase 2** — Offers feed (curated table + admin entry), transfer-bonus and
   limited-time cards.
3. **Phase 3** — Push notifications, dismissals/snoozes sync, A/B ranking
   weights.

## Open questions

- Do we show competitor valuations (e.g. "worth more transferred to X")?
  Honest, but may cannibalise partner revenue.
- Editorial content ownership: who writes sweet-spot guides, and in what
  format (in-app vs. web link)?
- Should goal-setting live in the feed or the wallet tab?


## Agent-assisted publishing pipeline

Decided direction (2026-12-19): an agent does the legwork, a human approves on mobile, then the item goes to users. The agent never publishes.

1. **Sources.** The maintainer gives the agent an allowlist of sources: official program/bank offer pages and RSS feeds; trusted third-party coverage for discovery only, never as source of truth. The agent checks them on a schedule (daily is enough for this volume).
2. **Agent crunching.** For each new or changed item the agent extracts structured fields (program, type, amount/ratio, eligibility, targeted flag, deadlines by kind, source URL), writes the brief in original words, dedupes against existing items by `story_key` (same story = update, not duplicate), and flags uncertainties (ambiguous date, missing eligibility, conflicting numbers). Every extracted number/date must cite the source text it came from. Output is saved to Supabase as `draft`, invisible to users.
3. **Mobile review.** An editor-only section in the app, gated by an editor role, shows the draft queue as cards previewed exactly as users will see them (brief + detail), with the source link one tap away and uncertainty flags highlighted. Actions: Approve, Edit (inline), Reject. Mobile review keeps the daily habit to a couple of minutes.
4. **Publish and notify.** Approval flips status to `published` in one transaction (item + providers + deadlines + editorial audit event); apps pick it up on next fetch. Notification only if needed and privacy-preserving: a generic new-items push matched locally against held programs, or a local notification after fetch when an item matches a held program/deadline. The server never learns who holds what.

Guardrails: human approval always; original summaries only, never copied article text; respect source terms (official pages/RSS, reasonable check frequency, no scraping behind logins); write credentials only with maintainers/CI, never in the app.

Expected effect: review effort drops from roughly 20 minutes per item (manual) to 1–2 minutes per item (approve/edit), making a sustained cadence realistic for a small maintainer team.

### Editor section and gating

The review UI is a hidden editor section in the same app (not a separate admin app), reusing the exact feed components users see. It must be gated in depth so that accidentally shipping it to everyone is harmless:

1. **Server-side editor allowlist (the real gate).** An `editors` table in Supabase holds allowed editor emails. On Google sign-in, the verified email is checked against the allowlist; after first sign-in the Supabase `user_id` is bound and checked thereafter. Draft reads and approve/publish RPCs enforce editor status in RLS/functions, so a non-editor sees an empty queue and publish calls are rejected by Postgres itself. Adding/removing an editor is one row change with instant revocation.
2. **Remote feature flag, default off.** The editor section is behind a server-driven flag enabled only for editor accounts; flipping it off remotely hides the section for everyone without an app release (kill switch).
3. **Build-time exclusion (recommended while the editor team is tiny).** Editor screens may be excluded from production/store builds via a build flag and included only in internal/TestFlight builds, so the code is not in the store binary at all.
4. **Biometric/PIN unlock** before approve actions, protecting against a stolen unlocked phone.
5. **Tests and audit.** Automated tests assert non-editors cannot read drafts or publish and the section is hidden without the role; every editorial action is logged to `feed_editorial_events`, with alerting on unexpected publishers.

Worst case if the section ships to everyone by mistake: an empty hidden section — embarrassing, not dangerous.
