# AWID3 Wi-Fi Intrusion Detection System

## Project Overview

This project implements a machine learning-based intrusion detection system (IDS) for Wi-Fi networks using the AWID3 dataset. The system detects five specific Wi-Fi attacks (Deauth, KRACK, Kr00k, Rogue AP, and Evil Twin) and distinguishes them from normal network traffic using binary classification.

**Key Features:**

- Memory-efficient dataset extraction and processing
- Feature selection using Random Forest importance scores
- Four classifier comparison (Logistic Regression, Random Forest, XGBoost, LightGBM)
- Baseline vs balanced training comparison (Bonus Task)
- Comprehensive evaluation metrics (Precision, Recall, F1-Score, AUC-ROC)

---

```bash
├── data/
│ ├── raw/ # Original AWID3 CSV files (not included)
│ │ ├── 1.Deauth/
│ │ ├── 4.Rogue_AP/
│ │ ├── 5.Krack/
│ │ ├── 6.Kr00k/
│ │ └── 12.Evil_Twin/
│ └── processed/ # Generated during execution
│ ├── awid3_binary_base.csv
│ ├── X_train_imbalanced.csv
│ ├── y_train_imbalanced.csv
│ ├── X_train_balanced.csv
│ ├── y_train_balanced.csv
│ ├── X_test.csv
│ ├── y_test.csv
│ ├── confusion_matrix_best_model.png
│ └── feature_importance_best_model.png
│
├── scripts/
│ ├── 1_data_extraction.ipynb
│ ├── 2_preprocessing.ipynb
│ └── 3_training_evaluation.ipynb
│
├── report/ # Project report (PDF/DOCX)
│ └── Wi-Fi_IDS_Report.pdf
│
└── README.md
```

---

## Requirements

### Python Environment

```bash
# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt

pandas>=1.3.0
numpy>=1.21.0
scikit-learn>=1.0.0
xgboost>=1.5.0
lightgbm>=3.3.0
imbalanced-learn>=0.9.0
matplotlib>=3.4.0
seaborn>=0.11.0
jupyter>=1.0.0
```

## Dataset Setup

1.Download AWID3 Dataset from: https://icsdweb.aegean.gr/awid/

2.Extract the following CSV files into the data/raw/ directory:

    1.Deauth/*.csv

    4.Rogue_AP/*.csv

    5.Krack/*.csv

    6.Kr00k/*.csv

    12.Evil_Twin/*.csv

Expected folder structure:

```bash
data/raw/
├── 1.Deauth/
│   ├── part_001.csv
│   └── ...
├── 4.Rogue_AP/
│   └── ...
├── 5.Krack/
│   └── ...
├── 6.Kr00k/
│   └── ...
└── 12.Evil_Twin/
    └── ...
```

## Execution Instructions

Run the Jupyter notebooks in order:

### Script 1: Data Extraction

```bash
jupyter notebook scripts/1_data_extraction.ipynb
```

What it does:

    Reads CSV files from raw data directories

    Filters for selected attacks and normal traffic

    Labels: 0 = normal, 1 = attack

    Output: awid3_binary_base.csv

### Script 2: Preprocessing & Feature Selection

```bash
jupyter notebook scripts/2_preprocessing.ipynb
```

What it does:

    Handles missing values (median for numeric, mode for categorical)

    One-hot encoding for categorical features

    Min-Max scaling for numerical features

    Feature selection (Random Forest on 1% sample, top 25 features)

    Train-test split (70/30, stratified)

    Random undersampling for class balancing

    Saves imbalanced and balanced datasets

### Script 3: Training & Evaluation

```bash
jupyter notebook scripts/3_training_evaluation.ipynb
```

What it does:

    Trains 4 classifiers on imbalanced data (baseline)

    Trains 4 classifiers on balanced data (bonus)

    Evaluates with Precision, Recall, F1-Score, AUC-ROC

    Generates confusion matrix and feature importance plots

    Produces comparison tables (imbalanced vs balanced)

## Classifiers Used

| Classifier              | Type              | Key Parameters                          |
| :---------------------- | :---------------- | :-------------------------------------- |
| **Logistic Regression** | Linear            | `max_iter=1000`, `n_jobs=-1`            |
| **Random Forest**       | Ensemble          | `n_estimators=100`, `n_jobs=-1`         |
| **XGBoost**             | Gradient Boosting | `n_estimators=100`, `learning_rate=0.1` |
| **LightGBM**            | Gradient Boosting | `n_estimators=100`, `learning_rate=0.1` |

## Results Summary

### Performance on Imbalanced Data (Baseline)

| Model               |  F1-Score  |   Recall   | Precision  |
| :------------------ | :--------: | :--------: | :--------: |
| Logistic Regression |   0.9687   |   0.9473   |   0.9911   |
| **Random Forest**   | **0.9992** | **0.9991** | **0.9993** |
| XGBoost             |   0.9988   |   0.9984   |   0.9991   |
| LightGBM            |   0.9990   |   0.9988   |   0.9992   |

### Performance on Balanced Data (After Undersampling)

| Model               |  F1-Score  |   Recall   | Precision  |
| :------------------ | :--------: | :--------: | :--------: |
| Logistic Regression |   0.8907   |   0.9993   |   0.8033   |
| **Random Forest**   | **0.9970** | **0.9999** | **0.9941** |
| XGBoost             |   0.9945   |   0.9998   |   0.9892   |
| LightGBM            |   0.9960   |   0.9999   |   0.9921   |

## Key Findings

    Tree-based models (Random Forest, XGBoost, LightGBM) achieve near-perfect detection even without class balancing

    Class balancing improves Recall for logistic regression (+5.2%) but reduces Precision

    Trade-off acceptable for security applications where missing attacks is more costly than false alarms

## Bonus Task: Class Balancing Impact

The bonus task compares imbalanced vs balanced training:

| Model               | F1 (Imbalanced) | F1 (Balanced) | Improvement |
| :------------------ | :-------------: | :-----------: | :---------: |
| Logistic Regression |     0.9687      |    0.8907     |   -7.80%    |
| **Random Forest**   |     0.9992      |    0.9970     | **-0.22%**  |
| XGBoost             |     0.9988      |    0.9945     |   -0.43%    |
| LightGBM            |     0.9990      |    0.9958     |   -0.32%    |

Average improvement: -2.19%

Conclusion: While F1-Score slightly decreases, Recall becomes near-perfect for all models, which is critical for intrusion detection.

## Output Files Generated

| File                                | Description                          |
| :---------------------------------- | :----------------------------------- |
| `awid3_binary_base.csv`             | Extracted dataset with binary labels |
| `X_train_imbalanced.csv`            | Features (imbalanced training set)   |
| `y_train_imbalanced.csv`            | Labels (imbalanced training set)     |
| `X_train_balanced.csv`              | Features (balanced training set)     |
| `y_train_balanced.csv`              | Labels (balanced training set)       |
| `X_test.csv`                        | Features (test set)                  |
| `y_test.csv`                        | Labels (test set)                    |
| `confusion_matrix_best_model.png`   | Confusion matrix visualization       |
| `feature_importance_best_model.png` | Top 10 feature importance chart      |

## Troubleshooting

### Memory Issues

    The AWID3 dataset is large (8M+ training rows)

    Feature selection uses 1% sample to avoid crashes

    If still crashing, reduce sample_fraction to 0.005 (0.5%)

### Missing CSV Files

    Verify folder structure matches attack_dirs in Script 1

    Check that CSV files exist in each attack directory

### Import Errors

    Ensure all dependencies are installed

    Run pip install -r requirements.txt in your environment

## References

AWID3 Dataset Paper: DOI: 10.1109/ACCESS.2021.3061609

Shallow & Deep Learning Evaluation: DOI: 10.1109/ACCESS.2022.3183597

AWID3 Repository: https://icsdweb.aegean.gr/awid/

Class Imbalance Techniques: DOI: 10.1007/s10207-024-00958-1

## Author

MSc in Information and Communication Systems Security
Course: Wireless and Mobile Networks Security
Academic Year: 2025-2026
Authors: Mazis Georgios, Sarris Ioannis
