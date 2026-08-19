# Adversarial Learning for Mark Verification

This repository contains experiments on adversarial learning for visual mark verification models. The main experiment studies a U-Net-based perturbation generator against a frozen pairwise image similarity model, including evaluation under image transformations such as small rotation, blur, shift, scale, brightness, and contrast changes.

## Repository Structure

```text
environment.yml
notebooks/
  Adversarial_Training_Main_Vote_Transforms.ipynb
  plot.ipynb
results/
  eval_fixed_transforms_seed42.json
  eval_random_single_transform_seed42.json
  evaluation_results_main_seed42.json
  clip_clean_eval_results.json
  diff_pgd_pair_eval_results.json
figures/
  *.png
  *.pdf
```

## Data and Weights

Dataset files and model checkpoints are not included in the repository. Place local data and weights in the expected project paths before running the notebooks or scripts.

Expected local inputs:

```text
data/train_data
data/val_data
data/test_data
model_weight.h5
```

## Main Experiment

Open and run:

```text
notebooks/Adversarial_Training_Main_Vote_Transforms.ipynb
```

This notebook:

1. Loads the frozen DenseNet-based pairwise victim model.
2. Builds a balanced training split for adversarial learning.
3. Trains a U-Net perturbation generator.
4. Evaluates clean and adversarial pairs.
5. Evaluates performance under fixed and random image transformations.

## Plotting

Use:

```text
notebooks/plot.ipynb
```

The plotting notebook uses the JSON files in `results/` to reproduce the summary figures.

## Environment

Create the environment from:

```bash
conda env create -f environment.yml
```

Then activate the environment and run the notebooks from the repository root.
