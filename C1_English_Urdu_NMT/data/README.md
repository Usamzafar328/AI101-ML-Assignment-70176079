# Dataset: OPUS-100 English–Urdu (Task C1)

- **Source:** Hugging Face (`Helsinki-NLP/opus-100`, config `en-ur`)
- **URL:** https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Citation:** B. Zhang, P. Williams, I. Titov, and R. Sennrich, "Improving massively multilingual neural machine translation and zero-shot translation," in *Proc. ACL*, pp. 1628–1639, 2020.
- **Licence:** CC0 / OPUS public corpus licences

## How to Download
No manual download is needed. `C1_notebook.ipynb` loads the dataset via Hugging Face `datasets`:
```python
from datasets import load_dataset
ds = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
Pretrained comparison model: `Helsinki-NLP/opus-mt-en-ur`. Cached data and model checkpoints are excluded from Git via `.gitignore`.
