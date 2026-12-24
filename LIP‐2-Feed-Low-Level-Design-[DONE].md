# Feed Low-Level Design — Technical Specification

> Companion doc: [Feed design](Feed-Design) — product spec. This document is the
> engineering blueprint: data models, ranking algorithm, API contracts,
> client architecture, caching, notifications and rollout plan.

## 1. Scope & goals

Replace the static prototype in
[`FeedScreen.tsx`](https://github.com/LibreMiles/libremiles/blob/main/apps/mobile/src/screens/FeedScreen.tsx)
with a ranked, personalised card feed:

- **Phase 1 (client-only):** ranked cards computed on-device from existing
  wallet data — expiry alerts, best redemption, goal progress, balance
  milestones. No backend changes.
- **Phase 2 (backend):** curated offers feed (transfer bonuses, limited-time
  offers), sweet-spot catalogue, dismissals/snoozes persisted server-side.
- **Phase 3:** push notifications, A/B ranking weights, analytics feedback loop.

Non-goals: scraping partner sites, real-time availability search, booking.

## 2. Current state (what exists today)

| Piece | Location | Notes |
|---|---|---|
| Feed UI | `apps/mobile/src/screens/FeedScreen.tsx` | Static sections, hardcoded sample data, inline add-wallet form |
| Wallet types | [`types/wallet.ts`](https://github.com/LibreMiles/libremiles/blob/main/apps/mobile/src/types/wallet.ts) | `WalletItem { id, providerId, providerName, balance, status, syncError?, lastSyncedAt }` |
| Providers | [`data/providers.ts`](https://github.com/LibreMiles/libremiles/blob/main/apps/mobile/src/data/providers.ts) | Static provider catalogue with categories |
| Navigation | Expo Router, tab-based | Feed is a tab; deep links via `libremiles://feed/<cardId>` |

Gaps: no expiry dates on `WalletItem`, no valuations, no offers data, no
ranking, no card abstraction, no persistence for dismissals.

## 3. Data models

### 3.1 Wallet extension

```ts
// types/wallet.ts — additive changes only
export interface WalletItem {
  id: string;
  providerId: string;
  providerName: string;
  balance: number;
  status: 'connected' | 'manual' | 'error';
  syncError?: string;
  lastSyncedAt: string; // ISO 8601
  // NEW (Phase 1)
  expiresAt?: string;        // ISO date of next expiring tranche
  expiringAmount?: number;   // points in that tranche (default: balance)
  lastActivityAt?: string;   // for activity-based expiry programs
}
```

### 3.2 Program catalogue (static, versioned in app; server-driven in Phase 2)

```ts
// data/programs.ts
export interface Program {
  id: string;                       // 'krisflyer', 'hdfc-rewards', …
  name: string;
  category: 'airline' | 'hotel' | 'bank' | 'ota';
  valuationPaise: number;           // ₹ value per point × 100 (integer money)
  expiry: ExpiryRule;
  transferPartners: TransferPartner[];
}

export type ExpiryRule =
  | { kind: 'fixed'; months: number }          // points die N months after earning
  | { kind: 'activity'; months: number }       // any activity resets the clock
  | { kind: 'never' };

export interface TransferPartner {
  toProgramId: string;
  ratio: number;          // 1 = 1:1, 0.5 = 2:1
  minTransfer: number;
  transferDays: [number, number]; // [min, max]
}
```

Money is always integer paise. Valuations are editorial, reviewed monthly;
store `valuationUpdatedAt` and surface "valued at ₹X/pt" in card detail.

### 3.3 Offers (Phase 2, server)

```ts
export interface Offer {
  id: string;
  kind: 'transfer_bonus' | 'limited_time' | 'status_challenge';
  title: string;
  sourceProgramId?: string;   // for transfer bonuses
  destProgramId?: string;
  bonusPct?: number;          // 30 = +30%
  maxBonusPoints?: number;
  startsAt: string;
  endsAt: string;
  ctaUrl: string;
  termsUrl?: string;
  status: 'draft' | 'live' | 'expired';
}
```

### 3.4 Sweet spots (Phase 2, server; seed static in Phase 1)

```ts
export interface SweetSpot {
  id: string;
  programId: string;
  title: string;              // 'DEL → LHR business class'
  pointsRequired: number;
  cashValuePaise: number;     // typical cash fare
  route?: { from: string; to: string; cabin: 'economy' | 'premium' | 'business' | 'first' };
  guideUrl?: string;
}
```

### 3.5 Feed card (the unit the UI renders)

Cards are **generated**, never stored. Generation is a pure function of
(wallet, catalogue, offers, sweet spots, goals, dismissals, now).

```ts
// feed/types.ts
export type CardKind =
  | 'expiry_alert' | 'transfer_bonus' | 'limited_offer'
  | 'best_redemption' | 'goal_progress' | 'balance_milestone'
  | 'sweet_spot' | 'program_spotlight' | 'starter_guide' | 'welcome';

export interface FeedCard {
  id: string;                 // deterministic: `${kind}:${subjectId}` — stable across refreshes
  kind: CardKind;
  programId?: string;
  title: string;
  body: string;
  valuePaise?: number;        // ₹ value at stake, for ranking + display
  expiresAt?: string;         // drives urgency + countdown UI
  cta: { label: string; action: CardAction };
  secondaryCta?: { label: string; action: CardAction };
  score: number;              // filled by ranker
  generatedAt: string;
}

export type CardAction =
  | { type: 'navigate'; route: string }        // expo-router path
  | { type: 'open_url'; url: string }
  | { type: 'snooze'; days: number }
  | { type: 'dismiss' };
```

Deterministic IDs matter: analytics, dismissals and push deep-links all key
off `card.id`, and re-generation must not resurrect a dismissed card.

## 4. Ranking algorithm

```
score = urgency × relevance × valueFactor × freshnessDecay
```

| Factor | Definition | Range |
|---|---|---|
| `urgency` | `expiresAt` within 7d → 1.0; 30d → 0.8; 90d → 0.5; none/>90d → 0.3. Linear interpolation between anchors. | 0.3–1.0 |
| `relevance` | Holds program → 1.0; holds a transfer source for it → 0.6; holds neither → 0.25 (discovery). Welcome/starter cards: 1.0 for empty wallet, 0 otherwise. | 0–1.0 |
| `valueFactor` | `0.5 + 0.5 × min(1, log10(valuePaise/100 + 1) / 5)` — ₹100 → ~0.7, ₹1L → 1.0. Log scale so whale balances don't drown the feed. | 0.5–1.0 |
| `freshnessDecay` | `0.9 ^ daysSinceFirstShown` for non-urgent cards; urgent cards (≤30d) never decay. | ≤1.0 |

Post-rank rules (applied in order):

1. Drop dismissed cards (30-day suppression) and snoozed cards (until snooze
   expiry; expiry alerts max 3 snoozes, then pinned).
2. Diversity: max 2 cards per `kind` in top 10; no adjacent same-kind cards
   (swap with next eligible).
3. Cap feed at 30 cards; paginate render with `FlatList` windowing.
4. Empty wallet: force order welcome → quick-add → generic offers → guides.

Weights live in a single `feed/rankingConfig.ts` so Phase 3 A/B tests swap
config, not code. Unit-test the ranker with fixture wallets (empty, single
program, whale, expiring-soon) — it's pure, so tests are cheap and fast.

## 5. Card generators

One generator per kind, each `generate(ctx: FeedContext): FeedCard[]`:

| Generator | Input | Emits when |
|---|---|---|
| `expiryAlerts` | wallet + `ExpiryRule` | `expiresAt` ≤ 90d away (or computed from `lastActivityAt` + rule) |
| `transferBonuses` | offers × wallet | offer live AND user holds source program; body shows maths on user's balance, capped at `maxBonusPoints` |
| `limitedOffers` | offers × wallet | offer live; relevance-ranked |
| `bestRedemptions` | sweet spots × wallet | `balance ≥ 0.9 × pointsRequired` ("almost there" copy at 90–99%) |
| `goalProgress` | goals × wallet | goal exists; milestone copy at 25/50/75/90/100% |
| `balanceMilestones` | wallet | balance crossed a round threshold since last open (persist last-seen balances) |
| `sweetSpots` | catalogue | discovery; filtered to held/transferable programs first |
| `spotlights` / `guides` | editorial | always eligible, low relevance unless empty wallet |

Generators must be side-effect free and fast (<5ms total for 50 programs);
all I/O happens before generation, in the data layer.

## 6. Client architecture

```
apps/mobile/src/
  feed/
    types.ts            # FeedCard, CardKind, FeedContext
    ranking.ts          # score + post-rank rules (pure)
    rankingConfig.ts    # weights
    generators/         # one file per card kind
    useFeed.ts          # hook: data → generate → rank → cards
    FeedCardView.tsx    # renders by kind; shared chrome (icon, accent, CTAs)
    cards/              # per-kind body components if they diverge
  screens/FeedScreen.tsx  # FlatList of FeedCardView + pull-to-refresh
```

- `useFeed` subscribes to wallet store + offers query; memoises on inputs;
  regeneration is synchronous and cheap, so no loading spinner after first
  paint — cached cards render instantly, then re-rank in place.
- Pull-to-refresh re-fetches wallet + offers, then regenerates.
- Card actions dispatch through one handler: navigate / open URL / snooze /
  dismiss (optimistic local update + server sync in Phase 2).
- Accessibility: each card is one focusable element with title+body as the
  label; countdowns use `accessibilityLiveRegion="polite"` sparingly (only
  on focus, never auto-announcing).

## 7. API contracts (Phase 2)

```
GET  /v1/feed/offers            → { offers: Offer[], fetchedAt }
GET  /v1/feed/sweet-spots       → { sweetSpots: SweetSpot[], fetchedAt }
GET  /v1/programs               → { programs: Program[], version }
POST /v1/feed/dismissals        { cardId, kind, programId?, action: 'dismiss'|'snooze', snoozeDays? }
GET  /v1/feed/dismissals        → { dismissals: Dismissal[] }
```

- Offers/sweet-spots/programs are public catalogue data: CDN-cacheable,
  `Cache-Control: public, max-age=3600`, ETag revalidation from the client.
- Dismissals are per-user, auth required, last-write-wins.
- Admin curation: simple internal CRUD over the offers table (status
  draft → live); no scraper in v1. Every live offer needs `endsAt` —
  open-ended offers are not allowed, because urgency is the product.

## 8. Caching & offline

| Data | Store | TTL / policy |
|---|---|---|
| Wallet | Existing local store | Render immediately, refresh on open |
| Offers / sweet spots / programs | AsyncStorage + ETag | 1h fresh; stale-while-revalidate; show "updated Xh ago" if >24h stale |
| Dismissals | Local first, sync queue | Applied instantly offline |
| Generated cards | Memory only | Regenerated from inputs; never persisted (avoids stale-score bugs) |

Feed must never render blank offline: worst case it shows last-known cards
with a staleness label.

## 9. Notifications (Phase 3)

Server-side job (hourly) reuses the same generator+ranker logic over stored
wallets (shared TS package or ported rules — decide at Phase 3 kickoff):

- Triggers: expiry ≤30d (once at 30d, once at 7d), transfer bonus ending ≤48h
  on a held program, goal reached.
- Caps: max 2 pushes/week/user, quiet hours 22:00–08:00 IST, per-kind opt-out.
- Payload deep-links to `libremiles://feed/<cardId>`; client scrolls to and
  highlights the card.
- Dedupe by `(userId, cardId, trigger)` — never send the same alert twice.

## 10. Analytics

Events (all with `cardId`, `kind`, `programId`, `position`, `score`):

- `feed_viewed` (card count, wallet size bucket)
- `card_impression` (≥50% visible ≥1s), `card_tapped`, `card_dismissed`,
  `card_snoozed`
- `expiry_saved` — balance redeemed/extended within 14d of an expiry alert tap
  (north-star trust metric)

Ranking weight changes require before/after CTR-by-kind comparison; no
weight ships on vibes.

## 11. Testing

- **Unit:** ranker + each generator with fixture contexts (empty wallet,
  expiring in 3d, whale balance, dismissed/snoozed cards, diversity rules).
- **Snapshot:** card rendering per kind, light/dark, large text.
- **Contract:** offers/sweet-spots API schema validated in CI against the
  shared types.
- **Manual QA checklist:** empty wallet, one program, expired offer not
  shown, countdown correctness across timezone change, offline cold start.

## 12. Rollout

| Phase | Ships | Gate |
|---|---|---|
| 1 | Client-only ranked feed (expiry, best redemption, goals, milestones) behind `feed_v2` flag | Internal + 10% → full |
| 2 | Offers/sweet-spots API + admin curation + dismissal sync | Offers table seeded with ≥10 live offers |
| 3 | Push notifications + A/B ranking | Push opt-in rate + CTR baseline from Phase 2 |

Feature-flag every phase; the static feed remains the fallback until Phase 1
metrics (cards tapped/session, D7 retention) beat it.

## 13. Open questions

- Shared ranking code between client and notification job: monorepo package
  vs. duplicated rules with contract tests?
- Where do goals live — feed, wallet tab, or their own surface? (Affects
  `goalProgress` CTA route.)
- Valuation governance: who signs off monthly `valuationPaise` changes?
- Manual balance entry: how do we get `expiresAt` for manual programs —
  ask the user, infer from rule + `lastActivityAt`, or skip expiry alerts?
