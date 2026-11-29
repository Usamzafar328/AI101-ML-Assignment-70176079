# Dataset: Real or Fake Job Posting Prediction (EMSCAD) (Task B1)

- **Source:** Kaggle (`shivamb/real-or-fake-fake-jobposting-prediction`) / Hugging Face mirror (`victor/real-or-fake-fake-jobposting-prediction`)
- **URL:** https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
- **Citation:** S. Vidros, C. Kolias, G. Kambourakis, and L. Akoglu, "Automatic detection of online recruitment frauds: Characteristics, methods, and a public dataset," *Future Internet*, vol. 9, no. 1, p. 6, 2017.
- **Licence:** CC0: Public Domain

## How to Download
Option 1 (Kaggle CLI, requires `~/.kaggle/kaggle.json`):
```bash
kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/
```
Option 2 (Automatic in `B1_notebook.ipynb`): downloads `fake_job_postings.csv` directly into `data/` from Hugging Face (`victor/real-or-fake-fake-jobposting-prediction`) if not already present locally. Raw CSV files are excluded from Git via `.gitignore`.
