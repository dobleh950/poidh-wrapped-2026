# poidh Wrapped 2026 — your year in proofs, with receipts

Type any wallet or ENS name and get its 2026 poidh year in review: bounties created/funded,
claims submitted/won, ETH contributed and earned, a data-driven persona, month-by-month timeline,
percentile rank against 798 real wallets (denominators shown), Pic of the Year, story slides,
a downloadable 1200×675 share card, two-wallet compare — and **every number clicks through to
its receipts**: the actual bounties and claims, linked to poidh.xyz and the block explorer.

Live: https://dobleh950.github.io/poidh-wrapped-2026/
Built for the [Build poidh Wrapped 2026 bounty](https://poidh.xyz/base/bounty/1592).

## How the data is pulled and counted
- Wallet data: poidh's public JSON at `poidh.xyz/account/[address]/data` (CORS-open, read-only).
- Each accepted claim is priced live from `poidh.xyz/[chain]/bounty/[id]/data` (`amount` = pot).
- Only activity with `createdAt` in calendar 2026 (UTC) counts; chains covered: Ethereum, Arbitrum, Base.
- Contributed = sum of `relationship.contributionAmount` on 2026 ETH bounties created/funded.
- Earned = sum of pots of bounties where a 2026 claim `isAccepted`. Degen activity counts toward
  activity stats, never into ETH totals.
- Percentile: open snapshot `data/dataset.json` (2026-12-14) crawled from public JSON for Base
  bounties #1300–#1599 — 798 wallets with claims/wins/created counts. Base-only, labelled as such.
- ENS resolves via the public ENS Ideas API; raw addresses always work.
- No sign-up, no wallet connection, no signatures, no seed phrases, no fund movement. Ever.

## Run locally
Any static server: `python3 -m http.server` then open `index.html`. No build step, no dependencies.

MIT licensed.
