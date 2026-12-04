# e423n-auditor-quorum-2026-11-27

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Who audits the failure? Unanimous-k tolerates k−1 colluders.

| | |
|---|---|
| OMEGA seal | OMEGA-000000588 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-27T15:57:41Z |
| Merkle root | `48e55db701b9e1c58e68a68b14690906e97cca09ce8b4459c5d0cfd0d2bd258c` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NEGATIVE_KNOWLEDGE_AUDITOR_QUORUM_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e423n-auditor-quorum-2026-11-27/`.

## Contents

- `E423N_ACCEPTANCE_REGISTRY.json`
- `E423N_DEVIATIONS.json`
- `E423N_EXTERNAL_REVIEW_STATUS.json`
- `E423N_FINAL_REPORT.md`
- `E423N_LIMITATIONS.md`
- `E423N_MANIFEST.json`
- `E423N_NEXT_PLAN.md`
- `E423N_OMEGA_SEAL.json`
- `E423N_PREREGISTRATION.json`
- `E423N_PREREGISTRATION_FREEZE.json`
- `E423N_PROCESS_DRILL.json`
- `E423N_PUBKEY.pem`
- `E423N_PUBLIC_SUMMARY.md`
- `E423N_RUN_REPORT.json`
- `E423N_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e423n_offline.py`
