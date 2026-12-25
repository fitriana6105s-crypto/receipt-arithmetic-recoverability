# Results

The result files are available on Kaggle: <[kaggle-link](https://kaggle.com/datasets/6914d9e1428d2d27f575fe9e64300b06aa5eaa809470b8239efabc5c007a24c4)>

## Contents
- predictions/  Model outputs for each receipt (JSON/CSV)
- tables/       Result tables (CSV) and figures

## Methods
- PaddleOCR + regex
- Qwen2.5-VL-7B (standard prompt)
- Qwen2.5-VL-7B (abstention prompt)
- OCR-confidence abstention
- LayoutLMv3
- CGSR (proposed) and its ablations
