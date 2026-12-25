# Arithmetic Recoverability: Deciding When to Abstain in Key Information Extraction from Damaged Receipts

A damaged field is **recoverable (R)** if the receipt's equations and legible fields determine its value uniquely, and **unrecoverable (U)** otherwise. This repository accompanies our study of whether extraction models answer or abstain correctly on such fields.

## Method
Constraint-Guided Solver Recovery (CGSR):
1. A vision-language model (Qwen2.5-VL-7B) transcribes the legible text.
2. A language model (Qwen2.5-7B) maps the text to receipt fields.
3. A deterministic solver computes each determined value or refuses.

## Benchmark
The test set has 225 receipts: 100 from CORD-v2 (with synthetic damage) and 125 physically damaged Indonesian receipts. It contains 290 scored damaged fields (64 R, 226 U).

## Key Results

| Method | Hallucination on U | Over-refusal on R | Correct recovery on R |
|---|---|---|---|
| Qwen2.5-VL-7B | 66.4% | 17.2% | 64.1% |
| CGSR | 26.5% | 75.0% | 15.6% |

CGSR hallucinates less but refuses more recoverable fields. The solver recovers all 64 R fields from true legible values, so the bottleneck is reading and field mapping.

## Repository Structure
- `notebooks/`: experiment code and prompts
- `Data/`: dataset description and download link
- `result/`: model outputs, tables, and figures

## Usage
1. Install the dependencies: `pip install -r requirements.txt`
2. Download the data (see `Data/README.md`).
3. Run the notebook in `notebooks/`. We ran the experiments on Kaggle with two NVIDIA T4 GPUs.

## Authors
Fitriana Puji Setyowati, Baiq Bening Rahmadiani, Diah Ayu NurFadilah, Zahwa Erinda Putri

## License
See `LICENSE` for the code. Images derived from CORD-v2 and the damage textures are distributed under CC BY 4.0.
