# Task C1 Dataset: OPUS-100 (English–Urdu)

- **Dataset Name:** OPUS-100 (`en-ur` configuration)
- **Hugging Face Source:** https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Comparison Model:** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **Size:** ~753k training pairs, 2,000 validation pairs, 2,000 test pairs (a cleaned 50k–100k training subset is used per task instructions).
- **Citation:** Biao Zhang, Philip Williams, Ivan Titov, and Rico Sennrich, "Improving Massively Multilingual Neural Machine Translation and Zero-Shot Translation," *ACL*, 2020.

## How to Download

Loaded automatically via Hugging Face `datasets` in `C1_notebook.ipynb`:
```python
from datasets import load_dataset
en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
