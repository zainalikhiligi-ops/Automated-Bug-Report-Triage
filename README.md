# Automated-Bug-Report-Triage
# Zain's Machine Learning Model
## Automated Bug Report Triage using TF-IDF and Calibrated LinearSVC

### 1. Project Overview
This project develops a Machine Learning model for Automated Bug Report Triage. The model analyzes the text of software bug reports and automatically classifies them into one of five predefined categories.

### 2. Problem Statement
Manually classifying a large number of software bug reports is time-consuming. This model aims to automate the classification process by learning patterns from bug report text.

### 3. Model Information

- **Model Name:** Calibrated LinearSVC
- **Feature Extraction:** TF-IDF
- **Calibration Method:** Sigmoid
- **Cross Validation:** 5-Fold
- **Classification Type:** Multi-Class Text Classification
- **Number of Classes:** 5
- **Random Seed:** 42

### 4. Dataset Information

The project uses a synthetic bug report dataset containing 1,000 records.

| Category | Records |
|---|---:|
| Platform-UI | 174 |
| Platform-Core | 201 |
| Text-Editor | 205 |
| JDT-Debug | 186 |
| PDE-UI | 234 |
| **Total** | **1,000** |

### 5. Data Preprocessing

TF-IDF Vectorization is used to convert text into numerical features.

Configuration:
- Maximum Features: 500
- Stop Words: English
- Train-Test Split: 80:20
- Training Records: 800
- Testing Records: 200
- Stratification: Enabled

### 6. Model Architecture

The model uses the following pipeline:

1. Input bug report text.
2. TF-IDF feature extraction.
3. Linear Support Vector Classifier.
4. Sigmoid probability calibration.
5. Bug category prediction.

### 7. Model Evaluation

The supplied test results report:

- Accuracy: 100%
- Precision: 100%
- Recall: 100%
- F1-Score: 100%

All 200 test predictions were reported as correct.

**Important:** These results are based on synthetic, fixed-template data. They do not establish equivalent performance on real-world bug reports.

### 8. Project Files

- `zain_train.py` — Python model training script.
- `zain_final_model.ipynb` — Jupyter Notebook.
- `zain_test_predictions.csv` — Test predictions.
- `logs/` — Training logs and evaluation results.
- `plots/` — Confusion matrix, learning curve and ablation results.
- `visual_results/` — Qualitative prediction results.

### 9. Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

### 10. How to Run

Install the required libraries:

```bash
pip install numpy pandas scikit-learn matplotlib jupyter
```

Open the Jupyter Notebook:

```bash
jupyter notebook zain_final_model.ipynb
```

Alternatively, run the Python script:

```bash
python zain_train.py
```

Make sure the dataset path in the script matches the actual location of `synthetic_bug_reports_dataset.csv`.

### 11. Limitations

- The dataset contains synthetic bug reports.
- Fixed text templates may make classification easier.
- Real-world performance requires testing on genuine, diverse bug reports.
- Results should not be treated as proof of perfect real-world accuracy.

### 12. Conclusion

The project demonstrates an automated five-class bug report classification system using TF-IDF and Calibrated LinearSVC. It provides a reproducible demonstration of text preprocessing, model training, prediction and evaluation.

**Developed by:** Zain  
**Section:** SE-23-B  
**Project:** Week 3 Machine Learning SubmissionMachine Learning-based Automated Bug Report Classification using TF-IDF, LinearSVC, and Logistic Regression. Week 3 project featuring two independently trained models, a synthetic bug reports dataset, and performance evaluation.
