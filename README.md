# CLIP-Count (CSE465 Final Project)

This repository contains the final project implementation for **CSE465**, exploring improvements to **CLIP-Count** for zero-shot object counting.

## What's Inside
- `cse465-clipcountproject_final.ipynb`: The complete Kaggle notebook containing the setup, model modifications, training loops, and experiments.

## Key Modifications
- Custom loss functions (`models/new_losses.py`)
- DINOv3 third-block integration (`models/dino_third_block.py`)
- Experiment runner scripts (`run.py`, `run_experiment.py`)

## How to Run
1. Open `cse465-clipcountproject_final.ipynb` in Kaggle (or a GPU-enabled environment).
2. Add your Hugging Face token as a Kaggle Secret named `DinoV3`.
3. Run the cells sequentially to generate the required scripts and start training/evaluation.
