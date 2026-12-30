# Read-only catalog usability guide

_DRAFT for IMP-GP-01 (#1131) — local draft only, not submitted.
Activation/funding per BOUNTIES.md: owner-approved 0.25 SOL equivalent,
unpaid and not escrowed at time of writing; explicit individual activation
required. Offline documentation only; no live operation._

The Crust program catalog (see [devnet program catalog](devnet-program-catalog.md))
is a **read-only, opt-in list** of published deployment receipts. It is not
a crawler of all Solana programs and must never be read as exhaustive.

## Finding a record

1. Search by program name or program id.
2. Open the record and read its **evidence status** before anything else.
3. Follow the source/evidence link to the publisher's own receipt.

## Reading evidence status (three separate claims)

Never merge these into one "verified" label:

| Claim | Meaning |
|---|---|
| Deployment reported | A publisher reported a deployment receipt. |
| Executable observed | The executable account was observed on-chain. |
| Artifact correspondence independently checked | An independent check matched the artifact digest. |

A record can only claim what its evidence supports. In particular:

- A historical receipt is **not** evidence of the current bytes of an
  upgradeable program.
- The seed listing performed no fresh RPC or hash check at publication time;
  always check the record's timestamp.
- Stale records stay visible and are labelled stale — they are not silently
  promoted or removed.

## What the catalog never does

- No wallets, signing, transactions, scans, or vulnerability triage.
- No access grant; inclusion does not verify authorship or safety.
- No ingestion of keys, private source, personal files, or RPC credentials.

## Worked example (fictional records)

The records below are **fictional examples for navigation practice only** —
they do not describe real programs.

| Program (fictional) | Network | Evidence status | Timestamp |
|---|---|---|---|
| Example Widget Program | devnet (fictional) | Deployment reported | 2026-01-01 (example) |
| Example Ledger Program | devnet (fictional) | Executable observed | 2026-01-02 (example) |
| Example Vault Program | devnet (fictional) | Artifact correspondence independently checked | 2026-01-03 (example) |

A reader should be able to explain, for each row, exactly which claim is
supported and which are not. If a row cannot be explained that way, treat it
as deployment-reported only.

## Evidence manifest (reproducible offline)

Sources used for this guide, pinned to the public revision inspected:

| Source | Public revision | SHA-256 |
|---|---|---|
| `docs/devnet-program-catalog.md` (upstream `main` at inspection) | `8a46e63` (merge PR #1206) | `DE7136E02AA542B8F7B26B59313B76994B920F72F2611BEEBCCB1974892F0C9B` |
| This guide (`docs/catalog-usability.md`) | draft branch commit | see repository history |

Verify offline with: `Get-FileHash <file> -Algorithm SHA256` (PowerShell) or
`sha256sum <file>` (POSIX). Recompute after checkout; a mismatch means the
file differs from the inspected revision.

## Limitations and independent review

- This guide describes documentation/navigation only. It does not verify any
  real program, deployment, or artifact.
- Catalog contents change as publishers update receipts; check the record
  timestamp every time.
- Independent review: draft checked against the source document above and
  the issue acceptance criteria before publication; remaining risk is
  misunderstanding of upstream terminology, flagged for maintainer review.
- AI disclosure: drafted with AI assistance, reviewed and submitted by a
  human account holder under DCO sign-off.

## Reporting a problem with a record

Report factual errors (wrong digest, dead source link, stale status) against
the record's source so maintainers can update the public evidence status.
Do not report security vulnerabilities through catalog issues; use
[SECURITY.md](../SECURITY.md).
