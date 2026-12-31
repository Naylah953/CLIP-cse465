# CLIP-Count (CSE465 Final Project)

This repository contains the final project implementation for **CSE465**, exploring improvements to **CLIP-Count** for zero-shot object counting.

## What's Inside
- `clipCount.ipynb`: The complete Kaggle notebook containing the setup, model modifications, training loops, and experiments.
- `requirements.txt`: Python package dependencies required to run the project.

## Key Modifications
- Custom loss functions (`models/new_losses.py`)
- DINOv3 third-block integration (`models/dino_third_block.py`)
- Experiment runner scripts (`run.py`, `run_experiment.py`)

## Dataset
This project uses the **FSC147_384_V2** dataset. The notebook expects the following structure mapped under `data/FSC`:
- `images_384_VarV2/`
- `gt_density_map_adaptive_384_VarV2/`

## How to Run
1. Open `clipCount.ipynb` in Kaggle (or a GPU-enabled environment).
2. Add the **FSC147_384_V2** dataset to your environment.
3. Add your Hugging Face token as a Kaggle Secret named `DinoV3`.
4. Install the dependencies from `requirements.txt`.  
   *(Note: On Kaggle's base image, `jax`, `jaxlib`, `tensorboard`, and `tensorflow` are uninstalled in the setup cell to avoid conflicts with `pytorch-lightning==2.1.3` and `tensorboardX`.)*
5. Run the cells sequentially to generate the required scripts and start training/evaluation.
