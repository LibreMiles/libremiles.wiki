# Testing Strategy

Status: decided direction, 20 Dec 2026. Not yet implemented beyond existing unit tests.

## Current state

- 104 unit tests passing (verified 19 Dec 2026), hand-rolled runner: `tsc` compile + `node --test`.
- 10 test files covering wallet logic, Google auth, auth handoff, cloud wallet, debug-log redaction, partner balance observation, and provider parsers (Accor, Air India via partner observation, IndiGo, KrisFlyer, Marriott).
- CI runs typecheck + unit tests. CodeQL, Dependabot, secret scanning enabled 20 Dec 2026.
- Gaps: no component tests, no E2E, no coverage, no lint gate (issue #20), no RLS tests.

## Principles

1. Test what must never break first: parser correctness, member-mismatch rejection, RLS user isolation, expiry date precision, cloud-wallet revision/tombstone sync.
2. Pyramid shape: many unit tests, fewer component tests, thin E2E.
3. Synthetic data only. Sanitised fixtures may be committed; real balances, member IDs, credentials, cookies never enter the repo.
4. Free/open-source tooling only; no paid testing services.
5. Coverage as ratchet on changed files, not vanity targets.

## Layers and tools

| Layer | Tool | Covers |
|---|---|---|
| Unit / logic | Vitest | Wallet logic, expiry engine, provider parsers, cloud sync, auth helpers |
| Component | React Native Testing Library | Screen states (empty/loaded/error), validation, accessibility labels, editor flows |
| Database / RLS | pgTAP with Supabase local | User isolation, editor allowlist gating, RPC rules, feed read functions |
| E2E | Maestro | Critical app flows on emulator/device (YAML, accessibility-tree driven) |
| Static | TypeScript, Biome or ESLint, CodeQL | Types, lint/format, security scanning |
| Visual | Screenshot diffs from design screens | Light/dark regressions |

Notes:
- Vitest replaces the hand-rolled `tsc` + `node --test` runner: faster, TypeScript/ESM native, coverage built in.
- RNTL pairing: if Vitest component setup proves painful, Jest + RNTL for components only is the fallback; avoid two runners if possible.
- Maestro is the mobile equivalent of Playwright (which is web-only). Playwright joins only if a web dashboard is built.
- Detox/Appium rejected: heavier and flakier for this team size.

## Coverage targets

- Pure logic and parsers: 90%+
- Screens via behaviour tests: ~70%
- E2E: 5–8 critical flows only (guest mode, manual add, expiry view, sign-in, sync happy path with fixture data)
- CI gate: coverage on changed files must not drop.

## Parser fixture rules

- Every provider adapter ships sanitised HTML/JSON fixtures with golden tests.
- A parser change without a fixture update fails review.
- Fixtures must contain synthetic balances/member IDs only.

## CI shape

- On PR (target under 5 minutes): typecheck, lint, unit, component, RLS tests against local Supabase.
- Nightly: Maestro E2E on Android emulator, visual regression.
- Per release: manual device matrix — low-end Android, iPhone, large text, VoiceOver/TalkBack pass.
- iOS E2E via TestFlight/manual until public beta.

## Rollout order

1. Vitest migration (keep existing 104 tests green).
2. RLS tests for wallet tables and RPCs.
3. RNTL for top 5 screens.
4. Maestro smoke flows.
5. Coverage ratchet gate in CI.

Each step is roughly one PR. Related: issue #10 (sync health/parser resilience), issue #20 (lint gate).

## Open decisions

- Biome vs ESLint + Prettier.
- Vitest-only vs Jest for components.
- When to add iOS E2E automation.