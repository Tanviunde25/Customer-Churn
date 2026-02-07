- Project Title

Customer Churn Prediction using Machine Learning

- Goal

Predict which customers are likely to stop using a service (churn) using historical telecom customer data.

- Problem Statement

Customer churn directly impacts business revenue. This project builds a machine learning model to identify customers who are at risk of leaving, helping companies take proactive retention actions.

- Dataset

1. Dataset: Telco Customer Churn

2. Source: Kaggle / Public Telecom Dataset

3. File used: Telco-Customer-Churn.csv

- Technologies Used

1. Python

2. Pandas, NumPy

3. Matplotlib, Seaborn

4. Scikit-learn

- Steps Performed

1. Load and clean dataset

2. Remove unnecessary columns (customerID)

3. Encode categorical variables

4. Perform Exploratory Data Analysis (EDA)

5. Feature scaling using StandardScaler

6. Train Logistic Regression model

7. Evaluate using:

* Accuracy

* Recall

* ROC-AUC

- Model Used

Logistic Regression

- Evaluation Metrics

* Accuracy

* Recall

* ROC-AUC Score

These metrics help measure how well the model identifies churn customers.

- How to Run

pip install pandas matplotlib seaborn scikit-learn


Then:

python churn.py


(or run churn.ipynb in Jupyter Notebook)

Make sure Telco-Customer-Churn.csv is in the same folder.

- Output

* Churn distribution graph

* Printed Accuracy, Recall, ROC-AUC

- Business Use

1. Helps businesses

2. Identify high-risk customers

Improve retention strategies

Reduce revenue loss
