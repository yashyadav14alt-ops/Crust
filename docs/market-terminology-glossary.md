# Market terminology glossary (nonfinancial)

_DRAFT for PO-GP-02 (#1127) — local draft only, not submitted, activation not yet requested.
Scope per issue: compare official provider documentation for instrument,
market-session and asset-class terms; publish a traceable nonfinancial
glossary. No prices, trading, market execution or oracle implementation.
0.25 SOL equivalent, unpaid/not escrowed per BOUNTIES.md; deadline 2027-01-06._

> Status: **draft complete pending activation.** Provider comparison below
> is against the official Percolator documentation (accessed 2026-12-30,
> live page, no version pin published there — see manifest).

| Term | Working definition (nonfinancial) | Provider-doc comparison (Percolator official docs) |
|---|---|---|
| Instrument / market | A named market on a venue/cluster, identified by its slab/account in Percolator tooling. | Docs: markets are listed per cluster (`percolator_list_markets`, `/api/markets`); a market decodes to config, oracle state, and engine totals. |
| Market session | The period a venue accepts interaction with a market; on continuous venues this is effectively always-on unless paused/stalled. | Docs note a stalled keeper stalls the market — session availability depends on keeper/oracle liveness, not a trading-hours calendar. |
| Asset class | Grouping by underlying type. | Docs' board API rows name their network and pair test markets with Phoenix perps for the same asset; Pyth feed entitlement lists spot, FX, metal, equity symbols and WTI futures — i.e. classes are feed/underlying categories, not venue terms. |
| Oracle | Mechanism publishing external price data on-chain. | Docs: oracle calls `push_mark`; "fresh" = all three Pyth legs inside 600 s, otherwise EWMA becomes the mark. Mark is pushed by a trusted oracle key (stated gap). |
| Provider | Official source defining terms for its venue (here: Percolator). | This glossary's provider source is rings.percolator.tech/docs. |
| Perpetual (perp) | Permissionless perpetual market instrument on Solana (per docs headline). | Docs describe "permissionless perpetual markets" and perp accounts per market; no trading guidance given here. |
| Index price | Reference price an oracle publishes for a market. | Docs: `percolator_oracle_price` returns "the market's current index price". |

## Evidence manifest (to complete before submission)

| Source | Revision/link | SHA-256 |
|---|---|---|
| `docs/devnet-program-catalog.md` (inspected locally) | upstream `8a46e63` | `DE7136E02AA542B8F7B26B59313B76994B920F72F2611BEEBCCB1974892F0C9B` |
| Official Percolator documentation | https://rings.percolator.tech/docs (live page accessed 2026-12-30; no version pin published on page) | n/a (live web doc; quoted phrases verifiable at URL) |

## Limitations and disclosure

- Terminology only; nothing here is financial advice, a price, or a recommendation.
- Definitions must not be used for trading, execution, or oracle integration.
- AI disclosure: drafted with AI assistance, reviewed/submitted by a human
  under DCO sign-off. Independent review required before submission.
