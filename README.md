# AI-101 ML Assignment - Three Data Modalities

| | |
|---|---|
| **Name** | Moeeda Khan |
| **Roll No.** | 70173395 |
| **Section** | A |
| **Course** | AI-101 Introduction to Artificial Intelligence, The University of Lahore |
| **Instructor** | Dr. Muhammad Awais |

## Tasks attempted

One task from each pool (three graded tasks). No bonus tasks were attempted.

| Pool | Task | Notebook | Report |
|---|---|---|---|
| A - Numerical | A1: Breast Cancer Diagnosis | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | PDF in [A1_Breast_Cancer/](A1_Breast_Cancer/) |
| B - Numerical + Text | B1: Fake Job Postings | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | PDF in [B1_Fake_Job_Postings/](B1_Fake_Job_Postings/) |
| C - Sequence-to-Sequence | C1: English-to-Urdu Translation | [C1_notebook.ipynb](C1_English_Urdu_Translation/C1_notebook.ipynb) | PDF in [C1_English_Urdu_Translation/](C1_English_Urdu_Translation/) |

## Main results

All numbers below are taken from the notebook outputs and are measured on the test set.

**A1 - Breast Cancer (malignant = positive).** Logistic Regression was selected by cross-validation F1. Test recall 0.976, precision 1.000, F1 0.988, ROC-AUC 1.000 (1 false negative, 0 false positives). Seed: 1636.

**B1 - Fake Job Postings (fraud = positive).** Linear SVM was selected by validation F1. Test precision 0.881, recall 0.800, F1 0.839, PR-AUC 0.897. In the ablation study, text-only reached F1 0.833 and structured-only reached F1 0.450, so the combined model was best on PR-AUC.

**C1 - English to Urdu.** On 2,000 test pairs: GRU encoder-decoder with attention (beam search, k = 4) reached sacreBLEU 6.00 and chrF 22.44; the pretrained MarianMT model reached sacreBLEU 25.54 and chrF 45.73. Model 1 trained for 12.6 minutes on a Tesla T4 GPU (Google Colab).

## Repository structure

```
AI101-ML-Assignment-70173395/
|-- README.md
|-- AI_DISCLOSURE.md
|-- requirements.txt
|-- .gitignore
|-- A1_Breast_Cancer/
|   |-- A1_notebook.ipynb
|   |-- <report>.pdf
|   |-- figures/
|   `-- data/README.md
|-- B1_Fake_Job_Postings/   (same layout, plus result/ tables)
`-- C1_English_Urdu_Translation/   (same layout, plus results/ tables)
```

## How to run

1. Use Python 3.11 and install the packages: `pip install -r requirements.txt`
2. Open the notebook of the task you want to run in Jupyter or Google Colab.
3. Download the dataset as explained in the `data/README.md` file of that task folder.
4. Run the notebook from top to bottom. Random seeds are fixed in the first code cell of each notebook.

All three notebooks were run on Google Colab. C1 needs a GPU (Runtime > Change runtime type > T4 GPU).

## AI use

Generative AI was used in this work and is disclosed for every task in [AI_DISCLOSURE.md](AI_DISCLOSURE.md).
