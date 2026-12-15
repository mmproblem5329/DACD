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

> **Figure attribution and reuse**
>
> Figures 1, 2, 4, and 6 are from the accepted manuscript by Xiaoxuan Xiu, Ye Tian, He Zhang, and Jian Sun, *A Domain-Adaptive Conditional Diffusion method for cross-domain traffic scenario generation*, IEEE Transactions on Vehicular Technology.
>
> **© 2026 IEEE.** Personal use of this material is permitted. Permission from IEEE must be obtained for all other uses in any medium, including promotional or advertising republication, inclusion in new collective works, resale, redistribution to servers or mailing lists, and reuse of any copyrighted component in another work.

![Motivation and overall workflow of DACD](assets/fig-01-motivation-and-workflow.png)

*Fig. 1. Motivation and overall workflow of DACD.*

## Framework

DACD combines three components for domain-adaptive learning.

- Maximum mean discrepancy (MMD) aligns source and target feature distributions.
- Domain-adversarial feature alignment reduces domain-specific information in the learned features.
- Exponential moving average (EMA) self-distillation encourages consistency when neighboring-agent context is degraded.

At inference time, safety guidance promotes road compliance, collision avoidance, and motion smoothness.

![DACD architecture with conditional diffusion, domain adaptation, and safety guidance](assets/fig-02-dacd-architecture.png)

*Fig. 2. Architecture of the proposed DACD method.*

## Results

The main experiments adapt from Boston to Singapore within nuScenes. Supplementary experiments evaluate cross-dataset adaptation from nuScenes to nuPlan.

Across the compared data configurations in the main nuScenes Boston-to-Singapore experiments, DACD reduces Wasserstein distribution discrepancy by up to **30.1%** and the closed-loop failure rate by up to **46.0%**.

![Closed-loop rollout comparison for the first target-domain scenario](assets/fig-06a-qualitative-comparison.png)

![Closed-loop rollout comparison for the second target-domain scenario](assets/fig-06b-qualitative-comparison.png)

*Fig. 6. Qualitative comparison of closed-loop rollouts in two target-domain scenarios, shown as panels (a) and (b).*

![Radar chart of normalized performance across cross-domain data configurations](assets/fig-04-normalized-performance.png)

*Fig. 4. Normalized performance across cross-domain data configurations. Larger radii indicate better performance.*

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
