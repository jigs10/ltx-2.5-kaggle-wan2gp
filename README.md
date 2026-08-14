# LTX-2.5 22B on Kaggle with Wan2GP

Run **LTX-2.5 22B Distilled NVFP4** on a free Kaggle T4 GPU using Wan2GP.

This notebook is designed to keep the large model files in `/tmp` instead of `/kaggle/working`, helping avoid filling Kaggle's working disk.

**Full video tutorial:** [https://youtu.be/h0G0GlE-7zI?si=EvDqm9dx7WiZmPMa](https://youtu.be/h0G0GlE-7zI?si=EvDqm9dx7WiZmPMa)

## What this uses

* **Model:** LTX-2.5 22B Distilled NVFP4
* **Text encoder:** Gemma 4 12B INT8 ConvRot
* **GPU:** Kaggle NVIDIA T4
* **Resolution:** 480p
* **Default duration:** ~5 seconds
* **Diffusion steps:** 8
* **Additional processing:** 3 post-processing/upscaling steps
* **Batch size:** 1
* **Framework:** Wan2GP

## Approximate Generation Time

On a Kaggle T4, generation can take approximately:

* **5-second video:** ~15 minutes
* **10-second video:** ~30 minutes

Actual times can vary depending on GPU availability, resolution, settings, and additional processing.

## NVFP4 Fallback

The T4 does not have optimized NVFP4 kernels, so you may see:

`NVFP4: kernels unavailable; using fallback.`

and:

`NVFP4: linear fallback`

This is expected on the T4. The model can still run successfully, but the fallback implementation is slower than optimized NVFP4 execution on compatible hardware.

## Model Files

### Main checkpoint

`ltx-2.5-22b-distilled_diffusion_model_nvfp4.safetensors`

The checkpoint is approximately 14 GB.

### Text encoder

`gemma4-12b-ltx-v1_int8_convrot.safetensors`

The notebook downloads these files into `/tmp/ltx2.5`.

Wan2GP automatically downloads the required supporting LTX-2.5 components when needed, including the video/audio VAEs, vocoder, embedding connectors, and upscalers.

## How to Use

1. Open the notebook in Kaggle.
2. Enable a **GPU accelerator**.
3. Run the cells in order.
4. The model and text encoder will be downloaded into `/tmp/ltx2.5`.
5. Launch Wan2GP using the final launch cell.
6. Open the Gradio URL provided by Wan2GP.
7. Select **LTX-2.5 22B Distilled NVFP4**.
8. After selecting LTX-2.5 22B Distilled NVFP4, open Model Configuration.
9. Set Main Checkpoint to:
/tmp/ltx2.5/ltx-2.5-22b-distilled_diffusion_model_nvfp4.safetensors
8. Set Text Encoder Checkpoint to:
/tmp/ltx2.5/gemma4-12b-ltx-v1/gemma4-12b-ltx-v1_int8_convrot.safetensors
9. Make sure both paths are local so Wan2GP doesn't download them again.
10. For the first test, use 480p, around 5 seconds, and 8 steps.

## Important

The `/tmp` directory is temporary. Downloaded model files will need to be downloaded again when starting a new Kaggle runtime.

Saving the Kaggle notebook version does not preserve the files stored in `/tmp`.

## Credits

This notebook uses:

* [Lightricks LTX-2.5](https://huggingface.co/Lightricks)
* [DeepBeepMeep LTX-2 / Wan2GP](https://github.com/deepbeepmeep/Wan2GP)
* [Kaggle](https://www.kaggle.com/)
