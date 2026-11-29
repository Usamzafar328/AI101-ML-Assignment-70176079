# AI-101 Machine Learning Assignment — Three Data Modalities (All 9 Tasks)

| Field | Details |
| :--- | :--- |
| **Student Name** | Usama Zafar |
| **Roll No. / SAP ID** | 70176079 |
| **Section** | A |
| **Course** | AI-101 Introduction to Artificial Intelligence (Fall 2026) |
| **Instructor** | Dr. Muhammad Awais, AI Architect |
| **Department** | Department of Intelligent Systems, The University of Lahore |
| **Repository** | https://github.com/Usamzafar328/AI101-ML-Assignment-70176079 |

## Graded & Bonus Tasks Overview

- **Three Primary Graded Tasks (one per pool):** `A2` (Concrete Compressive Strength), `B1` (Fraudulent Job Postings), `C3` (Image Captioning)
- **Six Bonus Tasks (completing all 9 tasks):** `A1`, `A3`, `B2`, `B3`, `C1`, `C2`

| Pool | Task ID | Title | Role | Notebook | Report PDF |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Pool A | `A1` | Breast Cancer Diagnosis | Bonus | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70176079_A1_Report.pdf](A1_Breast_Cancer/report/70176079_A1_Report.pdf) |
| Pool A | `A2` | Concrete Compressive Strength | **Graded** | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70176079_A2_Report.pdf](A2_Concrete_Strength/report/70176079_A2_Report.pdf) |
| Pool A | `A3` | Dry Bean Variety Recognition | Bonus | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70176079_A3_Report.pdf](A3_Dry_Bean/report/70176079_A3_Report.pdf) |
| Pool B | `B1` | Fraudulent Job Postings Detection | **Graded** | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70176079_B1_Report.pdf](B1_Fake_Job_Postings/report/70176079_B1_Report.pdf) |
| Pool B | `B2` | Wine Critic Score Prediction | Bonus | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70176079_B2_Report.pdf](B2_Wine_Reviews/report/70176079_B2_Report.pdf) |
| Pool B | `B3` | Clothing Review Star Rating | Bonus | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70176079_B3_Report.pdf](B3_Clothing_Reviews/report/70176079_B3_Report.pdf) |
| Pool C | `C1` | English-to-Urdu Neural Machine Translation | Bonus | [C1_notebook.ipynb](C1_English_Urdu_NMT/C1_notebook.ipynb) | [70176079_C1_Report.pdf](C1_English_Urdu_NMT/report/70176079_C1_Report.pdf) |
| Pool C | `C2` | Abstractive BBC News Summarisation | Bonus | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70176079_C2_Report.pdf](C2_News_Summarisation/report/70176079_C2_Report.pdf) |
| Pool C | `C3` | Image Captioning (CNN + LSTM) | **Graded** | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70176079_C3_Report.pdf](C3_Image_Captioning/report/70176079_C3_Report.pdf) |

## How to Reproduce

1. Create a Python 3.11+ environment and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Follow each task folder's `data/README.md` (or run the top download cell inside each notebook, which automatically fetches the dataset if not already present in `data/`).
3. Run any notebook top-to-bottom in Jupyter:
   ```bash
   jupyter nbconvert --to notebook --execute --inplace A2_Concrete_Strength/A2_notebook.ipynb
   ```
4. All figures are saved to each task's `figures/` directory and embedded in the two-page IEEE reports under `report/`.
5. See [AI_DISCLOSURE.md](AI_DISCLOSURE.md) for full generative AI usage disclosure.
