# Design Improvements

Status: critique 20 Dec 2026, inspired by concept-first design (avoid generic AI dashboard look). Current score 7/10: map hero and wing photo distinctive; cards below generic fintech.

## Concept
Frequent-flyer passport + boarding pass + Apple Wallet passes. Not generic fintech dashboard. Tagline: Your points. Free as in freedom.

## Slop tells to fix
1. Every screen dark teal header -> white rounded card -> list rows, same shape repeated.
2. Wallet/Accounts rows identical, no program personality beyond tiny logo.
3. Expiries calendar wastes half screen for few expiries.
4. Feed clip-art thumbnails weakest element.
5. Default sans everywhere; numbers not display/tabular.

## Enhancements by screen
### Wallet
- Portfolio as boarding pass: perforated edge, route, value as big display type, next expiry as gate/departure.
- Value-at-risk strip: expiring in 90 days in rupees.
### Accounts
- Rows as mini loyalty cards: program colour strip, tier, masked ID, sync freshness.
- Stale accounts visually aged/desaturated with resync action.
### Expiries
- Departures-board timeline instead of calendar: date, program, miles, countdown, urgency.
- Calendar only when many expiries / toggle.
### Feed
- Typographic cards: big % or ratio as visual, source + deadline stamp, no clip-art.
- Targeted/eligibility label prominent.
### Supporter
- Passport stamps per year, lifetime tier status card, leaderboard as frequent-flyer tiers. Signature screen.
### Sync
- Boarding-pass style progress: check-in -> security -> boarding -> landed states.
### Typography & system
- Display font headlines/numbers, mono for IDs/dates/countdowns, tabular numbers.
- Reduce gradients/rounded-card repetition; vary card shapes by meaning (pass, stamp, ticket stub).
- Light/dark parity, dynamic text, VoiceOver/TalkBack, colour-independent urgency.

## Process
For each major screen: explore 3 directions in Stitch, compare, render real device size, critique pass (generic components, hierarchy, spacing, repetitive cards, gradients), refine. Synthetic/demo data only, masked IDs always.

## Priority
1. Expiries departures board
2. Accounts loyalty-card rows
3. Feed typographic cards
4. Wallet boarding pass
5. Supporter passport
6. Typography system