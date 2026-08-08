# ABG Motors Market Entry Analysis

## Project Overview
This project analyzes the potential entry of ABG Motors into the Indian automobile market using Machine Learning.

A Logistic Regression classification model was trained on historical Japanese customer data to predict whether a customer is likely to purchase a vehicle. The trained model was then applied to Indian customer data to estimate the number of potential buyers.

## Business Problem
ABG Motors wanted to evaluate whether entering the Indian automobile market would be viable.

The business target was to identify at least **10,000 potential buyers** in the Indian market.

## Datasets

- **JPN_Data.xlsx** — Contains 40,000 Japanese customer records. This dataset was used for model training and testing.
- **IN_Data.xlsx** — Contains 70,000 Indian customer records. This dataset was used for final market prediction.

The Japanese dataset was divided into:
- **70% Training Data**
- **30% Testing Data**

## Technologies Used
- Python 3
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Model
**Logistic Regression**

Logistic Regression was selected because the target variable `PURCHASE` represents a binary classification problem:

- `0` — No Purchase
- `1` — Purchase

## Project Workflow
1. Data Loading
2. Data Quality Checks
3. Data Preprocessing
4. Exploratory Data Analysis (EDA)
5. Feature Engineering
6. Train-Test Split (70:30)
7. Logistic Regression Model Training
8. Model Evaluation
9. Indian Market Prediction
10. Business Decision

## Model Evaluation
The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

**Model Accuracy: ~68.4%**

## Final Result
The trained model predicted approximately **67,457 potential buyers out of 70,000 Indian customers**.

Since the predicted number of potential buyers is significantly higher than the company's target of **10,000 customers**, the analysis supports ABG Motors' potential entry into the Indian automobile market.

## Key Limitation
The model was trained on Japanese customer behavior and applied to Indian customer data. Differences in economic conditions, customer preferences, and purchasing behavior between the two markets may affect the accuracy of the prediction.

## Future Scope
- Compare Logistic Regression with Random Forest, Gradient Boosting, and XGBoost
- Include additional customer and market-related features
- Validate predictions using actual Indian sales data
- Develop an interactive Power BI or Tableau dashboard

## Author
**Ishika Rai**

B.Tech — Computer Science and Engineering  
Birla Institute of Technology, Mesra — Off Campus Deoghar

[LinkedIn Profile](https://www.linkedin.com/in/ishika-rai-545291301)


