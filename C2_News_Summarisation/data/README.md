# Dataset: XSum (Extreme Summarisation) (Task C2)

- **Source:** Hugging Face (`EdinburghNLP/xsum`)
- **URL:** https://huggingface.co/datasets/EdinburghNLP/xsum
- **Citation:** S. Narayan, S. B. Cohen, and M. Lapata, "Don't give me the details, just the summary! Topic-aware convolutional neural networks for extreme summarization," in *Proc. EMNLP*, pp. 1797–1807, 2018.
- **Licence:** MIT / BBC News research use

## How to Download
No manual download is needed. `C2_notebook.ipynb` loads the official train/validation/test splits via Hugging Face `datasets`:
```python
from datasets import load_dataset
ds = load_dataset("EdinburghNLP/xsum")
```
Cached dataset files and fine-tuned checkpoints are excluded from Git via `.gitignore`.
