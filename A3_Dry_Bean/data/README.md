# Dataset: Dry Bean Dataset (Task A3)

- **Source:** UCI Machine Learning Repository (ID 602)
- **URL:** https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
- **Citation:** M. Koklu and I. A. Ozkan, "Multiclass classification of dry beans using computer vision and machine learning techniques," *Computers and Electronics in Agriculture*, vol. 174, 105507, 2020. UCI ML Repository DOI: `10.24432/C50S4B`.
- **Licence:** CC BY 4.0

## How to Download
Run `A3_notebook.ipynb` (which fetches the dataset automatically via `ucimlrepo.fetch_ucirepo(id=602)` or UCI archive zip into `data/`), or run:
```python
from ucimlrepo import fetch_ucirepo
beans = fetch_ucirepo(id=602)
```
Raw dataset files in `data/` are excluded from Git via `.gitignore`.
