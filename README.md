# aneura-flow

Standardized EEG evaluation pipeline for neural foundation models.

Takes raw continuous EEG through a reproducible preprocessing and embedding pipeline, then benchmarks foundation model representations across four downstream tasks.

---

## Pipeline

```
Raw EEG
  └── Windowing / Epoching          pipeline/windowing.py
        └── Preprocessing           pipeline/preprocessing.py
              └── Montage Std.      pipeline/montage.py
                    └── FM Embed    pipeline/embedding.py
                          ├── Linear Probe → MLP    evaluation/probes.py
                          ├── EEG Reconstruction    evaluation/reconstruction.py
                          └── Analysis Report       evaluation/analysis.py
```

Foundation model weights are **frozen** throughout all downstream evaluation.

---

## Downstream Tasks (Phase 1)

| Task | Dataset |
|---|---|
| Emotional state | [OpenNeuro ds003751](https://openneuro.org/datasets/ds003751/versions/1.0.6) |
| Disease state | [OpenNeuro ds004504](https://openneuro.org/datasets/ds004504/versions/1.0.7) + MIT scalp epilepsy |
| Word / text decoding | [OpenNeuro ds006104](https://openneuro.org/datasets/ds006104/versions/1.0.1) |
| Motor imagery | [PhysioNet EEGMMIDB](https://www.physionet.org/content/eegmmidb/1.0.0/) |

---

## Project Structure

```
aneura-flow/
├── configs/                    # YAML configs per dataset / experiment
│   └── base.yaml
├── data/
│   ├── raw/                    # Raw EEG (not committed)
│   └── processed/              # Preprocessed outputs (not committed)
├── datasets/                   # Per-source dataset loaders
│   ├── emotional_state.py
│   ├── disease_state.py
│   ├── word_decoding.py
│   └── motor_imagery.py
├── evaluation/                 # Evaluation heads and analysis
│   ├── probes.py               # Linear probe + 2-layer MLP training
│   ├── reconstruction.py       # EEG reconstruction from embeddings
│   └── analysis.py             # Feature importance, blind-data predictions
├── models/                     # Foundation model wrappers
│   └── base.py
├── pipeline/                   # Core pipeline stages
│   ├── windowing.py
│   ├── preprocessing.py
│   ├── montage.py
│   └── embedding.py
├── requirements.txt
└── CLAUDE.md
```

---

## Setup

```bash
pip install -r requirements.txt
```

Download datasets to `data/raw/` following the layout expected by each loader in `datasets/`.

---

## Configuration

All pipeline parameters live in `configs/`. Start from `base.yaml` and create dataset- or model-specific overrides. No paths or hyperparameters are hardcoded in pipeline logic.

---

## Preprocessing Philosophy

Minimal by design: bandpass filter + automated artifact rejection (ICA). The goal is standardized, reproducible preprocessing — not aggressive cleaning — so that differences in benchmark results reflect foundation model quality rather than preprocessing choices.
