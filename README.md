# Image Generation with Stable Diffusion

Final project of the Generative AI module in the **Next-Gen AI Engineer** path at
[Asah](https://www.dicoding.com/asah) led by Dicoding, supported by GoTo.

An end-to-end image generation pipeline built on **Stable Diffusion v1.5**:
text-to-image generation with prompt engineering and parameter tuning,
image-to-image inpainting, and an interactive Streamlit interface.

![Demo — generate, then inpaint a broken satellite](assets/demo.gif)

🎬 **Full demo video (1:52):** [`assets/video_demo_aplikasi_BFGAI.mp4`](assets/video_demo_aplikasi_BFGAI.mp4)

## What it does

### 1. Text-to-Image
- `generate_simple_image()` vs `generate_advanced_image()` — same prompt, seed,
  and negative prompt; the advanced function tunes **guidance scale (10)** and
  **inference steps (120)** so the result is visibly more detailed
  (ground texture, craters, shadows) than the pipeline defaults.
- Experiments included: guidance-scale comparison, inference-steps comparison,
  batch generation, and a scheduler comparison (Euler A vs DPM++ vs DDIM).

### 2. Image-to-Image (Inpainting)
- `inpaint_engine(image, mask, prompt)` inserts a **broken satellite** beside
  the astronaut in the generated scene, using a hand-crafted mask and a
  dedicated negative prompt.
- Extras: segmentation-based automatic masking, outpainting, zoom-out, and a
  two-stage refiner (txt2img → img2img).

### 3. Streamlit Interface
- **Generate tab** — prompt & negative-prompt inputs, guidance/steps sliders,
  batch size, scheduler selection, and a Clear Memory (flush RAM) control.
- **Edit tab** — drawable inpainting mask on the generated image, plus
  outpainting / zoom-out.

## Tech stack

- Python · PyTorch · 🤗 Diffusers · Transformers
- `stable-diffusion-v1-5/stable-diffusion-v1-5` (text-to-image)
- `stable-diffusion-v1-5/stable-diffusion-inpainting` (inpainting)
- Streamlit · Google Colab (T4 GPU)

## Repository structure

```
├── notebooks/
│   ├── Pipeline_submission_BFGAI_Fadilahnuryasin.ipynb    # txt2img + inpainting experiments (executed)
│   └── Streamlit_submission_BFGAI_Fadilahnuryasin.ipynb   # app notebook (executed)
├── app/
│   ├── app.py        # Streamlit interface (Generate + Edit tabs)
│   └── logic.py      # generation / inpainting logic
├── assets/
│   ├── demo.gif                          # looping demo shown above
│   └── video_demo_aplikasi_BFGAI.mp4     # full demo video
└── requirements.txt
```

## How to run

**Notebooks (recommended):** open either notebook in Google Colab with a GPU
runtime (T4) and run all cells. The Pipeline notebook reproduces every
experiment with a fixed seed; the Streamlit notebook installs dependencies,
writes the app files, and exposes the app through an ngrok tunnel
(bring your own ngrok auth token).

**Streamlit app locally** (needs a CUDA GPU for reasonable speed):

```bash
pip install -r requirements.txt
streamlit run app/app.py
```

## Author

**Fadilah Nur Yasin** — Information Systems student at Horizon University
Indonesia, Next-Gen AI Engineer path at Asah led by Dicoding supported by GoTo.
