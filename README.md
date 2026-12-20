# credit-card-fraud-detection
Credit card fraud detection using Python, scikit-learn, and imbalanced classification metrics.

Machine learning project to identify fraudulent credit card transactions using Python and scikit-learn.

## Problem Statement
Credit card fraud datasets are heavily imbalanced, meaning standard accuracy alone can be misleading. This project explores the transaction data, handles class imbalance, trains classification model(s), and evaluates performance using fraud-focused metrics.

## Dataset
- **File required:** `creditcard.csv` (not included in this repository due to file size limits)
- **Source:** [Add link to the dataset source, e.g., Kaggle]
- **Features:** Time, Amount, anonymized PCA components (`V1`–`V28`), and target label `Class` (`0` = legitimate, `1` = fraud).

## Workflow
1. Load and inspect transaction data and class distribution.
2. Split into training and testing sets.
3. Scale numeric features and address class imbalance *(update with the exact steps you used, e.g., `StandardScaler`, `stratify=y`, `class_weight="balanced"`, or SMOTE)*.
4. Train and evaluate model(s).

## Results
| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression | [value] | [value] | [value] | [value] | [value] |

*(Add a row for each additional model you compare, and note your key takeaway—for example, how well the model minimizes missed fraud.)*

## How to Run
1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/credit-card-fraud-detection.git
   cd credit-card-fraud-detection
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Download `creditcard.csv` from the source link above and place it in the project folder (or upload it to Google Colab).
4. Open and run `credit_card_fraud_detection.ipynb`.
