<div align="center">

<h1>ReState: Noise-Level-Aware State Correction for Training-Free Object Removal in Few-Step Diffusion Models</h1>

<h3>ICLR 2027</h3>

<p>
  <a href="https://tdrlee.github.io/ReState"><img src="assets/links/project.svg" alt="Project page"></a>
  <a href="https://arxiv.org/pdf/2610.21287"><img src="assets/links/paper.svg" alt="Read the paper (PDF)"></a>
  <a href="https://arxiv.org/abs/2610.21287"><img src="assets/links/arxiv.svg" alt="Abstract on arXiv, 2610.21287"></a>
  <a href="https://openreview.net/forum?id=BDTpce4JCC"><img src="assets/links/openreview.svg" alt="OpenReview forum"></a>
  <a href="#release-plan"><img src="assets/links/code.svg" alt="Read the code release plan"></a>
</p>

<p><a href="https://tdrlee.github.io/">Donghwan Lee</a><sup>*</sup>, <a href="https://shjo-april.github.io/">Sanghyun Jo</a><sup>*</sup>, Sihyun Kim, <a href="https://ziseoklee.github.io/">Ziseok Lee</a>, <a href="https://aibl.snu.ac.kr/pi-information">Kyungsu Kim</a><sup>†</sup><br>
<sup>*</sup> Equal contribution &nbsp; · &nbsp; <sup>†</sup> Corresponding author</p>

<p><img src="assets/logos/snu.png" height="32" alt=""> Seoul National University &nbsp; · &nbsp; <a href="https://aibl.snu.ac.kr/"><img src="assets/logos/aibl.png" height="26" alt="AIBL"></a> Artificial Intelligence &amp; Biomedicine Lab</p>

</div>

<div align="center">
  <img src="assets/teaser.jpg" width="100%" alt="Four MULAN examples. Columns from left to right: input with the mask in red, SDXL-Turbo without intervention, Attentive Eraser, DesignEdit, AdaEraser, ReState, and the ground truth. Only ReState removes the object in all four rows.">
  <br><em>Every method runs on the same frozen SDXL-Turbo with four steps. ReState takes 0.37 s per image.</em>
</div>

## 💡 TL;DR

A few-step diffusion model fixes the structure of the image at its first forward, so steering attention away from the object comes too late to remove it. **ReState corrects the predicted clean state directly, in closed form, with a strength set by the noise level that remains.** It removes an object in four steps without training and without extra denoiser evaluations.

## 📊 Results

Every row uses the same frozen SDXL-Turbo and the same four-step schedule. Metrics are computed inside the mask. Latency is the median per image.

| Method | OBER PSNR ↑ | OBER SSIM ↑ | OBER LPIPS ↓ | RORD PSNR ↑ | RORD SSIM ↑ | RORD LPIPS ↓ | Latency (s) ↓ |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SDXL-Turbo (4 steps) | 9.86 | 0.133 | 0.435 | 7.55 | 0.074 | 0.516 | 0.247 |
| + Attentive Eraser | 7.09 | 0.046 | 0.514 | 7.35 | 0.065 | 0.538 | 0.338 |
| + DesignEdit | 15.50 | 0.348 | 0.269 | 14.34 | 0.326 | 0.334 | 0.281 |
| + AdaEraser | 11.71 | 0.205 | 0.372 | 9.47 | 0.122 | 0.462 | 1.145 |
| **+ ReState (ours)** | **18.75** | **0.498** | **0.194** | **17.21** | **0.451** | **0.273** | 0.373 |

Against multi-step methods at their native step counts on OBER-Test:

| Method | Denoiser forwards | Latency (s) ↓ | Masked PSNR ↑ |
| --- | ---: | ---: | ---: |
| SDXL + DesignEdit | 250 | 5.30 | 18.51 |
| SDXL + Attentive Eraser | 80 | 4.63 | 18.19 |
| **SDXL-Turbo + ReState (ours)** | **4** | **0.373** | **18.75** |

More results are on the [project page](https://tdrlee.github.io/ReState): object-effect masks, the object-only MULAN benchmark, a user study, and five DiT backbones.

## 🔍 Method

Each forward of the few-step trajectory is given a role.

- **Collect (first forward).** Features of the first forward retrieve, for each masked position, background latents of the same image. This uses no additional denoiser evaluation.
- **Write (while noise remains).** The masked clean prediction is moved toward this background evidence in closed form, with no gradient and no inner iterations.
- **Release (final forward).** The weight is zero at the final forward, so the backbone synthesizes the details on top of the corrected content.

<div align="center">
  <img src="assets/method.jpg" width="100%" alt="Overview of ReState. Features from the first forward retrieve background evidence B from unmasked regions. At each step the masked clean prediction moves toward B with a noise-level-aware weight that vanishes at the final forward.">
</div>

The correction of the clean prediction at each forward is

```math
\tilde{x}_{0,t} = \hat{x}_{0,t} + \omega_t \, M \odot \left(B - \hat{x}_{0,t}\right),
\qquad
\omega_t = \frac{\lambda \sigma_{t-1}^{2}}{1 + \lambda \sigma_{t-1}^{2}}
```

Here *M* is the mask, *B* is the background evidence, and σ is the noise level that remains after the transition. Outside the mask the prediction is unchanged.

<a name="release-plan"></a>

## 📦 Release plan

The paper was accepted to ICLR 2027. The code will be released in this repository.

☑ Publish the [project page](https://tdrlee.github.io/ReState).<br>
☑ Post the [paper on arXiv](https://arxiv.org/abs/2610.21287).

☐ Release the **inference code** for SDXL-Turbo (four steps).<br>
☐ Release the code for the other distilled UNet backbones and the DiT backbones.<br>
☐ Release the **evaluation scripts** for OBER-Test, RORD, and MULAN.

## 📖 Citation

~~~bibtex
@inproceedings{lee2027restate,
  title     = {ReState: Noise-Level-Aware State Correction for Training-Free
               Object Removal in Few-Step Diffusion Models},
  author    = {Lee, Donghwan and Jo, Sanghyun and Kim, Sihyun and
               Lee, Ziseok and Kim, Kyungsu},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2027}
}
~~~
