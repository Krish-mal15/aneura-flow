# CLAUDE.md — Neural Foundation Model Standardization (Phase 1)

## Project Overview

This project builds a standardized EEG evaluation pipeline for foundation models. The goal is to take raw continuous EEG, run it through a reproducible preprocessing and embedding pipeline, and produce standardized benchmarks across multiple downstream tasks (emotional state, disease state, word/text decoding, motor imagery).

This is a **personal research project** — the owner handles all EEG domain decisions. Claude's role is to assist with software engineering, tooling, and infrastructure only, unless explicitly asked otherwise.

---

## Core Principles

- **Domain decisions belong to the owner.** Do not suggest changes to preprocessing parameters, model architecture choices, or benchmark design unless asked. If something looks scientifically questionable, flag it briefly and move on — don't debate it.
- **Prefer explicit over implicit.** When writing pipeline code, make parameters visible and configurable. Avoid burying constants in logic.
- **Minimal preprocessing by default.** The philosophy from user interviews: keep preprocessing light (bandpass filter + outlier/artifact removal) for foundation model pretraining. Don't gold-plate preprocessing steps.
- **Don't over-engineer.** Write clean, readable Python. Avoid abstractions that don't yet have a second use case.

---

## Phase 1 Pipeline Architecture

The pipeline flows left to right:

```
Raw EEG → Windowing/Epoching → Preprocessing → Montage Standardization → Foundation Model → Embeddings
                                                                                              ↓              ↓
                                                                                        Linear Probe    EEG Reconstruction
                                                                                              ↓
                                                                                     MLP Backbone Training (FM frozen)
                                                                                              ↓
                                                                               Downstream Tasks + Analysis Report
```

### Stage Details

1. **Input**: Continuous EEG (BCI-like signals)
2. **Windowing/Epoching**: Segmentation strategy depends on the foundation model being evaluated — keep this configurable
3. **Preprocessing**:
   - Drop bad channels
   - Bandpass filtering
   - Automated artifact rejection (ICA)
   - Reject or denoise noisy epochs
4. **Automated foundation model prep**: Montage standardization, channel remapping, etc.
5. **Foundation Model → Embeddings**: FM weights are **frozen** during downstream evaluation
6. **Evaluation heads** (two tracks):
   - Linear probe → 2-layer MLP trained on embeddings
   - EEG reconstruction from embeddings
7. **Automated MLP training**: Standardized training loop, FM stays frozen
8. **Analysis**: Predictions on blind data + embedding feature importance report

---

## Datasets (Phase 1)

| Task | Dataset |
|---|---|
| Emotional state | https://openneuro.org/datasets/ds003751/versions/1.0.6 |
| Disease state | https://openneuro.org/datasets/ds004504/versions/1.0.7 + MIT scalp epilepsy dataset |
| Word/text decoding | https://openneuro.org/datasets/ds006104/versions/1.0.1 |
| Motor imagery | https://www.physionet.org/content/eegmmidb/1.0.0/ |

---

## Tech Stack & Conventions

- **Language**: Python 3.10+
- **EEG processing**: MNE-Python (assumed unless told otherwise)
- **Deep learning**: PyTorch
- **Data format**: Follow the existing project conventions — ask if unclear rather than assuming
- **Config**: Use a config file (YAML or dataclass) for all pipeline parameters; never hardcode dataset paths or hyperparameters inline
- **Checkpointing**: Preprocessing jobs must support resume — do not write pipelines that restart from scratch on failure
- **Metadata**: Preserve all original metadata through the pipeline; don't silently drop fields

### File Structure (suggested, defer to owner)

```
/
├── data/               # Raw and processed EEG data (not committed)
├── configs/            # YAML configs per dataset / experiment
├── pipeline/
│   ├── windowing.py
│   ├── preprocessing.py
│   ├── montage.py
│   └── embedding.py
├── evaluation/
│   ├── probes.py       # Linear probe + MLP head training
│   ├── reconstruction.py
│   └── analysis.py     # Feature importance, blind-data predictions
├── models/             # Foundation model wrappers
├── datasets/           # Dataset loaders per source
└── CLAUDE.md
```

---

## What Claude Should Help With

- Writing or debugging Python code for any pipeline stage
- Dataset loading utilities (MNE readers, epoch extraction, channel selection)
- PyTorch training loops (MLP backbone, probe training)
- Config management and CLI argument parsing
- Checkpointing and job resumption logic
- Metadata preservation through pipeline stages
- Evaluation metrics and result logging
- General software engineering questions

## What Claude Should NOT Do Unsolicited

- Change preprocessing parameters or pipeline order
- Suggest alternative foundation model architectures
- Redesign the benchmark structure
- Add preprocessing steps beyond what is specified
- Make decisions about windowing strategy for a specific model

If something seems like it could be a bug vs. a design choice, ask before changing it.

---

## Key Research Context (background only — don't act on unless asked)

- Foundation model weights are frozen during all downstream evaluation
- Evaluation variability in the literature comes from differences in classification heads, preprocessing, normalization, and fine-tuning hyperparameters — this pipeline aims to standardize all of these
- Hardware/montage variability is an open research question; the pipeline should be flexible enough to test across acquisition systems
- Online inference evaluation is a known gap — not in scope for Phase 1 but worth preserving flexibility for
- Metadata is notoriously messy in EEG; centralized, structured metadata handling is a priority

---

## Communication Style

- Be direct and concise. This is a technical project.
- If a task is ambiguous, ask one clarifying question rather than making assumptions.
- When writing code, include brief inline comments on non-obvious logic. Skip obvious ones.
- Surface tradeoffs when there are real engineering tradeoffs. Don't hide them.
- Flag potential issues (e.g., a preprocessing step that could silently fail) but don't block — note it and proceed unless it's a correctness issue.