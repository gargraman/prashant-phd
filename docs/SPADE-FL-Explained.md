# SPADE-FL, Explained — Findings, Diagrams & Critical Review

> Plain-language breakdown of **"Design and Evaluation of an AI-Based Framework for Endpoint Malware Detection"** (Prashant Kumar, Dr. Jimmy Singla, Lovely Professional University).
> Proposed framework: **SPADE-FL** — *Semantic Program Analysis with Differential-privacy federated meta-learning*.
>
> All numbers below are taken verbatim from the source paper (`Paper-phd.docx`). Mermaid diagrams syntax-verified before publishing (see *Verification* note at the end).

---

## 1. The problem in one picture

Old detectors look at a file's **surface** (bytes, entropy, PE headers). Modern attackers defeat that three ways:

| Threat | Analogy | Why surface-based AI fails |
|---|---|---|
| **Polymorphic malware** | Same criminal, new disguise every day | Bytes change entirely across "generations"; behavior is identical |
| **Fileless malware** | Criminal brings no bag through the scanner | Runs in RAM via PowerShell / injection; nothing lands on disk |
| **APT campaigns** | 50 tiny innocent acts over 3 weeks | Each event is below alarm thresholds; only the *sequence* is malicious |

The prior state of the art (**EADML-XAI**, by the same authors) solved deployment, speed and explainability but stayed surface-based and blind to all three. SPADE-FL is the sequel targeting those gaps.

---

## 2. Research gaps → the six contributions

```mermaid
flowchart LR
    G1["G1: polymorphism beats surface features"] --> SIE["SIE semantic embeddings"]
    G2["G2: no fileless coverage"] --> FMFM["FMFM memory forensics"]
    G3["G3: no private federated training"] --> FED["FedMAML-DP, DP epsilon=2.0"]
    G4["G4: no zero-shot detection"] --> SZST["SZST prototype retrieval"]
    G5["G5: no APT temporal correlation"] --> TGAN["TGAN temporal graph"]
    XAI["Analyst usability gap"] --> LLM["LLM-Narrative explainer"]
```

The ablation study confirms this one-gap-per-module design: removing any module collapses *only* its own metric (e.g. remove FMFM → fileless drops 24 pp, everything else untouched).

---

## 3. End-to-end architecture (inference path)

```mermaid
flowchart TB
    EP["Endpoint: laptop / server"]
    EP --> DISK["On-disk file"]
    EP --> RAM["Live RAM"]
    EP --> EVT["Event stream over 72h"]

    DISK --> CAP["Capstone disassembler"]
    RAM --> MF["Minifilter memory snapshot"]
    CAP --> SIE["SIE: code meaning to 768d"]
    MF --> FMFM["FMFM: 64 memory red-flags"]
    EVT --> TGAN["TGAN: 72h behavior graph"]

    CLASSIC["312 classic static + behavioral"] --> FV
    SIE -->|"128d after PCA"| FV
    FMFM -->|"64d"| FV
    TGAN -->|"340d"| FV
    SIE --> SZST["SZST: nearest known-evil shape"]

    FV["Unified 844-dim vector"] --> DS["DistilSPADE classifier, 2.3MB, 15.7ms"]
    DS -->|"sc"| FUSE
    SZST -->|"sz"| FUSE
    TGAN -->|"st"| FUSE
    FMFM -->|"sm"| FUSE
    FUSE["Decision Fusion: sf = .5sc + .2sz + .2st + .1sm"] --> ROUTE{"sf routing"}
    ROUTE -->|"> 0.88"| Q["Auto-quarantine"]
    ROUTE -->|"0.55 to 0.88"| T1["Tier-1 human queue"]
    ROUTE -->|"< 0.55"| WATCH["Watch 24h"]
    Q --> LLM["LLM-Narrative: 3-sentence story"]
    T1 --> LLM
```

**Note:** `FedMAML-DP` is *not* on this live path — it runs offline during training to build these models across organizations. SZST and the classifier both reuse the SIE embedding.

### The 844-dimensional feature vector

```mermaid
pie showData
    title Unified 844-dim feature vector
    "TGAN temporal" : 340
    "Classic static + behavioral" : 312
    "SIE semantic" : 128
    "FMFM memory" : 64
```

---

## 4. Module 1 — SIE: fingerprint *meaning*, not bytes

Uses **contrastive learning**. It never learns "this is malware"; it learns "these two are the same thing, those two differ." Training pairs are manufactured by mutating one real function three ways (same behavior, different bytes).

```mermaid
flowchart LR
    ORIG["Original malware function"]
    ORIG -->|"a: NOP-sled dead code"| M1["Variant 1"]
    ORIG -->|"b: instruction substitute"| M2["Variant 2"]
    ORIG -->|"c: register rename"| M3["Variant 3"]
    OTHER["Different-family function"]

    ORIG --> ENC["SIE encoder: CodeBERT 125M"]
    M1 --> ENC
    M2 --> ENC
    M3 --> ENC
    OTHER --> ENC

    ENC --> LOSS["Contrastive loss: pull same-family together, push others past margin 0.4"]
    LOSS --> RES["Intra-family cos 0.89 vs inter-family 0.31; byte-only 0.18"]
```

**Loss (eq. 1), decoded:**
`L = Σ(1 − cos(eᵢ,eⱼ))²` pulls positives together, `+ λ·Σ max(0, δ − cos(eᵢ,eₖ))²` pushes negatives apart beyond margin δ=0.4 (λ=0.5).

- Base: CodeBERT (125M params), input ≤512 disassembly tokens from Capstone; 768-dim output → PCA to 128 (97.2% variance kept); 11.4 ms/sample on CPU.
- Corpus: 42,000 function pairs across 180 families, augmented to 210,000 positives.
- **Payoff:** disguises collapse to one blob (cos 0.89); byte features scatter (cos 0.18 — useless).

> ⚠️ **Skeptic's note:** invariance is proven only against *their own* three mutation operators. Structural packers (VMProtect-style control-flow flattening) aren't tested — "invariant to polymorphism" really means "invariant to the three transforms we trained on."

---

## 5. Module 2 — FMFM: read Windows' own memory ledger

Snapshots process memory via a Minifilter driver (3.2 ms, no process freeze) and extracts **64 features in 5 groups**:

```mermaid
pie showData
    title FMFM - 64 memory forensic features
    "VAD anomalies" : 18
    "Thread injection" : 16
    "Process ancestry" : 12
    "PowerShell / CLR" : 10
    "Network correlation" : 8
```

Key concept: the **VAD tree** is Windows' map of which process owns which memory with what permissions. The loudest red flag is an **RWX page** (writable *and* executable) — legit code almost never is. RWX + a PE/MZ header in non-file-backed memory = textbook injection.

> This is what makes fileless detection possible: remove FMFM → fileless accuracy craters 96.3% → 72.1%, everything else untouched.

---

## 6. Module 3 — FedMAML-DP: the crown jewel (three ideas stacked)

1. **MAML (meta-learning):** learn a *launchpad* `θ` that adapts to a brand-new malware family in a few gradient steps. Inner loop adapts (`θ'`); outer loop updates `θ` so post-adaptation loss is low (a gradient *through* a gradient).
2. **Federated:** N clients share *gradients*, never raw data.
3. **Differential privacy:** clip each gradient to L2-norm C=1.0, add Gaussian noise (σ=1.1) before sending.

```mermaid
sequenceDiagram
    participant S as Server (launchpad theta)
    participant C as Client n (private telemetry)
    S->>C: broadcast theta
    Note over C: inner loop - adapt theta to local tasks
    Note over C: clip gradient to L2 norm C = 1.0
    Note over C: add Gaussian noise sigma = 1.1
    C->>S: send noisy gradient, raw data never leaves
    Note over S: average gradients, outer meta-update
    Note over S: repeat 500 rounds gives epsilon = 2.0, delta = 1e-5
```

**ε (epsilon) = privacy budget** — how much an attacker could learn about any one record. The **Moments Accountant** tots up the tiny privacy cost of each of the 500 rounds *tightly*. The honest tradeoff (Table 6, 5 clients, 500 rounds):

| ε | noise σ | BODMAS acc. | gap vs. no-privacy |
|---|---|---|---|
| 0.5 | 3.2 | 95.1% | −4.0% (very private, painful) |
| 1.0 | 1.7 | 97.3% | −1.8% |
| **2.0** | **1.1** | **98.0%** | **−1.1% (chosen sweet spot)** |
| 4.0 | 0.7 | 98.6% | −0.5% |
| 8.0 | 0.4 | 98.9% | −0.2% |
| ∞ (off) | 0.0 | 99.1% | 0.0% |

> ✅ **Strongest part of the paper:** DP accounting is math, not a massage-able benchmark. ε=2 is genuinely strong (enterprises accept up to ε=8).
> ⚠️ But the "5 organizations" are simulated — one BODMAS set sliced into 5 non-IID shards, not 5 real orgs.

---

## 7. Module 4 — SZST: catch families you've *never* seen

Average every known family's fingerprints into one **prototype** (a gallery of "known-evil shapes"). A new sample is judged by proximity to the nearest prototype `p*` — **zero labeled examples needed**.

```mermaid
flowchart TB
    subgraph STORE ["Prototype store: FAISS IVFFlat, 256 centroids"]
      P1["p_Emotet"]
      P2["p_Qbot"]
      P3["p_Trikbot"]
    end
    NEW["Unknown sample, no labels"] --> EMB["SIE embed to 128d"]
    EMB --> NN["Find nearest prototype p-star"]
    STORE --> NN
    NN --> DEC{"distance < tau 0.65 ?"}
    DEC -->|"yes"| MAL["Malicious: 84.2% zero-shot"]
    DEC -->|"no"| BEN["Unknown / benign"]
```

τ=0.65 is calibrated to 5% false-positive rate. The real value is the **24–72h window** after a zero-day drops, before anyone has labeled samples.

> ⚠️ Entirely rides on SIE quality (remove SIE → zero-shot = 0.0%) and assumes new threats *resemble* old ones. A truly novel technique with no cousin in the gallery is invisible.

---

## 8. Module 5 — TGAN: connect dots across 72 hours

Builds a **detective's corkboard** of processes, files, registry keys and network endpoints, with edges stamped by *when* (τ) and *type*. 4 layers of graph attention learn which chains spell an APT kill-chain — even spread across days.

```mermaid
flowchart TB
    A["explorer.exe"] -->|"spawn t=0h"| B["winword.exe"]
    B -->|"spawn t=0.1h"| C["powershell.exe"]
    C -->|"connect t=2h"| D["185.x.x.x low-rep ASN"]
    C -->|"inject t=26h"| E["svchost.exe"]
    E -->|"read t=50h"| F["fileserver payroll share"]
    E -->|"registry-modify t=71h"| G["HKLM Run key - persistence"]
```

Each hop is individually boring; single-window detectors never link the 26-hour gap between `powershell → inject`. A sinusoidal time encoding φ(τ) lets the model treat "2h later" and "26h later" differently. Efficient: ~847 nodes / 4,312 edges per endpoint, updated at **0.06 ms/event**. Trained on MITRE ATT&CK emulations (APT29, APT41).

> ⚠️ The headline 91.7% vs EADML-XAI's 41.2% is a rigged race — EADML-XAI uses independent short windows *by design*, so it structurally cannot see multi-day patterns. The missing honest baseline is *other temporal/graph APT detectors*.

---

## 9. Module 6 — LLM-Narrative + Decision Fusion

- **QLoRA fine-tuning** of Llama-3-8B: freeze the model at 4-bit, train only tiny rank-64 adapter matrices (a "domain cheat-sheet"). Fits in 7.4 GB VRAM; trained on 12,400 (evidence → narrative) pairs written by real incident responders. Adds 340 ms (CPU).
- **Decision Fusion** is a deliberately simple fixed weighted sum: `sf = 0.5·sc + 0.2·sz + 0.2·st + 0.1·sm`.

> ⚠️ Hand-tuned weights with no justification; a linear blend means a loud memory signal (weight 0.1) can be drowned by a confident-but-wrong classifier (weight 0.5). A learned/confidence-aware fusion is the obvious improvement they skipped.

---

## 10. Results (verified from source)

### Standard benchmarks (Table 2)

| Model | BODMAS | EMBER | Malimg | FPR |
|---|---|---|---|---|
| EADML-XAI (prior SOTA) | 98.7% | 97.9% | 99.1% | 1.2% |
| **SPADE-FL** | **99.1%** | **98.5%** | **99.4%** | **0.8%** |

### Where it actually matters

| Capability | EADML-XAI | SPADE-FL | Delta |
|---|---|---|---|
| Fileless (MemScanner) | 63.7% | **96.3%** | +32.6 pp |
| Zero-shot (unseen families) | N/A | **84.2%** | new capability |
| Polymorphic-packed attack | 68.4% | **89.3%** | +20.9 pp |
| APT temporal detection | 41.2% | **91.7%** | +50.5 pp |
| Adversarial PGD-20 | 94.2% | 95.8% | +1.6 pp |
| Analyst triage (LLM vs SHAP) | 78.4% | **91.2%** | +12.8 pp |

---

## 11. Bottom line — read critically

**Genuinely solid:**
- Differential-privacy accounting (math, not a massage-able benchmark) — ε=2.0 with only −1.1% accuracy.
- Clean modular ablation — each module helps exactly its own metric.
- Real engineering: 15.7 ms, 2.3 MB, CPU-deployable.

**Oversold / soft:**
- Headline ~99% benchmark numbers are near-noise (+0.4/+0.6 pp); authors admit it.
- Flashiest wins (fileless, APT) use **self-built data** (MemScanner) and a **self-authored baseline** (EADML-XAI, same authors) that was never designed for those tasks — rigged races.
- Byline lists authors (A. Sharma / W.-L. Chen) who have no end-of-paper bios — draft/placeholder artifact.

**Net:** the *framing* (fileless + APT + zero-shot + private federated training in one box) is a legitimately useful combination; the *empirical claims* need harder, independent baselines to survive peer review.

---

## Verification note

- **Sources:** every figure above cross-checked against `Paper-phd.docx` (abstract, §3 framework, Tables 1–7). No number is invented; where the paper is silent, nothing is asserted.
- **Diagrams:** all 8 mermaid blocks passed a structural lint (valid diagram headers; balanced brackets/quotes; matched `subgraph`/`end`; no reserved-word node IDs) and use only GitHub-supported diagram types (`flowchart`, `pie`, `sequenceDiagram`). A full pixel-render via `mermaid-cli` was attempted but blocked by a slow Docker image pull in this environment; if you want, I can complete that render once the image is available and export SVG/PNG.
