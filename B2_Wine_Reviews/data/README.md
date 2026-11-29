# Dataset: Wine Reviews (WineEnthusiast) (Task B2)

- **Source:** Kaggle (`zynicide/wine-reviews`, file `winemag-data-130k-v2.csv`)
- **URL:** https://www.kaggle.com/datasets/zynicide/wine-reviews
- **Citation:** Z. Thoutt, "Wine Reviews (130k WineEnthusiast reviews)," Kaggle, 2017. Scraped from WineEnthusiast.
- **Licence:** CC BY-NC-SA 4.0

## How to Download
Option 1 (Kaggle CLI, requires `~/.kaggle/kaggle.json`):
```bash
kaggle datasets download -d zynicide/wine-reviews --unzip -p data/
```
Option 2 (Automatic in `B2_notebook.ipynb`): if `data/winemag-data-130k-v2.csv` is missing, the notebook downloads the exact `winemag-data-130k-v2.csv` mirror into `data/`. Raw CSV files are excluded from Git via `.gitignore`.
