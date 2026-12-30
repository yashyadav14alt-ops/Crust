# Market terminology glossary (nonfinancial)

_DRAFT for PO-GP-02 (#1127) — local draft only, not submitted, activation not yet requested.
Scope per issue: compare official provider documentation for instrument,
market-session and asset-class terms; publish a traceable nonfinancial
glossary. No prices, trading, market execution or oracle implementation.
0.25 SOL equivalent, unpaid/not escrowed per BOUNTIES.md; deadline 2027-01-06._

> Status: **incomplete draft.** Definitions below are working notes from
> in-repository sources only. The provider-documentation comparison column
> is pending verification against official provider docs (exact revisions/
> links to be pinned in the evidence manifest before submission).

| Term | Working definition (nonfinancial) | Provider-doc comparison |
|---|---|---|
| Instrument | A named, tradable unit defined by a venue/provider (e.g. a perp market identified by its symbol + venue). | Pending |
| Market session | The time window during which a venue accepts orders for an instrument; may be continuous or scheduled. | Pending |
| Asset class | A grouping of instruments by underlying type (e.g. crypto, equity-linked) used for risk/reporting categories. | Pending |
| Oracle | A mechanism that publishes external data (such as prices) for on-chain consumption; this glossary does not describe implementation. | Pending |
| Provider | The official source whose documentation defines a term for its venue. | Pending |
| Perpetual (perp) | An instrument type without expiry, kept near an underlying reference by a funding mechanism (definition only; no trading guidance). | Pending |

## Evidence manifest (to complete before submission)

| Source | Revision/link | SHA-256 |
|---|---|---|
| `docs/devnet-program-catalog.md` (inspected locally) | upstream `8a46e63` | `DE7136E02AA542B8F7B26B59313B76994B920F72F2611BEEBCCB1974892F0C9B` |
| Official provider documentation | **pending — must pin exact revisions/links** | pending |

## Limitations and disclosure

- Terminology only; nothing here is financial advice, a price, or a recommendation.
- Definitions must not be used for trading, execution, or oracle integration.
- AI disclosure: drafted with AI assistance, reviewed/submitted by a human
  under DCO sign-off. Independent review required before submission.
