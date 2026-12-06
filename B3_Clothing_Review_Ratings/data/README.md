# Dataset Access — Task B3: Women's E-Commerce Clothing Reviews

## Source
- **Primary Kaggle Dataset:** https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews (`23,486` rows × `10` columns)
- **Public Hugging Face Mirror (exact 23,486-row CSV):** https://huggingface.co/datasets/abayuu/Womens_Clothing_E-Commerce_Reviews

## How to Obtain
### Option 1: Automatic Download inside Notebook (No API Key Required)
Running `B3_notebook.ipynb` automatically loads the exact 23,486-row dataset via Hugging Face `datasets` if no local CSV is present in `data/`.

### Option 2: Download from Kaggle CLI
```bash
pip install kaggle
kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p data/
```
Place `Womens Clothing E-Commerce Reviews.csv` inside this `data/` folder. (Datasets are excluded from Git via `.gitignore`.)

## Important Leakage Note
The column `Recommended IND` is strictly excluded from all model features because customers fill it simultaneously with `Rating`.

## Licence
CC0: Public Domain (anonymised real commercial e-commerce reviews).
