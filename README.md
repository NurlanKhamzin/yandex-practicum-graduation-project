# 📘 Graduation Project Description: Telecom
The telecom operator “TeleDom” wants to reduce customer churn. To do this, employees will offer promo codes and special deals to users who are likely to cancel their contracts.
To identify such users in advance, TeleDom needs a predictive model that can forecast whether a customer will terminate their contract. The team has collected personal data, tariff information, and service usage for a number of clients.

## 📡 Description of Services
TeleDom offers two main types of services:

- Landline phone service — phones can be connected to multiple lines
- Internet service — either via:
  - DSL (Digital Subscriber Line)
  - Fiber optic cable

- Additional services include:
  - Internet security: antivirus (Device Protection) and website blocking (Online Security)
  - Tech Support: dedicated support line
  - Online Backup: cloud storage for data backups
  - Streaming TV and Streaming Movies

Customers can pay monthly or annually, with various payment methods and the option for paperless billing.

## 🗃️ Data Description
Data is stored in a SQLite database — a single .db file containing multiple tables:

*contract* table:
- customerID: customer ID
- BeginDate: contract start date
- EndDate: contract end date
- Type: payment type (monthly or yearly)
- PaperlessBilling: paperless billing option
- PaymentMethod: payment method
- MonthlyCharges: monthly charges
- TotalCharges: total charges

*personal* table:
- customerID: customer ID
- gender: gender
- SeniorCitizen: whether the customer is a senior
- Partner: whether the customer has a partner
- Dependents: whether the customer has dependents

*internet* table:
- customerID: customer ID
- InternetService: connection type
- OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies: service usage flags

*phone* table:
- customerID: customer ID
- MultipleLines: multiple phone lines
- All contract data is current as of February 1, 2020.

## 🛠️ Project Instructions
### Step 1: Load the Data
Connect to the SQLite database using the .db file. Use this command in a Jupyter Notebook cell:

```python
!wget https://code.s3.yandex.net/data-scientist/ds-plus-final.db
```
Then connect using:

```python
import os
import pandas as pd
from sqlalchemy import create_engine

path_to_db = 'ds-plus-final.db'
engine = create_engine(f'sqlite:///{path_to_db}', echo=False)
```
Set a constant RANDOM_STATE equal to the date you start the project. Example: if you start on September 1, 2022 → RANDOM_STATE = 10922
Use this constant for all random operations (e.g., train-test split).

### Step 2: Exploratory Data Analysis & Preprocessing
- Check that all tables contain data
- Confirm the number of tables matches the project description

For each table:

- Analyze missing values, anomalies, and feature distributions
- Handle anomalies based on telecom service logic
- Merge tables by customerID so each customer has one row
- Generate new features (e.g., contract duration)
- Use EndDate as the target variable

Then:

- Analyze the merged dataset
- Fill missing values
- Visualize feature distributions
- Plot churn vs. retention for each feature
- Perform correlation analysis

Prepare data for modeling:

- Select relevant features
- Avoid using raw dates as input features
- If you create a “contract duration” feature, don’t use it alongside other derived features from BeginDate (to avoid target leakage)

Split data:

```python
test_size = 0.25
```
Prepare training and test sets based on model requirements.

### Step 3: Train the Model
Explore these model types:

- Decision Tree or Random Forest
- Boosting algorithms
- Neural Networks

Evaluate models using ROC-AUC. Choose the best model based on cross-validation ROC-AUC.
Tune at least two hyperparameters for one model. Use automated tools like:

- GridSearchCV
- RandomizedSearchCV
- OptunaSearchCV
- Optuna

### Step 4: Test and Demonstrate the Model
- Evaluate the best model on the test set
- Target ROC-AUC: ≥ 0.85
- Also report accuracy for interpretability
- Plot the confusion matrix, precision, and recall

Analyze feature importance and investigate one key feature:
- Plot its relationship with the target variable

### Step 5: Final Summary
- Summarize your findings
- Suggest ways to improve the model
- Provide business recommendations to TeleDom
