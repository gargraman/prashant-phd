# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A PhD research repo. It holds:

- `Paper-phd.docx` — the **source of truth**: the PhD paper *"Design and Evaluation of an AI-Based Framework for Endpoint Malware Detection"* (Prashant Kumar, Dr. Jimmy Singla, Lovely Professional University), proposing the **SPADE-FL** framework.
- `docs/SPADE-FL-Explained.md` — a derived, plain-language explainer + critical review of the paper, with mermaid diagrams.
- `experiments/notebooks/*.ipynb` — Colab notebooks that validate SPADE-FL on the BODMAS dataset against existing ML baselines. See `experiments/README.md` for run order, scope and the Colab links.

## Experiments: Colab only

- **Never execute anything locally** (no training, smoke tests, data processing or notebook conversion). All runs happen on Google Colab. Author `.ipynb` files directly and let the user run them, then read the outputs they paste back. There is no local test/lint/build step.
- Notebooks are self-contained, and each one repeats the setup/download/split cells on purpose. Keep the split code **identical** across 01–03 (same `SEED`, `TEST_FRAC`, `train_test_split` call), because notebook 02 pairs its predictions with 01's by test index.
- Data and results live in Google Drive (`MyDrive/spade-fl/{data,results}`) and are gitignored. Every training loop caches per-model results as JSON so a Colab disconnect only needs a re-run.
- Notebook code uses single-quoted Python strings only, which keeps the hand-written notebook JSON free of escapes.
- Commit and push only as `gargraman <r.m.garg@gmail.com>`, using gargraman's gh token.
- Work follows the phased roadmap in `experiments/README.md` (Phases 0→3, Must-haves only, strict order; M1 = thesis-ready, M2 = journal-ready). Don't start a phase before the previous one is verified on Colab.
- `docs/experiment-results.md` is the results tracker. Fill "ours" cells **only** from Colab outputs the user pastes back, never from expectations. Mark a paper claim *supported* only if SPADE-FL-lite beats the tuned baselines with McNemar p<0.05 across seeds.
- With every change, update the README roadmap/scope tables, the results tracker, this file (if conventions change) and the PR checklist together.

Any new docs (summaries, reviews, slides, diagrams) are derived from the `.docx` and belong under `docs/`.

## Reading the paper

The `.docx` is binary. Extract text with macOS's built-in `textutil` (pandoc is not installed):

```sh
textutil -convert txt -stdout Paper-phd.docx                      # full text
textutil -convert txt -stdout Paper-phd.docx | grep -n '^Table'   # locate Tables 1–7
```

Note the extracted text keeps PDF-style hyphenation artifacts (e.g. `EM-BER`, `im-provement`) — search for fragments, not exact hyphenated words.

## Paper structure (for orientation)

SPADE-FL = six modules, each mapped one-to-one to a research gap, with **EADML-XAI** (the same authors' prior work) as the baseline:

| Module | Gap it targets |
|---|---|
| SIE (CodeBERT contrastive semantic embeddings) | polymorphism |
| FMFM (64 memory-forensic features) | fileless malware |
| FedMAML-DP (federated meta-learning, DP ε=2.0) | private cross-org training — offline/training only, not on the inference path |
| SZST (prototype retrieval over SIE embeddings) | zero-shot families |
| TGAN (72h temporal graph attention) | APT correlation |
| LLM-Narrative (QLoRA Llama-3-8B) | analyst explainability |

Inference: classic (312) + SIE (128) + FMFM (64) + TGAN (340) features form an 844-dim vector fed to the DistilSPADE classifier; its score is then combined with SZST/TGAN/FMFM scores by a fixed-weight Decision Fusion (`sf = .5sc + .2sz + .2st + .1sm`) and routed by thresholds (>0.88 quarantine, 0.55–0.88 Tier-1, <0.55 watch). Results live in Tables 2–7 (benchmarks, fileless, zero-shot, adversarial, DP tradeoff, ablation).

## Conventions for derived docs

- **Numbers are verbatim from the paper.** Every figure must be cross-checked against the `.docx`; never invent or round. Where the paper is silent, assert nothing.
- **Critical-review voice.** The existing explainer pairs plain-language explanation (analogies first) with explicit `> ⚠️ Skeptic's note` / `> ✅` callouts that separate genuinely solid claims (e.g. DP accounting) from oversold ones (self-built datasets, self-authored baseline, simulated "5 orgs"). Keep that balance in new material.
- **Mermaid diagrams:** use only GitHub-rendered types (`flowchart`, `pie`, `sequenceDiagram`); quote node labels; keep labels short; avoid reserved-word node IDs; match `subgraph`/`end`. `mermaid-cli` isn't installed locally, so a full render needs `npx @mermaid-js/mermaid-cli` or the Docker image — otherwise state that diagrams were only structurally linted.
- Keep the trailing *Verification note* section up to date when changing sourced content.
