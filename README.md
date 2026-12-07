# CAIN-42 algorithmic RSI sealed studies (SIA, RSD, CSP, DG7, XLT, OEC, COV, SEL, MEC, CIC, IFI, LEX, HPX)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

36 OMEGA-ALLOWED sealed bundles copied byte-for-byte from
`clawx-site/evidence/`. Each bundle ships its own verifier. Positives and
negatives are kept; a seal certifies re-verification at sealing time, not
third-party identity.

## Audit it yourself

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-algorithmic-rsi-evidence && cd cain-42-algorithmic-rsi-evidence
python3 -m venv v && v/bin/pip install -r requirements-audit.txt
v/bin/python verify_all.py --full        # run every bundle's verifier (can take several minutes)
v/bin/python verify_all.py               # quick: integrity checks; a skipped verifier shows as PARTIAL, not PASS
```

For each bundle, `verify_all.py` checks the OMEGA seal's Ed25519 signature, recomputes the Merkle root inside that seal, hashes every file, compares all names and bytes with a signed content ledger, and runs the bundle's own verifier on a clean copy. Exit code 0 means every bundle passed; 1 means a check failed; 2 means something was not checked.

**Our own full run: 34 of 36 PASS, 2 FAIL, 0 PARTIAL, 0 UNSUPPORTED, 0 BLOCKED** (`REFERENCE_RESULTS.json`).

| Not a PASS | State | Why |
|---|---|---|
| `rsi-kit-2-2026-11-30` | FAIL | a reviewer kit, not a study: it expects the vendor's clawx-site/evidence directory layout |
| `rsi-reviewer-kit-2026-11-30` | FAIL | a reviewer kit, not a study: it expects the vendor's clawx-site/evidence directory layout |

PASS means the published records are intact and internally consistent. It does not re-run the experiments and is not a third-party review: the seals, ledger, verifiers and this script all come from CAIN-42.

## Bundles

- `blc-blocked-redecision-2026-11-30`
- `blv-blocked-variance-2026-11-30`
- `csp-confirm-to-decide-contrast-2026-11-30`
- `dg7-decision-grade-2026-11-30`
- `hpx-operator-headroom-2026-11-30`
- `ifi-intelligence-feeds-intelligence-2026-11-29`
- `lex-lineage-exchange-2026-11-29`
- `oec-open-ended-composition-2026-11-29`
- `pwr-block-budget-2026-11-30`
- `rsd-rsi-decidability-2026-11-30`
- `rsi-alphabet-expansion-2026-11-30`
- `rsi-ascent-fifth-rung-2026-11-30`
- `rsi-depth-100-2026-12-01`
- `rsi-depth-2c-hybrid-smooth-nonsmooth-2026-12-01`
- `rsi-depth-k3-2026-12-01`
- `rsi-evidence-audit-2026-12-01`
- `rsi-gen-phase2-2026-12-01`
- `rsi-k3-exhaustive-2026-12-01`
- `rsi-k3-oracle-budget-2026-12-01`
- `rsi-kit-2-2026-11-30`
- `rsi-kit-3-2026-11-30`
- `rsi-ninth-rung-2026-11-30`
- `rsi-r6-evidence-2026-12-01`
- `rsi-r6-label-budget-2026-12-01`
- `rsi-reviewer-kit-2026-11-30`
- `rsi-rl2d-powered-2026-12-01`
- `rsi-rung6-mechanistic-2026-12-01`
- `rsi-rungs-2b-validated-rungs-2026-12-01`
- `rsi-rungs-sixth-2026-11-30`
- `rsi-twelfth-independent-2026-12-01`
- `rsi-twelfth-rung-2026-11-30`
- `sia-1-adaptive-allocation-2026-11-30`
- `sia-cr-certify-retire-2026-11-30`
- `sml-2-superorganism-loop-efficiency-2026-12-01`
- `sml-superorganism-loop-2026-11-30`
- `xlt-cross-lineage-transfer-2026-11-30`

## Withheld

None.
