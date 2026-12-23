# Rukhab Amir — Automated Bug Report Triage

## Project Overview
This project classifies software bug reports into one of five component categories. It uses text-processing techniques and a machine-learning classifier to suggest the component that is most likely responsible for a reported bug.

**Student:** Rukhab Amir  
**Project:** Automated Bug Report Triage  
**Group:** 8  
**Course/Section:** SE-23-B

## Problem Statement
Bug reports are often written as free-form text. Manually identifying the responsible software component can take time. This model attempts to automate the first stage of bug triage by reading a bug report and predicting its component category.

## Model Used
The Rukhab baseline model documented in the consolidated comparison notebook uses:

1. **TF-IDF (Term Frequency–Inverse Document Frequency):** Converts bug-report text into numerical features.
2. **Logistic Regression:** Uses the TF-IDF features to classify each report.

### Recorded Configuration
- `TfidfVectorizer(max_features=500, stop_words="english")`
- `LogisticRegression(C=10.0, random_state=42, max_iter=1000)`

## Dataset
The available demonstration workflow uses a synthetic dataset containing 1,000 bug reports and five categories:

- Platform-UI
- Platform-Core
- Text-Editor
- JDT-Debug
- PDE-UI

The notebook uses an 80/20 stratified train-test split with `random_state=42` (800 training records and 200 test records).

## Workflow
1. Load the bug-report dataset.
2. Separate report text and target category.
3. Split the data into training and testing sets.
4. Convert text into TF-IDF features.
5. Train the Logistic Regression classifier.
6. Predict categories for the test reports.
7. Evaluate the predictions using classification metrics.

## Reported Baseline Result
The consolidated baseline notebook records 100% accuracy, macro precision, macro recall, macro-F1 and weighted-F1 for the Rukhab Logistic Regression baseline on the supplied synthetic test split.

**Important:** These are results on synthetic demonstration data, not proof of real-world performance. Repeated or template-based examples can make the task artificially easy. The model should be evaluated again on the approved real project dataset before making real-world performance claims.

## Requirements
Install the Python libraries used by the workflow:

```bash
pip install numpy pandas scikit-learn
```

## How to Run
1. Open the Rukhab model's Jupyter Notebook in Jupyter Notebook or Google Colab.
2. Make sure the dataset file referenced by the notebook is available at the expected path.
3. Run the notebook cells from top to bottom.
4. Review the printed evaluation metrics and generated outputs.

## Limitations
- The available baseline comparison uses synthetic demonstration data.
- Synthetic or repeated text patterns may lead to overly optimistic evaluation results.
- Performance on real bug reports may be different.
- The dataset path must match the location used in the notebook.

## Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- TF-IDF
- Logistic Regression
- Jupyter Notebook / Google Colab

---
**Note:** This README describes the Rukhab Logistic Regression baseline documented in the available consolidated notebook. Confirm it against the final Week 3 Rukhab files before treating it as the definitive Week 3 documentation.
