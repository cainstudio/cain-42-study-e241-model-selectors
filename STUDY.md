# e241-model-selectors-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000179 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T01:44:16Z |
| Merkle root | `3bb3d6163e69f5217ff8a888b7a74dc2ffa6a1f6e0dd17bd7c43ac93ea50ee73` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e241-model-selectors-2026-11-25/`.

## Contents

- `E241_ACCEPTANCE_REGISTRY.json`
- `E241_API_LEDGER.jsonl`
- `E241_FINAL_REPORT.md`
- `E241_LIMITATIONS.md`
- `E241_MANIFEST.json`
- `E241_MODEL_OUTPUTS_COMMITMENT.json`
- `E241_NEXT_RESEARCH_PLAN.md`
- `E241_OMEGA_SEAL.json`
- `E241_PREREGISTRATION.json`
- `E241_PREREGISTRATION_FREEZE.json`
- `E241_PUBLIC_SUMMARY.md`
- `E241_RUN_REPORT.json`
- `E241_SALTS_REVEALED.json`
- `E241_SELECTOR_COMMITMENTS.json`
- `E241_SELECTOR_REPORT.md`
- `E241_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `verify_e241_offline.py`
