# Task B3 Dataset: Women's E-Commerce Clothing Reviews

- **Dataset Name:** Women's E-Commerce Clothing Reviews
- **Original Kaggle Source:** https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
- **Size:** 23,486 reviews × 10 feature/target columns (plus index column)
- **Target:** `Rating` (integer 1–5)
- **Leakage Rule:** `Recommended IND` is excluded from all input features.

## How to Download

Option 1 (Kaggle CLI, requires `~/.kaggle/kaggle.json`):
```bash
kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p data/
```

Option 2 (Direct CSV mirror fallback used if local file is absent):
`A3` / `B3_notebook.ipynb` automatically loads `data/Womens Clothing E-Commerce Reviews.csv` if present, or downloads it from the public GitHub mirror (`https://raw.githubusercontent.com/AFAgarap/ecommerce-reviews-analysis/master/Womens%20Clothing%20E-Commerce%20Reviews.csv`).
