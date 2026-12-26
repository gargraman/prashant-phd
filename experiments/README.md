# SPADE-FL experiments (Google Colab)

Experimental validation of SPADE-FL on the public **BODMAS** dataset ([whyisyoung/BODMAS](https://github.com/whyisyoung/BODMAS), Yang et al., DLS 2021) against existing ML detectors. All notebooks run on **Google Colab**. Nothing is meant to run locally. Results and verdicts per paper claim are tracked in [`docs/experiment-results.md`](../docs/experiment-results.md).

## Roadmap (Must-haves, strict order)
| Phase | Work | Milestone | Status |
|---|---|---|---|
| 0 | Run 01–04 with `QUICK=True`, fix bugs, full runs; LightGBM calibration vs BODMAS paper | — | ⏳ waiting for Colab runs |
| 1 | 5 seeds (mean ± std), equal-budget tuning, monthly temporal evaluation (TESSERACT AUT) | — | not started |
| 2 | `05_ember2018`, `06_ember2024` (+ evasive challenge set) | **M1: thesis-ready** | not started |
| 3 | `07_adversarial_pgd`, `08_fmfm_malmem` (CIC-MalMem-2022), `09_eadml_xai_baseline` | **M2: journal-ready** | not started; 09 needs the EADML-XAI paper/spec |

| # | Notebook | Paper claim it tests | Open |
|---|---|---|---|
| 01 | `01_bodmas_baselines.ipynb` | Table 2: baselines (LogReg, RF, XGBoost, LightGBM-EMBER, MLP), random + temporal split | [Colab](https://colab.research.google.com/github/gargraman/prashant-phd/blob/worktree-init-claude-md/experiments/notebooks/01_bodmas_baselines.ipynb) |
| 02 | `02_distilspade_vs_baselines.ipynb` | DistilSPADE classifier (2.3 MB) + McNemar / bootstrap tests vs 01 | [Colab](https://colab.research.google.com/github/gargraman/prashant-phd/blob/worktree-init-claude-md/experiments/notebooks/02_distilspade_vs_baselines.ipynb) |
| 03 | `03_fedmaml_dp_epsilon_sweep.ipynb` | Table 6: FedMAML-DP accuracy vs ε (5 non-IID clients, 500 rounds), plus a check of σ=1.1 ↔ ε=2.0 | [Colab](https://colab.research.google.com/github/gargraman/prashant-phd/blob/worktree-init-claude-md/experiments/notebooks/03_fedmaml_dp_epsilon_sweep.ipynb) |
| 04 | `04_szst_zero_shot.ipynb` | Table 4: zero-shot on 15 held-out families, vs baselines trained on the same seen-only data | [Colab](https://colab.research.google.com/github/gargraman/prashant-phd/blob/worktree-init-claude-md/experiments/notebooks/04_szst_zero_shot.ipynb) |

Links point at branch `worktree-init-claude-md`. After merging, replace it with `main` in the URLs. A private repo needs one-time GitHub authorisation in Colab.

## How to run
1. Open a notebook from the links above. Pick **Runtime → Change runtime type → T4 GPU**.
2. Optional: set `QUICK = True` in the config cell for a ~5-minute end-to-end check, then set it back to `False`.
3. **Run all**. The first notebook mounts Google Drive and downloads BODMAS (~280 MB) into `MyDrive/spade-fl/data/bodmas/`. Later notebooks reuse it.
4. Run **01 before 02**, because 02 loads 01's predictions for the paired tests. 03 and 04 are independent.
5. Results go to `MyDrive/spade-fl/results/<notebook>/` (`metrics.csv`, per-sample `preds_*.npz`). Finished models are cached, so after a Colab disconnect just run all again.

## Scope: what BODMAS can and cannot validate
BODMAS provides **static EMBER features only** (2,381-dim). Malware binaries come only on request, and benign binaries are never released. So:

| SPADE-FL module | Covered here? | Notes |
|---|---|---|
| Classifier / DistilSPADE | ✅ | on EMBER features, not the paper's 844-dim vector |
| FedMAML-DP | ✅ | example-level DP-SGD + first-order MAML (Reptile) |
| SZST zero-shot | 🟡 proxy | feature-space encoder replaces CodeBERT-on-disassembly SIE |
| SIE, packing attack | ❌ | needs malware binaries (request via the BODMAS page) |
| FMFM fileless | ❌ | needs memory data, e.g. CIC-MalMem-2022 |
| TGAN APT | ❌ | needs event streams, e.g. DARPA OpTC / MITRE ATT&CK evals |
| LLM-Narrative | ❌ | needs analyst-written narrative pairs |

## Methodological choices (state these in the thesis)
- **Temporal split** next to the random one. BODMAS has first-seen timestamps, and random splits overstate accuracy under concept drift.
- **Paired significance tests** (McNemar exact + bootstrap 95% CI), because SPADE-FL's Table 2 margins over baselines are under 1 pp.
- **Fair zero-shot baselines**: binary classifiers trained without the held-out families, calibrated to the same 5% FPR.
