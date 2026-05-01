# RWTS Trust Score Methodology

The published methodology behind every Trust Score served by [api.rwtokenspace.com](https://api.rwtokenspace.com).

This repository is **public** for the same reason credit-rating methodologies should be public: a score is only as defensible as the criteria behind it.

## Versions

| Version | Published | Status | Document |
|---|---|---|---|
| 1.0.0 | 2026-04-01 | Current | [PDF](versions/v1.0.0/RWTS-Trust-Score-Methodology-v1.0.0.pdf) · [JSON model](versions/v1.0.0/methodology.json) |

## At a glance

The Trust Score is computed from six dimensions, summed to a 0-100 composite:

| Dimension | Max points |
|---|---:|
| Asset Backing Quality | 25 |
| Proof of Reserves and Verification | 20 |
| Redeemability | 15 |
| Audit and Security | 15 |
| Regulatory and Legal Standing | 15 |
| Track Record | 10 |

Every asset is also assigned a tier:

- **T1** — Physically-Backed RWA
- **T2** — Treasury and Fiat-Backed
- **T3** — Secured DeFi
- **T4** — Synthetic and Structured

## Governance

- **Quarterly review cadence** plus material-event triggers (security incident, regulatory change, structural change, audit completion).
- **Methodology Council** — JB (chair) + technical cofounder + at least one external expert per session.
- **Independence** — RWTS does not accept payment from issuers for favorable scores. Disclosed commercial relationships do not influence Trust Scores.
- **Disputes** — issuers may submit evidence to research@realworldtokenspace.com.

## Disclaimer

The RWTS Trust Score is an analytical framework, not financial advice. It does not predict future performance, guarantee returns, or constitute a recommendation to buy, sell, or hold any asset.

## License

Methodology text and rubric: CC BY-NC-SA 4.0 (cite RWTS, no commercial reuse without license, share-alike).
JSON model: MIT.

---

For the full methodology document, see [`versions/v1.0.0/RWTS-Trust-Score-Methodology-v1.0.0.pdf`](versions/v1.0.0/RWTS-Trust-Score-Methodology-v1.0.0.pdf).
