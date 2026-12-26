# SPADE-FL — independent experimental validation (results tracker)

Results of re-implementing SPADE-FL from the paper and comparing it with existing ML detectors on public datasets. Notebooks: [`experiments/`](../experiments/README.md).

**Rules for this file**
- "Ours" numbers come **only** from actual Colab runs (pasted outputs / `metrics.csv`). An empty cell means not run yet.
- Paper numbers are verbatim from `Paper-phd.docx`.
- **Verdict:** *supported* = SPADE-FL-lite beats the tuned baselines with McNemar p < 0.05 across seeds; *tied* = no significant difference; *not supported* = worse, or the claim fails to reproduce; *pending* = not run.
- Tables report mean ± std over 5 seeds once Phase 1 lands. Before that, single-seed numbers are marked `(1 seed)`.

## Status

| Phase | Scope | Status |
|---|---|---|
| 0 | Prove the harness: 01–04 `QUICK=True` on Colab, then full runs; LightGBM calibration vs BODMAS paper | ⏳ waiting for Colab runs |
| 1 | 5 seeds, equal-budget tuning, monthly temporal evaluation (AUT) | not started |
| 2 → **M1 (thesis-ready)** | EMBER2018, EMBER2024 (+ challenge set) | not started |
| 3 → **M2 (journal-ready)** | PGD-20, FMFM on CIC-MalMem-2022, EADML-XAI baseline | not started |

## 1. Detection on standard benchmarks (paper Table 2)

| Model | BODMAS acc | BODMAS FPR | EMBER acc | Source |
|---|---|---|---|---|
| EADML-XAI (paper) | 98.7% | 1.2% | 97.9% | paper |
| SPADE-FL (paper) | 99.1% | 0.8% | 98.5% | paper |
| LogisticRegression | | | | notebook 01 / 05 |
| RandomForest | | | | notebook 01 / 05 |
| XGBoost | | | | notebook 01 / 05 |
| LightGBM-EMBER | | | | notebook 01 / 05 |
| MLP | | | | notebook 01 / 05 |
| DistilSPADE-lite (ours) | | | | notebook 02 |

Temporal split (drift), random → temporal accuracy drop per model: *pending*.
Head-to-head (McNemar / bootstrap CI vs each baseline): *pending*. **Verdict:** pending.

## 2. Privacy–utility trade-off, FedMAML-DP (paper Table 6)

| ε | paper σ | paper acc | ours σ (calibrated) | ours acc | ours gap vs no-DP |
|---|---|---|---|---|---|
| 0.5 | 3.2 | 95.1% | | | |
| 1.0 | 1.7 | 97.3% | | | |
| 2.0 | 1.1 | 98.0% | | | |
| 4.0 | 0.7 | 98.6% | | | |
| 8.0 | 0.4 | 98.9% | | | |
| ∞ | 0.0 | 99.1% | — | | 0 |

Claim check, the ε that σ = 1.1 over 500 rounds actually gives under our sampling rate: *pending*. **Verdict:** pending.

## 3. Zero-shot on unseen families (paper Table 4)

| Method | Zero-shot detection | Benign FPR | Source |
|---|---|---|---|
| SPADE-FL SZST (paper) | 84.2% | 5% (calibrated) | paper |
| EADML-XAI (paper) | N/A | — | paper |
| SZST feature-space proxy (ours) | | | notebook 04 |
| LightGBM-EMBER, seen-only training | | | notebook 04 |
| XGBoost, seen-only training | | | notebook 04 |
| MLP, seen-only training | | | notebook 04 |

Paper 5-shot reference: SPADE-FL 93.8% vs EADML-XAI 91.3% (not measured yet). **Verdict:** pending.

## 4. Adversarial robustness, PGD-20 (paper Table 5) — Phase 3
Paper: SPADE-FL 95.8% vs EADML-XAI 94.2%. Ours: *pending* (notebook 07).

## 5. Fileless / memory-based detection (paper Table 3) — Phase 3
Paper: SPADE-FL 96.3% vs EADML-XAI 63.7% on the authors' MemScanner dataset. Ours: *pending* (notebook 08, CIC-MalMem-2022, leave-one-family-out).

## 6. Not covered by public data
SIE semantic embeddings and the packing attack (need binaries), TGAN APT correlation (needs event streams), LLM-Narrative (needs analyst-written pairs). See the scope table in `experiments/README.md`.
