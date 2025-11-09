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

##Citation 

@inproceedings{fan2025diffusion,
  title     = {DiffFace: Diffusion-based Face Swapping with Facial Guidance},
  author    = {Kim, K. and Kim, Y. and Cho, S. and Seo, J. and Nam, J. and Lee, K. and Kim, S. and Lee, K.},
  booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  year      = {2025}

