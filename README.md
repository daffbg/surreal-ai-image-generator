# Surreal AI Image Generator

A **Stable Diffusion-based image generator** built with `keras_cv`, used to generate surreal, dream-like digital artwork from text prompts (GPU-accelerated via TensorFlow).

## What this project does

1. **GPU setup** — detects available GPU(s) and enables memory growth so TensorFlow doesn't pre-allocate all VRAM.
2. **Model loading** — loads `keras_cv.models.StableDiffusion` (512×512) with mixed-precision (`float16`) for faster generation.
3. **Image generation** — runs a list of surreal text prompts (e.g. *"A ghost riding a mechanical spider in a futuristic ruined city"*) through the model, generating one image per prompt.
4. **Visualization & saving** — plots a preview of the first few generated images and saves all of them to `generated_images/`.
5. **Gallery view** — a final cell displays a thumbnail grid of every saved image for quick review.

## Example prompts used

- *A ghost riding a mechanical spider in a futuristic ruined city, surrealism, digital art*
- *Melting ancient clocks floating in a dark nebula sky, highly detailed, photorealistic*
- *A majestic lion made of water roaring in a desert, cinematic lighting, 8k*
- *A surreal dreamscape of a library made of trees and mushrooms under purple skies*
- *An astronaut finding a blooming flower on a barren alien planet, hopeful atmosphere*

## Project structure

```
.
├── surreal_ai_image_generator.ipynb   # Main notebook
├── requirements.txt                   # Python dependencies
├── .gitignore
└── README.md
```

## Setup

```bash
# 1. Clone the repo
git clone <your-repo-url>
cd surreal-ai-image-generator

# 2. Install dependencies (a GPU + CUDA/cuDNN setup is strongly recommended;
#    this will run extremely slowly on CPU)
pip install -r requirements.txt

# 3. Run the notebook
jupyter notebook surreal_ai_image_generator.ipynb
```

> **Note:** The Stable Diffusion checkpoint used here is distributed under the
> [CreativeML Open RAIL-M license](https://raw.githubusercontent.com/CompVis/stable-diffusion/main/LICENSE).
> By running this notebook you agree to its terms.

## Customize

- **Add your own prompts** — edit the `base_prompts` list.
- **Generate more/fewer images** — change `num_images_to_generate`.
- **Reproducible results** — change the `SEED` variable; the same seed + prompt will always produce the same image.

## Tech stack

| Component   | Tool                          |
|-------------|--------------------------------|
| Framework   | TensorFlow + Keras             |
| Model       | Stable Diffusion (`keras_cv`)  |
| Precision   | Mixed precision (`float16`)    |
| Visualization | Matplotlib, Pillow           |

## Known limitations

- Requires a CUDA-capable GPU for reasonable generation speed (each image takes ~10-15s on a Tesla T4; CPU-only will be much slower).
- 512×512 resolution only (default `keras_cv.models.StableDiffusion` config).

## License

MIT for the notebook code (or your preferred license — update this section as needed). Note the separate CreativeML Open RAIL-M license that applies to the Stable Diffusion model weights themselves.
