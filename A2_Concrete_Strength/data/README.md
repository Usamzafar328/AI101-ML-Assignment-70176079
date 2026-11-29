# Dataset: Concrete Compressive Strength (Task A2)

- **Source:** UCI Machine Learning Repository (ID 165)
- **URL:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Citation:** I.-C. Yeh, "Modeling of strength of high-performance concrete using artificial neural networks," *Cement and Concrete Research*, vol. 28, no. 12, pp. 1797–1808, 1998. UCI ML Repository DOI: `10.24432/C5PK67`.
- **Licence:** CC BY 4.0

## How to Download
Run `A2_notebook.ipynb` (which automatically fetches the dataset via `ucimlrepo.fetch_ucirepo(id=165)` or direct UCI archive download into `data/`), or run:
```python
from ucimlrepo import fetch_ucirepo
concrete = fetch_ucirepo(id=165)
```
Raw dataset files in `data/` are excluded from Git via `.gitignore`.
