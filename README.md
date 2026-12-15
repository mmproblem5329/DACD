# DACD

## A Domain-Adaptive Conditional Diffusion method for cross-domain traffic scenario generation

Xiaoxuan Xiu<sup>1</sup>, Ye Tian<sup>1,*</sup>, He Zhang<sup>2</sup>, Jian Sun<sup>1</sup>

<sup>1</sup> Tongji University<br>
<sup>2</sup> Southwest Jiaotong University<br>
<sup>*</sup> Corresponding author

Accepted by **IEEE Transactions on Vehicular Technology (TVT)**.

**Paper: coming soon | Code: coming soon**

## Overview

DACD addresses cross-domain traffic scenario generation under a source-rich and target-scarce setting by integrating scene-level conditional diffusion, domain-adaptive representation learning, and inference-time safety guidance.

## Framework

DACD combines three components for domain-adaptive learning.

- Maximum mean discrepancy (MMD) aligns source and target feature distributions.
- Domain-adversarial feature alignment reduces domain-specific information in the learned features.
- Exponential moving average (EMA) self-distillation encourages consistency when neighboring-agent context is degraded.

At inference time, safety guidance promotes road compliance, collision avoidance, and motion smoothness.

## Results

The main experiments adapt from Boston to Singapore within nuScenes. Supplementary experiments evaluate cross-dataset adaptation from nuScenes to nuPlan.

Across the compared data configurations in the main nuScenes Boston-to-Singapore experiments, DACD reduces Wasserstein distribution discrepancy by up to **30.1%** and the closed-loop failure rate by up to **46.0%**.

## Code

**Code: coming soon**

## Citation

This preliminary citation will be updated once the official publication information becomes available.

```bibtex
@article{xiu_dacd,
  title   = {A Domain-Adaptive Conditional Diffusion method for cross-domain traffic scenario generation},
  author  = {Xiu, Xiaoxuan and Tian, Ye and Zhang, He and Sun, Jian},
  journal = {IEEE Transactions on Vehicular Technology},
  note    = {Accepted for publication}
}
```
