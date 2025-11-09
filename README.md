# LatentFake: Diffusion-based Face Forgery Datasets

Official repository for generating diffusion-based face forgery datasets through **latent editing** and **latent morphing** using diffusion models.

---

## Overview

We present two sets of diffusion-based face forgery datasets using methods from:

- **"Understanding the Latent Space of Diffusion Models through the Lens of Riemannian Geometry"**
- **"DiffMorpher: Unleashing the Capability of Diffusion Models for Image Morphing"**

These datasets are designed to analyze latent-space manipulation, face identity consistency, and privacy–utility trade-offs in diffusion-based forgery generation.

---

## Dataset Source

We take a **unique-identity 6000-image subset** from the **Multimodal CelebA-HQ** dataset introduced in:

> *"DiffusionFace: Towards a Comprehensive Dataset for Diffusion-Based Face Forgery Analysis"*

This subset serves as the input for all generated datasets.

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

@inproceedings{fan2025diffusion,
  title     = {Diffusion-Based DeepFake Generation via Image Editing and Image Morphing},
  author    = {Fan, Liyue and Roberson, Joseph},
  booktitle = {Proceedings of the 7th IEEE International Conference on Trust, Privacy and Security in Intelligent Systems, and Applications (IEEE TPS 2025)},
  year      = {2025},
  note      = {to appear}
}

