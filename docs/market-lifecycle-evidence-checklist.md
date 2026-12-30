# Fixture-only market lifecycle evidence checklist

_DRAFT for PO-LIFE-01 (#1202) — local draft only, not submitted, activation not requested.
Scope: original offline checklist + synthetic expected-state records for
fixture-only lifecycle stages. No live transactions, funds, or deployment.
0.25 SOL equivalent, unpaid/not escrowed per BOUNTIES.md; deadline 2027-01-06._

## Scope and invariants

- Fixtures only: every record below is synthetic and must stay fictional.
- Invariants: (1) no stage may be marked passed without its evidence item;
  (2) state may only move forward through the listed stages; (3) a failed
  check at any stage blocks all later stages; (4) balances in fixtures are
  unitless example numbers, never real funds.

## Checklist with synthetic expected-state records

| Stage | Check (offline fixture) | Synthetic expected state (fictional) | Evidence item |
|---|---|---|---|
| Init | Market fixture initializes with declared parameters | `state=init, positions=0, balance=0 (units)` | Init receipt (fixture) |
| Updates | Parameter update applies atomically | `state=updated, version=v2` | Update diff (fixture) |
| Deposits | Deposit increases available balance | `balance=+100 units` | Deposit record (fixture) |
| Positions | Position opens against deposited balance | `open_positions=1` | Position record (fixture) |
| Funding | Funding accrual computed offline from fixture inputs | `funding=+3 units (computed, not paid)` | Funding worksheet (fixture) |
| Settlement | Settlement closes position at fixture price | `open_positions=0, balance=103 units` | Settlement record (fixture) |
| Closure | Market closes; no further transitions allowed | `state=closed` | Closure receipt (fixture) |

## Evidence manifest

| Source | Revision | SHA-256 |
|---|---|---|
| `docs/devnet-program-catalog.md` (inspected locally) | upstream `8a46e63` | `DE7136E02AA542B8F7B26B59313B76994B920F72F2611BEEBCCB1974892F0C9B` |

Verify offline: `Get-FileHash <file> -Algorithm SHA256` or `sha256sum <file>`.

## Limitations, review, disclosure

- Fixture semantics only; proves nothing about any live market or deployment.
- Independent review required before submission; any stage semantics that
  conflict with upstream docs must be flagged, not silently adjusted.
- AI disclosure: drafted with AI assistance; human DCO sign-off applies.
