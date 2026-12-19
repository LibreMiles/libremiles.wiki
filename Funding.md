# LibreMiles funding model

Status: decided direction (2026-12-19), not yet implemented. Scope: how LibreMiles pays its running costs while staying fully open source, free to use and privacy-first.

## Decision

**Donations only.** No ads, no paywall, no feature-locking, no selling data, no tracking SDKs. LibreMiles is funded by the people who use it, and supporters are recognised with badges and a leaderboard instead of being sold features.

Tagline: *“Airlines expire your miles and your status. We never expire ours.”*

## Why donations can work

- Running costs are small: hosted Supabase (Mumbai), domain and store fees are roughly **₹2,500–4,000/month**.
- Donation conversion is typically **0.5–2%** of active users, average ₹200–500 in India. At 1% and ₹300 average: 10,000 users ≈ ₹30,000/year (roughly covers costs); 50,000 ≈ ₹1.5 lakh/year; 100,000+ ≈ ₹3 lakh+/year.
- Below ~10–20k active users the maintainer subsidises the project; accepted for the early stage.

Alternatives set aside: paid tier ₹199–499/year (₹499 felt high; kept only as escape hatch), contextual ads (poor revenue, privacy-brand risk), card affiliate links (trust risk, deferred), selling data/inbox parsing (never).

## Supporter badges

Badges are **lifetime**: cumulative donations, never expire, only move up. Expiring recognition was rejected — it turns a thank-you into a subscription in disguise.

| Tier | Lifetime donations | Recognition |
| --- | --- | --- |
| Explorer | ₹100+ | Bronze badge on profile and leaderboard |
| Voyager | ₹500+ | Silver badge, supporter app icon |
| Globetrotter | ₹1,000+ | Gold badge, name in release notes |
| Patron | ₹5,000+ | Teal badge, founding supporter wall |

- **Year stamps:** passport-style stamps per year supported (“Globetrotter · 2026 · 2027”). Collecting years encourages annual giving; a missed year is a gap, never a demotion.
- **Sustainer marker:** monthly supporters (₹49–99/month) show a marker while active; tier badge stays forever.
- **Supporter app icon:** alternate gold/teal wallet icon for supporters.
- **Contributor badges:** code/translation/feed contributors can earn the same tiers.

Badges appear on the profile status card, leaderboard, release notes and website supporter wall.

## Leaderboard

- Opt-in only; display name chosen by donor; never real names/emails by default. Anonymous donors still see their badge privately.
- Tiers shown, not exact amounts.
- Two boards: monthly (resets) and all-time.

## Transparency

Funding goal bar in-app and on website (e.g. “December server costs: ₹3,000 — 82% covered by 41 supporters”) plus periodic public summary of donations and costs.

## Channels and store policy

Website/GitHub: UPI, GitHub Sponsors. In-app tip jars generally require in-app purchase; verify store policy at submission. Offer one-time and monthly donations.

## Escape hatch

If costs outgrow donations, a low-priced convenience tier (~₹199/year) may be added. Never promise “no paid tier ever”; promise core tracking stays free and data is never sold.

## Open decisions

Final tier thresholds/names; donation channels and fees; contributor badge track; funding-goal presentation.