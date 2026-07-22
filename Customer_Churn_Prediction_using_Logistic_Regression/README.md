# Customer Churn Prediction using Logistic Regression

## Student Details

- **Name:** Avnish Singh
- **Registration Number:** 23BCE11090
- **Enrollment Number:** IN26011337
- **Batch Number:** 1A
- **Assignment:** Assignment - 2

---

# Objective

The objective of this project is to build a Machine Learning model using **Logistic Regression** to predict whether a telecom customer is likely to churn based on demographic information and service usage. The model helps identify customers who are at risk of leaving the company.

---

# Dataset

**Dataset Name:** Telco Customer Churn Dataset

**Kaggle Link:**  
https://www.kaggle.com/datasets/blastchar/telco-customer-churn

> **Note:** The dataset is not included in this repository. Please download it from the Kaggle link above.

---

# Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

# Methodology

1. Imported the required Python libraries.
2. Loaded the Telco Customer Churn dataset.
3. Explored the dataset and identified numerical and categorical features.
4. Converted the `TotalCharges` column to numeric format.
5. Handled missing values.
6. Removed the `customerID` column.
7. Encoded categorical variables using Label Encoding.
8. Split the dataset into 80% training data and 20% testing data.
9. Applied StandardScaler for feature scaling.
10. Trained a Logistic Regression model.
11. Predicted customer churn on the test dataset.
12. Evaluated the model using various performance metrics.

---

# Model Used

- Logistic Regression

---

# Evaluation Metrics

The model was evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

---

# Results

The Logistic Regression model successfully predicted customer churn with good classification performance. The evaluation metrics indicate that the model is effective in identifying customers who are likely to leave the telecom service.

---

# Conclusion

The Logistic Regression model effectively predicts customer churn using customer demographic and service-related information. Data preprocessing, feature encoding, handling missing values, and feature scaling improved the model's performance. Factors such as tenure, monthly charges, contract type, and internet services significantly influence customer churn. Although Logistic Regression is simple, efficient, and easy to interpret, it assumes a linear relationship between the input features and the target variable, which may limit its ability to capture complex customer behavior.

---

# Repository Structure

```
Customer-Churn-Prediction/
│
├── Assignment-2.ipynb
├── README.md
└── requirements.txt (Optional)
```

---

# How to Run

1. Clone this repository.

```bash
git clone https://github.com/Avnish2005Singh/CHURN-assignment2.git
```

2. Navigate to the project directory.

```bash
cd Customer-Churn-Prediction
```

3. Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

4. Download the dataset from Kaggle and place the CSV file in the project folder.

5. Open and run `Assignment-2.ipynb` using Jupyter Notebook or VS Code.

---

# Author

**Name:** AVNISH SINGH

**Registration Number:** 23BCE11090