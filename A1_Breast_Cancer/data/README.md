# Dataset: Breast Cancer Wisconsin (Diagnostic) (Task A1)

- **Source:** UCI Machine Learning Repository (ID 17) / `scikit-learn` built-in dataset
- **URL:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Citation:** W. Wolberg, O. Mangasarian, N. Street, and W. Street, "Breast Cancer Wisconsin (Diagnostic)," UCI Machine Learning Repository, 1995. DOI: `10.24432/C5DW2B`.
- **Licence:** CC BY 4.0

## How to Load
No manual download is required. `A1_notebook.ipynb` loads it directly via:
```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```
(Or via `from ucimlrepo import fetch_ucirepo; fetch_ucirepo(id=17)`.)
