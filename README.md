# EmbedAnythingAV: Towards Omnimodal Embeddings for Autonomous Driving

[![arXiv](https://img.shields.io/badge/arXiv-2611.35159-b31b1b.svg)](https://arxiv.org/abs/2611.35159)
[![Paper](https://img.shields.io/badge/Paper-PDF-blue.svg)](https://arxiv.org/pdf/2611.35159)
[![Project Page](https://img.shields.io/badge/Project-Page-green.svg)](https://jacobson15p.github.io/embedanythingav/)

Philip Jacobson, Xin Ye, Jiaming Liu, Sungheon Park, Xinyue Wang, Zhen Li, Yimeng Zhang, Burhan Yaman

Uber AV Labs

<p align="center">
  <img src="assets/teaser.jpg" alt="EmbedAnythingAV embeds text, camera video, LiDAR, radar, and ego trajectory into a unified driving embedding for cross-modal retrieval." width="100%"/>
</p>

## Overview

EmbedAnythingAV extends a general-purpose multimodal embedding model to the sensor modalities
used in autonomous driving. Building on Qwen3-VL-Embedding, it maps **text**, **camera video**,
**LiDAR**, **radar**, and **ego trajectories** into a single shared embedding space, so driving
logs can be searched semantically across any of these modalities. LiDAR and radar are
added through dedicated modality-specific encoders and projectors, and ego trajectories are
encoded as structured text. EmbedAnythingAV is evaluated on text-to-video, text-to-LiDAR,
text-to-radar, and text-to-trajectory retrieval benchmarks built from the nuReasoning and CASCADE
datasets.

## Code

Coming soon.

## Citation

```bibtex
@misc{jacobson2026embedanythingav,
  title         = {EmbedAnythingAV: Towards Omnimodal Embeddings for Autonomous Driving},
  author        = {Philip Jacobson and Xin Ye and Jiaming Liu and Sungheon Park and Xinyue Wang and Zhen Li and Yimeng Zhang and Burhan Yaman},
  year          = {2026},
  eprint        = {2611.35159},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2611.35159},
}
```
