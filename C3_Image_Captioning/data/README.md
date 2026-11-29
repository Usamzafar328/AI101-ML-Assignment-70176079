# Dataset: Flickr8k Image Captioning (Task C3)

- **Source:** Kaggle (`adityajn105/flickr8k`) / Hugging Face mirror (`shivangibithel/Flickr8k`)
- **URL:** https://www.kaggle.com/datasets/adityajn105/flickr8k
- **Citation:** M. Hodosh, P. Young, and J. Hockenmaier, "Framing image description as a ranking task: Data, models and evaluation metrics," *JAIR*, vol. 47, pp. 853–899, 2013.
- **Licence:** Flickr Terms of Use (Research & Academic)

## How to Download
Option 1 (Kaggle CLI, requires `~/.kaggle/kaggle.json`):
```bash
kaggle datasets download -d adityajn105/flickr8k --unzip -p data/
```
Option 2 (Automatic in `C3_notebook.ipynb`): downloads `Images.zip` and `captions.txt` from Hugging Face (`shivangibithel/Flickr8k`) into `data/` if not already present. Raw images and extracted CNN feature caches are excluded from Git via `.gitignore`.
