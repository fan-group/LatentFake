# LatentFake: Diffusion-based Synthetic Face Images

Official repository for [Diffusion-Based Face Generation via Image Editing and Image Morphing](https://ieeexplore.ieee.org/abstract/document/11410344) presented at the 7th IEEE International Conference on Trust, Privacy and Security in Intelligent Systems, and Applications.

---

## Overview

We present two sets of synthetic face datasets by image **editing** [1] and **morphing**[2] using diffusion models. 

---

## Description

We take a unique-identity **6000-image subset** from the **Multimodal CelebA-HQ** dataset as in [3]. This subset serves as the source/input for all generated datasets.


### Image Editing Dataset
- For each input image, we compute **two local basis vectors**.   Two output images per basis vector are generated, i.e., along positive and negative directions.  


### Image Morphing Dataset
- A pair of images with different identities are sampled from the 6000 source image subset.   Intermediate interpolations are generated to produce smooth transitions.  

---

## Citation 

If you find this repo or our findings useful in your work, please consider citing our paper:

```bibtex
@inproceedings{fan2025latentfake,
  title     = {Diffusion-Based Face Generation via Image Editing and Image Morphing},
  author    = {Fan, L. and Roberson, J.},
  booktitle = {Proceedings of the 7th IEEE International Conference on Trust, Privacy and Security in Intelligent Systems, and Applications (IEEE TPS 2025)},
  year      = {2025}
}
```

## References
- [1] Park, Yong-Hyun, et al. "Understanding the latent space of diffusion models through the lens of riemannian geometry." Advances in Neural Information Processing Systems 36 (2023): 24129-24142.
- [2] Zhang, Kaiwen, et al. "Diffmorpher: Unleashing the capability of diffusion models for image morphing." Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition. 2024.
- [3] Chen, Zhongxi, et al. "Diffusionface: Towards a comprehensive dataset for diffusion-based face forgery analysis." arXiv preprint arXiv:2403.18471 (2024).

