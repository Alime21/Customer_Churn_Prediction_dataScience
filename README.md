# Customer Churn Prediction: End-to-End R Analysis
End-to-end Data Science project analyzing customer behavior and predicting churn probability using Random Forest,GBM models.


> **A comprehensive machine learning project analyzing customer behavior, satisfaction metrics, and churn probability using R.**

## Live Interactive Presentation
This project is not just code; it is a full data story. I have compiled the entire analysis, visualizations, and model interpretations into a professional HTML dashboard.

**[CLICK HERE TO VIEW THE FULL PROJECT REPORT (HTML)](https://alime21.github.io/Customer_Churn_Prediction_dataScience/)** 

---

##  Project Overview
In the competitive landscape of subscription-based services, retaining customers is as vital as acquiring new ones. This project aims to predict customer churn by analyzing demographic data, usage patterns, and satisfaction scores.

Using **R** and **R Markdown**, I built an end-to-end pipeline that transforms raw data into actionable insights, utilizing advanced preprocessing techniques and ensemble learning models.

## Key Methodologies & Workflow

### 1. Exploratory Data Analysis (EDA)
Understanding the data before modeling was crucial. I utilized `ggplot2` and `plotly` to uncover hidden patterns:
* **Correlation Analysis:** Identified strong relationships between service usage and churn rates.
* **Satisfaction Metrics Distribution:** Analyzed how customer feedback scores impact retention.
* **Demographic Insights:** Segmented data to see which customer groups are at higher risk.

### 2. Advanced Feature Engineering & Data Preparation
To ensure model robustness, I implemented rigorous preprocessing steps:
* **Feature Selection:** Removed redundant variables to reduce noise and overfitting.
* **One-Hot Encoding:** Converted categorical variables into a format suitable for ML algorithms using `fastDummies`.
* **Handling Class Imbalance (SMOTE):** The dataset was imbalanced. I applied **Synthetic Minority Over-sampling Technique (SMOTE)** using the `smotefamily` package to generate synthetic examples of the minority class, ensuring the model didn't just bias towards the majority.

### 3. Machine Learning Modeling
I trained and evaluated two powerful ensemble models to find the best predictor:

* ** Model 1: Random Forest (ranger):** Utilized for its robustness against overfitting and ability to handle non-linear data.
* ** Model 2: Gradient Boosting Machine (GBM):** Implemented for its high predictive accuracy by correcting errors of preceding trees.

*Both models were tuned and validated to maximize performance metrics such as Accuracy, Sensitivity, and AUC.*

---

## Tech Stack & Libraries
This project was built entirely in the **R ecosystem**, leveraging the following key libraries:

* **Data Manipulation:** `tidyverse` (`dplyr`, `tidyr`, `readr`)
* **Visualization:** `ggplot2`, `corrplot`, `plotly`
* **Machine Learning:** `caret`, `ranger` (Random Forest), `xgboost` (GBM), `rpart`
* **Preprocessing:** `smotefamily` (SMOTE), `fastDummies`
* **Reporting:** `knitr`, `rmarkdown`

---

##  Repository Structure

```text
├── index.html              # The full interactive project presentation
├── final_data_science.Rmd  # Source code (R Markdown) containing all logic
├── data/                   # Dataset files (csv)
└── README.md               # Project documentation
