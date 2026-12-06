# AI-101 Machine Learning Assignment — Training ML Models on Three Data Modalities

**Course:** Introduction to Artificial Intelligence (AI-101) — Fall 2026  
**Department:** Department of Intelligent Systems, The University of Lahore  
**Instructor:** Dr. Muhammad Awais, AI Architect  

## Student Details

| Field | Details |
| :--- | :--- |
| **Student Name** | Naveed Abbas |
| **SAP ID / Roll No.** | `70177923` |
| **Section** | `B` |
| **Graded Tasks Attempted** | **A1** (Pool A), **B3** (Pool B), **C1** (Pool C) |
| **Bonus (All 9 Tasks)** | No (3 graded tasks — 1 per pool) |
| **AI Use Disclosure** | [`AI_DISCLOSURE.md`](./AI_DISCLOSURE.md) |
| **Repository** | [https://github.com/70177923-beep/ai-assignment-ml-](https://github.com/70177923-beep/ai-assignment-ml-) |

---

## Graded Tasks & Deliverables

| Pool | Task ID & Title | Dataset | Executed Notebook | 2-Page Report PDF | LaTeX Source | Key Test-Set Result |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **Pool A** (Numerical) | **A1** — Breast Cancer Diagnosis | UCI Breast Cancer Wisconsin (ID 17, 569 × 30) | [`A1_notebook.ipynb`](./A1_Breast_Cancer_Diagnosis/A1_notebook.ipynb) | [`70177923_A1_Report.pdf`](./A1_Breast_Cancer_Diagnosis/report/70177923_A1_Report.pdf) | [`70177923_A1_Report.tex`](./A1_Breast_Cancer_Diagnosis/report/source/70177923_A1_Report.tex) | LogReg F1 **0.988**, ROC-AUC **0.9977**; SVM (RBF) calibrated recall **0.976** (1 FN) |
| **Pool B** (Mixed: Num + Text) | **B3** — Clothing Review Star Ratings | Women's E-Commerce Clothing Reviews (22,641 cleaned) | [`B3_notebook.ipynb`](./B3_Clothing_Review_Ratings/B3_notebook.ipynb) | [`70177923_B3_Report.pdf`](./B3_Clothing_Review_Ratings/report/70177923_B3_Report.pdf) | [`70177923_B3_Report.tex`](./B3_Clothing_Review_Ratings/report/source/70177923_B3_Report.tex) | LogReg (Balanced) Macro-F1 **0.488**, Ordinal MAE **0.440** (93.6% within ±1★); 3-Class Macro-F1 **0.646** |
| **Pool C** (Unstructured Seq2Seq) | **C1** — English→Urdu Translation | OPUS-100 (`en-ur`, 50k train / 2k test) | [`C1_notebook.ipynb`](./C1_English_Urdu_Translation/C1_notebook.ipynb) | [`70177923_C1_Report.pdf`](./C1_English_Urdu_Translation/report/70177923_C1_Report.pdf) | [`70177923_C1_Report.tex`](./C1_English_Urdu_Translation/report/source/70177923_C1_Report.tex) | Scratch BiGRU+Luong **3.87** greedy / **3.27** beam BLEU; Pretrained MarianMT **24.00** BLEU (**41.18** chrF) |

---

## Repository Structure

```text
AI101-ML-Assignment-70177923/
|-- README.md
|-- AI_DISCLOSURE.md
|-- requirements.txt
|-- .gitignore
|-- A1_Breast_Cancer_Diagnosis/
|   |-- A1_notebook.ipynb
|   |-- report/
|   |   |-- 70177923_A1_Report.pdf
|   |   `-- source/70177923_A1_Report.tex
|   |-- figures/
|   `-- data/README.md
|-- B3_Clothing_Review_Ratings/
|   |-- B3_notebook.ipynb
|   |-- report/
|   |   |-- 70177923_B3_Report.pdf
|   |   `-- source/70177923_B3_Report.tex
|   |-- figures/
|   `-- data/README.md
`-- C1_English_Urdu_Translation/
    |-- C1_notebook.ipynb
    |-- report/
    |   |-- 70177923_C1_Report.pdf
    |   `-- source/70177923_C1_Report.tex
    |-- figures/
    `-- data/README.md
```

---

## How to Reproduce

1. **Create a Python 3.11 environment and install dependencies:**
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # Linux/macOS:
   # source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Run each notebook end-to-end** (all datasets download automatically — see each task's `data/README.md`):
   ```bash
   jupyter nbconvert --to notebook --execute --inplace A1_Breast_Cancer_Diagnosis/A1_notebook.ipynb
   jupyter nbconvert --to notebook --execute --inplace B3_Clothing_Review_Ratings/B3_notebook.ipynb
   jupyter nbconvert --to notebook --execute --inplace C1_English_Urdu_Translation/C1_notebook.ipynb
   ```

3. **Reproducibility:** Every notebook fixes `RANDOM_STATE = 42` across Python, NumPy, scikit-learn, LightGBM, and PyTorch, fits all preprocessing/tokenisers strictly on the training split, and evaluates the held-out test split once.
