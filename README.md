# DriveCache: Action-Aware Caching for Driving World Model Inference

Jianchun Yang, Jian Liang, Xianda Guo, Pinhan Fu, Yanlun Peng, Conglang Zhang, Wenke Huang, and Mang Ye

[arXiv](https://arxiv.org/abs/2608.16354) · [Paper PDF](https://arxiv.org/pdf/2608.16354) · [Results](#results) · [Citation](#citation)

> **Code coming soon.** The implementation will be released in this repository.

## News

- **2026-12-03** — We announced the acceptance of DriveCache to **AAAI 2027**.
- **2026-08-17** — The preprint and PDF were released on arXiv.

## Overview

DriveCache speeds up driving video generation by reusing intermediate features during diffusion inference. It uses planned ego motion to decide how much computation to reuse for each scene. The controller requires no additional training.

## Motivation

A stopped vehicle and a vehicle entering a turn can tolerate different amounts of cache reuse. Planned motion is available before denoising and provides an early cue. A runtime check helps catch changes the ego-motion plan cannot explain, such as a pedestrian crossing.

![DriveCache motivation](motivation.png)

## Method

1. **Calibrate reuse risk.** Estimate the effect of consecutive reuse runs under low- and high-motion conditions.
2. **Schedule reuse.** Use dynamic programming to select which denoising steps reuse cached features under the scene's budget.
3. **Check for drift.** Before reusing features, check for unexpected drift. Refresh the cache and replan the remaining steps when needed.

![DriveCache method overview](method.png)

## Results

Selected results from Tables 1–2. Speedup is measured against full inference for each backbone.

| Generator | DriveCache speedup | Fidelity |
| --- | ---: | ---: |
| DrivingGen (5B) | 1.84× | 34.744 dB PSNR |
| DrivingGen (A14B) | 1.97× | 32.778 dB PSNR |
| Epona | 1.89× | 0.140 LPIPS |

On DrivingGen (A14B), DriveCache achieves **+2.036 dB PSNR** over TeaCache at the same reported **1.97×** speedup.

## Citation

If you use DriveCache in your research, please cite the paper.

```bibtex
@misc{yang2026drivecache,
  title         = {{DriveCache}: Action-Aware Caching for Driving World Model Inference},
  author        = {Yang, Jianchun and Liang, Jian and Guo, Xianda and Fu, Pinhan and
                   Peng, Yanlun and Zhang, Conglang and Huang, Wenke and Ye, Mang},
  year          = {2026},
  eprint        = {2608.16354},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  url           = {https://arxiv.org/abs/2608.16354}
}
```
