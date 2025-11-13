# LatentFake: Diffusion-based Synthetic Face Datasets

Official repository for "Diffusion-Based Face Generation via Image Editing and Image Morphing" presented at the 7th IEEE International Conference on Trust, Privacy and Security in Intelligent Systems, and Applications.

---

## Overview

We present two sets of synthetic face datasets by image **editing** [1] and **morphing**[2] using diffusion models. 

These datasets are designed to analyze latent-space manipulation, face identity consistency, and privacy–utility trade-offs in diffusion-based forgery generation.

---

## Dataset Source

We take a **unique-identity 6000-image subset** from the **Multimodal CelebA-HQ** dataset as in [3]. This subset serves as the input for all generated datasets.

---

## Dataset Types

### Latent Editing Dataset
- For each input image, we calculate **two local basis vectors** in the diffusion latent space.  
- **Two output images per basis vector** are generated, resulting in four edited images per original identity.  
- These edits reveal directional semantic changes in the latent manifold, allowing controllable face variation.

### Latent Morphing Dataset
- Two images are randomly selected from the 6000-identity subset.  
- Their latents are **morphed/interpolated** using methods inspired by *DiffMorpher*, producing seamless identity transitions.  

---

## Citation 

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

