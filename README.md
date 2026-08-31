<h1 align="center">📞 Telecom Customer Churn Prediction & Analysis</h1>

<p align="center">
  <strong>An End-to-End Machine Learning Pipeline for Customer Retention</strong>
</p>

---

> **Executive Summary:** Customer churn—when a subscriber cancels their service—is one of the costliest problems for subscription-based businesses[cite: 2]. Acquiring a new customer costs far more than retaining an existing one[cite: 2]. This project implements a comprehensive data science pipeline to predict which customers are at risk of leaving, empowering the business to intervene early with targeted retention offers[cite: 1, 2]. 

---

## 📑 Table of Contents
1. [Video Demonstration](#-video-demonstration)
2. [Project Overview](#-project-overview)
3. [Dataset Description](#-dataset-description)
4. [Tech Stack & Tools](#-tech-stack--tools)
5. [Repository Structure & Setup](#-repository-structure--setup)
6. [Methodology & Workflow](#-methodology--workflow)
7. [Model Evaluation & Performance](#-model-evaluation--performance)
8. [Key Business Insights](#-key-business-insights)
9. [Actionable Recommendations](#-actionable-recommendations)
10. [Author](#-author)

---

## 🎥 Video Demonstration
*Watch the full walkthrough of the data science pipeline, model evaluation, and business insights below:*

**[📺 Click here to watch the Video Demonstration on Google Drive](https://drive.google.com/file/d/1GlvTk6l7ML2OEDnstLRvaHosr0upzX40/view?usp=sharing)**

---

## 📂 Project Overview
This project was developed as a Data Science & Analytics Capstone during the Summer Internship Program 2026[cite: 2, 3]. It covers the entire lifecycle of a data science project: from handling messy, real-world raw data through cleaning, exploratory data analysis (EDA), rigorous statistical testing, visualization, to training and evaluating machine learning models[cite: 1, 2].

## 🗄️ Dataset Description
The analysis leverages a dataset of **2,000+ customer records** featuring **16 distinct attributes**[cite: 1, 2]. The features cover several critical aspects of the customer lifecycle:
* **Demographics:** Gender, senior citizen status, partner, and dependents[cite: 2].
* **Account Details:** Tenure, contract type, and payment method[cite: 2].
* **Subscribed Services:** Internet service type, online security, tech support, and streaming TV[cite: 2].
* **Billing Information:** Monthly charges and total charges[cite: 2].
* **Target Variable:** Churn (whether the customer canceled their subscription: Yes/No)[cite: 2].

## 🛠️ Tech Stack & Tools
The following libraries and frameworks were utilized to build the pipeline:
* **Data Manipulation:** Python, pandas, NumPy[cite: 2].
* **Data Visualization:** Matplotlib, seaborn[cite: 2].
* **Statistical Analysis:** SciPy[cite: 2].
* **Machine Learning:** scikit-learn (Logistic Regression, Random Forest, metrics)[cite: 2].

---

## 📁 Repository Structure & Setup
To ensure clean version control across different file types, this repository utilizes a `.gitattributes` file. It explicitly defines `.csv` datasets and `.ipynb` notebooks as text, while marking our `.docx` reports, exported `.png` plots, and the `.pdf` completion certificate as binary files. 

* `jupyter notebook.ipynb`: The main data science pipeline and code execution[cite: 1].
* `telecom_churn_raw.csv`: The initial 16-attribute dataset[cite: 1, 2].
* `report.docx`: Comprehensive write-up of the methodology and business insights[cite: 2].
* `shambhavi singh - Download Internship Certificate...pdf`: Official verifiable internship credential[cite: 3].
* `.gitattributes`: Configures Git to properly handle line endings and binary files.

---

## 🔬 Methodology & Workflow

### 1. Data Wrangling
Real-world data is inherently messy[cite: 1]. The data cleaning phase involved:
* **Handling Missing Values:** Missing `TotalCharges` were successfully imputed using a sensible business estimate (`tenure` × `MonthlyCharges`)[cite: 1, 2].
* **Deduplication:** Identified and removed duplicate customer records to prevent model bias[cite: 1, 2].
* **Encoding:** Transformed the categorical target variable (Churn) into a binary flag for machine learning[cite: 1, 2].

### 2. Exploratory Data Analysis (EDA)
Extensive visual analysis was conducted to surface early patterns in customer behavior:
* Churn rates were compared across different contract types, internet service categories, tenure lengths, and monthly charges[cite: 2].
* A correlation heatmap was generated to map out the relationships between numerical features and the churn flag[cite: 1, 2].

### 3. Statistical Analysis
To statistically validate the patterns observed during EDA, two hypothesis tests were executed:
* **Welch's T-Test:** Confirmed a statistically significant difference in `tenure` between churned and retained customers (p < 0.001)[cite: 2].
* **Chi-Square Test:** Confirmed that `Contract` type is significantly associated with churn (p < 0.001)[cite: 2].

### 4. Machine Learning Modeling
Categorical variables were label-encoded, and the dataset was split into a **75/25 train-test split**[cite: 2]. Two classification models were trained:
* **Logistic Regression:** Used as a strong, interpretable baseline model[cite: 2].
* **Random Forest Classifier:** Deployed to capture complex, non-linear interactions between features[cite: 2].

---

## 🏆 Model Evaluation & Performance

Both models successfully achieved ROC-AUC scores above 0.75, indicating good discriminative power well above random guessing[cite: 2]. **Logistic Regression** slightly outperformed Random Forest in this specific run.

| Metric | Logistic Regression | Random Forest |
| :--- | :---: | :---: |
| **Accuracy** | 73.2% | 71.2% |
| **Precision** | 69.4% | 68.6% |
| **Recall** | 64.1% | 57.4% |
| **F1 Score** | 0.667 | 0.625 |
| **ROC-AUC** | **0.793** | 0.764 |

*(Data source: Evaluation metrics on the 25% holdout test set[cite: 1, 2])*

---

## 💡 Key Business Insights
Analysis of feature importances and exploratory visualizations yielded the following critical findings:
* **Contract Type:** Month-to-month contracts are the single strongest predictor of churn; these customers churn at a substantially higher rate than those on one-year or two-year contracts[cite: 2].
* **Customer Tenure:** Churn risk is concentrated in the early lifecycle; customers with low tenure are far more likely to leave, while the risk decreases steadily over time[cite: 2].
* **Service Vulnerabilities:** Subscribers utilizing Fiber optic internet and those paying via electronic check show elevated churn risks[cite: 2].
* **Add-on Services:** The lack of complementary services like online security and tech support strongly correlates with higher churn rates[cite: 2].

---

## 🎯 Actionable Recommendations
Based on the data, the telecom provider should adopt the following strategies to improve retention:
1. **Incentivize Commitment:** Offer targeted discounts or loyalty rewards to encourage month-to-month customers to switch to annual contracts[cite: 2].
2. **Early Intervention:** Launch a proactive retention and onboarding program specifically targeting customers within their first 6 months of tenure[cite: 2].
3. **Strategic Bundling:** Package online security and tech support into fiber plans at a discounted rate to embed value and reduce churn risk[cite: 2].
4. **Payment Experience:** Investigate and simplify the electronic check payment process to remove friction that may be contributing to cancellations[cite: 2].

---

## 👩‍💻 Author
**Shambhavi Singh**  
National Institute of Technology Delhi  
*Completed as part of the Data Science And Analytics Program Summer Internship (2026) — Vital Skills in association with Tryst, IIT Delhi.*[cite: 3]
