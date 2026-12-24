# LIP-4: Design improvements

**Status: In progress.** This is the design proposal, not a release announcement. The implementation and screenshot review live in the app repository.

## Design direction

A frequent-flyer wallet, not a generic finance dashboard. Keep the map and the editorial wing photography where they help set the scene. Use boarding passes for summaries, a departures board for dates, and passport stamps for milestones. Keep everyday controls familiar: Wallet, Feed, Expiries, and Profile stay in the same places.

The first screenful should answer three questions: **What do I have? What needs attention? What can I do next?** If a travel metaphor makes the answer harder to find, keep the plain label and drop the decoration. Reserve display type for headings and key numbers, use tabular digits for values and dates, and keep body text readable.

## Changes by screen

| Screen | Direction | Guardrails |
| --- | --- | --- |
| **Wallet** | A boarding-pass summary with estimated portfolio value, next expiry, and 90-day value at risk. The next-expiry action should add amount, urgency, or a route to review rather than simply repeat the date. | Show INR only for priced balances with a known day in the next 90 days. Disclose excluded unpriced or imprecise entries, and distinguish an unknown subtotal from a genuine zero. Keep value history easy to reach. |
| **Accounts** | Compact loyalty cards with a program accent, balance and unit, tier when known, and sync freshness. Put a useful action near an account that needs attention. | Mask IDs in visible and screen-reader text. Distinguish stale, unknown, and manually managed accounts. Offer resync only when that program and device actually support it; never make a stale card hard to read. |
| **Expiries** | Default to a compact chronological departures board. Show date or month, program, amount, and an explicit countdown or urgency label. Keep a calendar as an optional view rather than the default. | Never turn month-only data into a day or countdown. Give accounts with unknown dates a separate, actionable section. Handle empty, overdue, urgent, and crowded views without relying on colour alone. |
| **Feed** | Give real rates and ratios typographic weight, with nearby source, deadline, and eligibility. Use clean text-led list rows rather than stock clip art. | Keep editorial qualifiers such as “up to.” Do not infer an offer rate, eligibility, or deadline from incomplete data. Keep the full headline intelligible to assistive tech without repeating the figure visually; keep search and filters discoverable. |
| **Supporter** | A passport for annual stamps and lifetime tiers. Keep it secondary to the wallet's everyday tasks. | Until funding rules and data exist, use a plainly labelled sample. No live-looking donor names, ranks, or tiers. A real leaderboard needs a separate decision on consent, visibility, and privacy. |
| **Sync** | A ticket-style route for connecting, user verification, reading/saving, and a clear completion receipt. Always show what the user should do next. | Map each milestone to actual sync state. Say “Landed” only after a balance is saved. Keep failure, verification, retry, and cancellation explicit; never imply an unsupported platform can sync or change partner authentication. |

## Acceptance and rollout

1. **Start with the everyday paths:** Expiries, Accounts, and Wallet. Then apply the same hierarchy to Feed and Sync. Treat the supporter concept as separate from any launch of funding or a live leaderboard.
2. **Review at phone size:** Compare plausible directions for a major layout before polishing it. Use Stitch when helpful, not as a substitute for testing the running app. Keep the strongest choice and record why; do not add new visuals just to make every screen look different.
3. **Prove every visual change:** Put labelled before/after screenshots in the repository handbook using the same synthetic inputs, screen size, theme, and relevant state. Cover light and dark, plus empty or incomplete data and long text where they affect the design. Label browser, simulator, and physical-device evidence separately. No real credentials, donor data, or unmasked IDs.
4. **Check use, not just appearance:** Validate touch targets, large text and wrapping, reading order, accessible labels, contrast, and non-colour status signals. Before release, exercise the changed flows on iOS and Android with VoiceOver and TalkBack as applicable; web screenshots do not satisfy those checks.

Out of scope: new partner integrations, automatic transfers, changes to wallet sync or valuation rules, and live funding or donor rankings.
