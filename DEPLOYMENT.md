# FairDraw — Deployment & E2E Test Report

- Network: GenLayer Studio (chain 61999)
- Contract: `0x14416EfcfDDcF687341A540bA0FEEB5148424093`
- Explorer: https://explorer-studio.genlayer.com/address/0x14416EfcfDDcF687341A540bA0FEEB5148424093
- Deployer: `0x48f184B730989c9aB1373a795876E03fB4a30974` (test GEN only)
- Date: 2026-12-14

## End-to-end run (all transactions decided/accepted)

| Step | Tx |
|---|---|
| deploy | `0xa5a6b12b0d6206a99acfc95793bfee469ebb80150716bc3895995a5ed9d5a02b` |
| create_draw | `0x7e583196e01fe5f0400f9352955442f9fa47147ae5b88662bbbc280887bcc6a7` |
| submit_entry ×3 | `0xe048d7a9…`, `0xea9b724b…`, `0xf9205490…` |
| adjudicate_entry ×3 | `0x976854e6…`, `0x0806f8b4…`, `0x26abcbf0…` |
| pick_winner | `0xe84ebe1bbf412b8e975783a82dd8b5b890fef6e3858ed2c11f4ef89475d4cbe1` |

## Verdicts (real LLM adjudication, validator consensus)

- `@alice_builds` — **eligible** (high): follow stated, exact #FairDraw quoted,
  handle attributed, evidence page fetched live.
- `@bob_bots` — **ineligible** (high): 0 of 4 rules demonstrated.
- `@carol_codes` — **eligible** (high): rule-by-rule reasoning stored on-chain.
- Winner from revealed seed + eligible list `[entry-1, entry-3]`: **@alice_builds**.

Reproduce: `~/workspace/genlayer/venv/bin/python scripts/deploy_and_test.py`
(fee estimation via `estimate_transaction_fees[_for_write]` is required on
Studio, otherwise `FeesDistributionMissing`). Raw run data: `test-run.json`.

Note: a first deployment (`0x97598A80…D814f`) was superseded after tightening
the adjudication prompt — its LLM correctly rejected all 3 entries because the
placeholder evidence page could not substantiate the rules, which validated
that the judge is strict rather than rubber-stamping.
