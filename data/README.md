# Data

Download from Kaggle: <[dataset-link](https://kaggle.com/datasets/ef52b6f0aae211faedc82c2c45455f88509d3bbce6ed984894461226aec5de95)>

## Contents
- dev/          CORD-v2 receipts (validation split) with synthetic damage
- test/         CORD-v2 receipts (test split) with synthetic damage
- physical/     Physically damaged Indonesian receipts (redacted) and annotations
- textures.zip  Burn, stain, and water textures used for synthetic damage

## Usage
Download the dataset and extract any zip files before running the notebook.
Then update the data paths in `notebooks/experiment.ipynb`.

Synthetic damage is generated with BASE_SEED = 42. Physical receipts were
damaged by hand and do not use the textures.

## License
The damage textures and the images derived from CORD-v2 are distributed
under CC BY 4.0.

Source: Park et al., "CORD: A Consolidated Receipt Dataset for Post-OCR Parsing."
