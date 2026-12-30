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

## Reporting a problem with a record

Report factual errors (wrong digest, dead source link, stale status) against
the record's source so maintainers can update the public evidence status.
Do not report security vulnerabilities through catalog issues; use
[SECURITY.md](../SECURITY.md).
