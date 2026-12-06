# Dataset Access — Task C1: OPUS-100 English–Urdu Parallel Corpus

## Source
- **Dataset (Hugging Face):** https://huggingface.co/datasets/Helsinki-NLP/opus-100 (configuration: `en-ur`)
- **Pretrained Comparison Model (Hugging Face):** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur (MarianMT)

## How to Obtain
No manual download is required. Running `C1_notebook.ipynb` automatically fetches the official splits (`train`, `validation`, `test`) and the pretrained MarianMT model via the Hugging Face `datasets` and `transformers` libraries:

```python
from datasets import load_dataset
en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```

```python
from transformers import MarianMTModel, MarianTokenizer
tok = MarianTokenizer.from_pretrained("Helsinki-NLP/opus-mt-en-ur")
model = MarianMTModel.from_pretrained("Helsinki-NLP/opus-mt-en-ur")
```

## Notes
- Raw datasets, SentencePiece binary models, and PyTorch `.pt` checkpoints are excluded from Git via `.gitignore`.
- **Citations:**
  - B. Zhang et al., "Improving Massively Multilingual Neural Machine Translation and Zero-Shot Translation," *ACL*, 2020.
  - J. Tiedemann and S. Thottingal, "OPUS-MT — Building open translation services for the World," *EAMT*, 2020.
