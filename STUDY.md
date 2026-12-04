# ksr23-trinity-verified-rsi-2026-12-02

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The trinity run with a live model: proposer, verifier, evidence — the model is never the judge.

| | |
|---|---|
| OMEGA seal | OMEGA-000001642 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-02T12:54:18Z |
| Merkle root | `6e348f928af269fe42a27dbeb80317de06fd22bd3b20dce66f944dd6c4c52265` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 23 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr23-trinity-verified-rsi-2026-12-02/`.

## Contents

- `CAIN42_KSR23_CLAIM_EVIDENCE_MATRIX.json`
- `CAIN42_KSR23_REPRODUCTION_GUIDE.md`
- `CAIN42_KSR23_TRINITY_VERIFIED_RSI.json`
- `CAIN42_KSR23_TRINITY_VERIFIED_RSI.md`
- `CAIN42_KSR23_TRINITY_VERIFIED_RSI.pdf`
- `KSR23_ALGORITHM_REGISTRY.json`
- `KSR23_API_CALLS.jsonl`
- `KSR23_COST_LEDGER.json`
- `KSR23_FINAL_VERIFICATION.json`
- `KSR23_FREEZE.json`
- `KSR23_HYPOTHESES.json`
- `KSR23_NEGATIVE_RESULTS.json`
- `KSR23_PREREGISTRATION.md`
- `KSR23_REPORT.json`
- `KSR23_REPORT.md`
- `KSR23_RESULTS.json`
- `KSR23_TRACK2_LIVE_CLAUDE.json`
- `KSR23_TRINITY_SELF_AUDIT.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBKEY.hex`
- `SIGNATURE.json`
- `verify_ksr23_offline.py`
