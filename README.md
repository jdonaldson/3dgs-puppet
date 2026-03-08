# 3DGS Puppet Controller

Interactive 3D Gaussian Splatting puppet controller with automatic skeleton extraction and forward kinematics animation.

**[Live Demo](https://jdonaldson.github.io/3dgs-puppet/)**

## What is this?

A 14,526-splat Luigi model from 3D Gaussian Splatting, decomposed into 23 body parts using [dyf](https://github.com/jdonaldson/dyf)'s embedding tree + Louvain community detection. Each community becomes an articulated body part with automatic skeleton labeling and joint placement.

### Features

- **Automatic skeleton extraction** — z-score overlap MST builds a skeleton tree from community centroids
- **Automatic body part labeling** — bilateral symmetry detection finds feet, traces up to hips, identifies spine/arms/head
- **Forward kinematics** — per-bone rotation with parent-chain propagation
- **Linear blend skinning** — multi-bone bidirectional LBS for smooth joint deformation
- **Pre-built animations** — walk cycle, wave, T-pose
- **Interactive controls** — per-joint rotation sliders, label/joint/cluster-color toggles

### Pipeline

```
Luigi .ply (3DGS)
  → dyf embedding tree (position + SH color)
  → Louvain community detection (resolution=2.0, 23 communities)
  → Spatial reassignment (k-means refinement)
  → Z-score overlap MST skeleton
  → Bilateral symmetry labeling
  → FK puppet controller (deck.gl)
```

## Tech Stack

- [deck.gl](https://deck.gl/) v9 — PointCloudLayer + TextLayer rendering
- [dyf](https://github.com/jdonaldson/dyf) — LSH tree + Louvain clustering
- Source model: [Luigi 3DGS](https://huggingface.co/datasets/kevinddchen/3dgs-models) from HuggingFace

## Local Development

Serve the directory with any static HTTP server:

```bash
python -m http.server 8000
# Open http://localhost:8000
```

## Pipeline Scripts

The `pipeline/` directory contains the Python scripts used to generate the binary data:

- `rebuild_pipeline.py` — full clustering + skeleton pipeline
- `label_skeleton.py` — automatic body part labeling
