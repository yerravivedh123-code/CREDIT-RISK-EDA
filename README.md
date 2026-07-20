# CREDIT-RISK-EDA

Exploratory Data Analysis (EDA) on a credit risk dataset to uncover patterns, relationships, and insights that help in understanding loan default risk.

## Problem Statement

Loan providers often face a difficult decision when approving credit applications. If they approve a loan for someone who later defaults, they may suffer financial loss. If they reject a customer who would have repaid properly, they lose business opportunities.

This project uses exploratory data analysis to identify patterns in applicant data that may indicate whether a customer is likely to face payment difficulties. The goal is to support better lending decisions using data-driven insights.

## Business Objective

The main objective of this analysis is to:
- Understand the characteristics of applicants who are more likely to default.
- Identify important variables that influence repayment behavior.
- Help the lender reduce financial risk while avoiding rejection of good customers.

## Dataset Description

This project uses a credit risk dataset with the following files:

- `application_data.csv`: Contains client information at the time of loan application.
- `previous_application.csv`: Contains data about the client’s previous loan applications.
- `columns_description.csv`: Data dictionary describing the meaning of the variables.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Workflow

### 1. Data Loading
The dataset is loaded and the structure of the data is examined to understand:
- Number of rows and columns
- Data types
- Missing values
- Duplicate records
- Basic summary statistics

### 2. Data Cleaning
The raw data is cleaned by:
- Handling missing values
- Removing unnecessary or duplicate columns
- Fixing incorrect data types
- Checking for outliers and extreme values
- Creating a cleaner dataset for analysis

### 3. Univariate Analysis
Individual variables are analyzed to understand their distribution, such as:
- Income
- Loan amount
- Age
- Employment status
- Credit history

This helps identify the general profile of applicants and the spread of important features.

### 4. Segmented Analysis
The data is divided into groups to compare customers who:
- Repaid properly
- Had payment difficulties

This helps reveal how different applicant characteristics relate to default risk.

### 5. Bivariate Analysis
Relationships between variables are explored, such as:
- Income vs default behavior
- Loan amount vs repayment ability
- Employment type vs risk level
- Age vs likelihood of default

### 6. Correlation Analysis
Correlation heatmaps and related plots are used to identify:
- Strongly related features
- Redundant variables
- Features that may be useful for prediction later

### 7. Key Insights
From the EDA, important business insights are extracted and summarized.

## Important Questions Explored

- Which applicant features are most associated with loan default?
- Do higher-income applicants show lower risk?
- Does age or employment type affect repayment behavior?
- Are there trends in loan amount, credit history, or family status?
- Which features are useful for risk-based lending decisions?

## Main Findings

You can update this section with your actual notebook results. Example findings may include:

- Applicants with lower income may show higher default risk.
- Customers with weaker credit history may be more likely to face payment difficulties.
- Certain employment categories may be associated with more stable repayment patterns.
- Loan amount and income level together may influence default probability.
- Older applicants may show a lower tendency to default in some cases.

## Conclusion

This project demonstrates how exploratory data analysis can be used in credit risk assessment. By analyzing customer and loan-level data, we can identify patterns that may help a lending company make more informed decisions.

The insights from this analysis can be used to:
- Reduce financial losses from bad loans
- Avoid rejecting good customers
- Improve credit approval strategies
- Support future predictive modeling

## Future Scope

Possible next steps for this project include:
- Building a machine learning model to predict loan default
- Testing feature importance for model interpretation
- Creating a dashboard for interactive risk analysis
- Adding previous application analysis for deeper business insights

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/yerravivedh123-code/CREDIT-RISK-EDA.git
   cd CREDIT-RISK-EDA
   ```

2. Install required libraries:
   ```bash
   pip install -r requirements.txt
   ```

3. Open the notebook:
   ```bash
   jupyter notebook credit_risk_eda.ipynb
   ```

## Repository Structure

```text
CREDIT-RISK-EDA/
├── credit_risk_eda.ipynb
├── application_data.csv
├── previous_application.csv
├── columns_description.csv
├── requirements.txt
└── README.md
```

## License

This project is for educational and portfolio purposes.
