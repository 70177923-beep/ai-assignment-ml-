# Dataset Access — Task B2: Wine Reviews (WineEnthusiast)

- **Primary Kaggle Source:** https://www.kaggle.com/datasets/zynicide/wine-reviews (`winemag-data-130k-v2.csv`)
- **Hugging Face Mirror:** https://huggingface.co/datasets/spawn99/wine-reviews
- **How to Obtain:** `B2_notebook.ipynb` loads automatically from Hugging Face if `data/winemag-data-130k-v2.csv` is absent, or run `kaggle datasets download -d zynicide/wine-reviews --unzip -p data/`. Exact duplicate reviews are removed before train/val/test splitting.
- **Licence:** CC BY-NC-SA 4.0.
