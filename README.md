# Financial Fraud Detection using Random Forest

This project implements a high-precision machine learning model to detect fraudulent financial transactions. Using the [Fraud Detection Dataset](https://www.kaggle.com/datasets/amanalisiddiqui/fraud-detection-dataset), the model achieves near-perfect recall and high precision by focusing on mathematical inconsistencies in transaction balances.

## 🚀 Performance Summary
The model was stress-tested on the entire dataset of **2.7 million transactions** (TRANSFER and CASH_OUT types):
* **Recall:** 100% (Caught 8,205 out of 8,213 frauds)
* **Precision:** 87% (Only ~1,200 false alarms out of 2.7M rows)
* **Overall Accuracy:** 99.7%

## 🧠 Feature Engineering (The "Secret Sauce")
The key to this model's performance wasn't just the algorithm, but the creation of "Inconsistency Features" that represent the logical "footprint" of a scam:

* **`error_balance_org`**: Calculates if the sender's balance changed by exactly the transaction amount.
* **`error_balance_dest`**: Checks if the receiver's balance increased correctly. In many fraud cases, the destination balance remains 0.0 even after a large transfer.
* **`is_merchant`**: A binary flag extracted from account IDs to distinguish between Customer-to-Customer and Customer-to-Merchant transactions.

## 🛠️ Tech Stack
* **Language:** Python
* **Environment:** Google Colab / Jupyter Notebook
* **Libraries:** Pandas, NumPy, Scikit-Learn, Seaborn, Matplotlib

## 📈 Methodology
1.  **Data Cleaning:** Filtered for `TRANSFER` and `CASH_OUT` types only.
2.  **Balancing:** Used under-sampling to create a 50/50 training split, ensuring the model learned fraud patterns effectively.
3.  **Model:** Implemented a `RandomForestClassifier` with 100 estimators.
4.  **Validation:** Performed a global validation on the original imbalanced dataset to ensure real-world reliability.

## 📂 How to Use
1. Clone the repository.
2. Ensure you have the [dataset](https://www.kaggle.com/datasets/amanalisiddiqui/fraud-detection-dataset) available.
3. Run the notebook to reproduce the results and feature importance plots.

---

