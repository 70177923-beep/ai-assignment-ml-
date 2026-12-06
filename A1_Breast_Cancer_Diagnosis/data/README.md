# Dataset Access — Task A1: Breast Cancer Wisconsin (Diagnostic)

## Source
- **UCI Machine Learning Repository (ID 17):** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Scikit-learn built-in loader:** `sklearn.datasets.load_breast_cancer()`

## How to Obtain
No manual download is required. Running `A1_notebook.ipynb` automatically loads the dataset via scikit-learn:

```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```

Alternatively, via `ucimlrepo`:
```python
from ucimlrepo import fetch_ucirepo
bc = fetch_ucirepo(id=17)
```

## Citation & Licence
- **Citation:** W. N. Street, W. H. Wolberg, and O. L. Mangasarian, "Nuclear feature extraction for breast tumor diagnosis," *IS&T/SPIE Symposium on Electronic Imaging*, vol. 1905, pp. 861–870, 1993.
- **Licence:** CC BY 4.0 (UCI Machine Learning Repository).
