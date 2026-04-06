# Backend for blocks/modules

# Wrappers:
- Ability to create complex single-block pipelines
- Integrating other data like behavioral data/other numerical values such as task performance

## EEG preprocessing:
- Denoising
- Artifact removal
- Cleaning
- Rereferencing

## ML Models:
- Scikit-learn regressors/classifiers
- Huggingface foundation models
- Deep learning blocks
- Auto optimization + training algorithms

## EEG Loading:
- Extracting metadata and filling context
- Multi-file format detection and according MNE loading

## Data transforms:
- Scalers
- Transforms (like quantile transforms)
- Waveform processing
- Domain transformation
- Stratificaiton + train/test splitting

## Data visualizaion (most important + injectible into blocks and auto should determine best method) -  may need agent/LLM to handle routing:
- Clustering
- PCA/t-SNE
- Topomaps
- Histograms
- Charts