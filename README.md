# Heart Disease Risk Prediction — Data Mining Assignment

This project builds and compares four classification models to predict whether a patient
has heart disease, using the **UCI Cleveland Heart Disease dataset**.

## Files

| File | What it is |
|------|------------|
| `Heart_Disease_Risk_Prediction.ipynb` | The main project — a Jupyter notebook with all the code, comments, results and charts. **This is the file to open and present.** |
| `Heart_Disease_Risk_Prediction.html` | A read-only version you can open in any web browser (no Jupyter needed) to quickly view everything. |
| `Heart_Disease_Risk_Prediction_Report.docx` | **The Actual Docs Report**  |
| `Defense_Study_Notes.md` | Q&A study sheet to prepare for the oral defense (50% of the grade). |
| `Heart_Disease_Risk_Prediction_Slides.pptx` | **The presentation slides** (12 slides) to present the project. Open in PowerPoint/Keynote and fill in your names on slide 1. |
| `data/processed.cleveland.data` | The raw dataset (303 patients), downloaded from the UCI repository. |
| `figures/` | The charts used inside the report (PNG images). |
| `requirements.txt` | The exact library versions used, in case you need to reinstall. |
| `venv/` | A self-contained Python environment with all libraries already installed. |


## How to open and run the notebook

Open the Terminal app, then copy-paste these commands:

```bash
cd "/Users/abrahamzayed/Downloads/Heart Disease Risk Prediction"
venv/bin/jupyter notebook Heart_Disease_Risk_Prediction.ipynb
```

This opens Jupyter in your browser. To run everything, click the menu:
**Run → Run All Cells**. Each cell runs in order from top to bottom.

> Tip: run the cells in order. Later cells depend on the data prepared in earlier ones.

## What the notebook does (matches the four assignment tasks)

1. **Data Preprocessing** – fills missing values (`ca`, `thal`), caps outliers with the IQR
   method, one-hot encodes the categorical columns, and standardises the numeric ones.
2. **Model Construction** – trains four classifiers: Decision Tree, KNN, SVM, Random Forest.
3. **Model Evaluation** – reports accuracy, precision, recall, F1-score, plus confusion
   matrices and a comparison bar chart.
4. **Feature Importance** – lists the Top 5 features that matter most for the prediction.

## Result summary

The **SVM** model performed best on the test set (Accuracy ≈ 0.92, F1 ≈ 0.91). The most
important features were `ca`, `thalach`, `thal` (normal), `oldpeak` and `chol`.

## Dataset source

UCI Machine Learning Repository — Heart Disease (Cleveland):
<https://archive.ics.uci.edu/ml/datasets/Heart+Disease>
