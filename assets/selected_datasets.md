<div align="center">
  <img src="assets/decisionnex-ai-logo.png" alt="DecisionNex AI logo" width="760" />

  # DecisionNex AI
  ### Selected Public Datasets for the Five Core Business Workflows
  *Dataset selection · Hackathon MVP*
</div>

---

## Purpose

DecisionNex AI uses a conversational interface to route business questions to specialised analytical workflows. The datasets below are the selected public datasets for prototyping, training, and evaluating the five core workflows. They are demonstration datasets—not substitutes for a future user's own business data.

## Selected datasets

| # | Core business workflow | Selected dataset | Recommended baseline approach | What the workflow can demonstrate | Dataset |
|---|---|---|---|---|---|
| 1 | **Customer Churn & Retention** | IBM Telco Customer Churn (commonly distributed on Kaggle) | Logistic Regression baseline; compare with Random Forest or Gradient Boosting | Estimate churn risk, explain supported risk factors, and suggest retention actions. | [Kaggle — Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) |
| 2 | **Customer Segmentation** | UCI Online Retail | Derive RFM features (Recency, Frequency, Monetary value), then K-Means clustering | Create customer segments and describe each cluster using its actual feature statistics. | [UCI — Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) |
| 3 | **Sales & Revenue Growth** | Rossmann Store Sales | Time-aware baseline forecasting; compare suitable regression/forecasting approaches | Forecast store sales and explore historical trends, promotions, and planning implications. | [Kaggle — Rossmann Store Sales](https://www.kaggle.com/competitions/rossmann-store-sales/data) |
| 4 | **Loss Reduction & Risk Analysis** | Credit Card Fraud Detection (European cardholders, September 2013) | Class-weighted Logistic Regression baseline; compare with Random Forest or Isolation Forest as appropriate | Flag potentially anomalous/fraudulent transactions and support risk prioritisation. | [Kaggle — Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) |
| 5 | **Customer Targeting & Personalised Offers** | UCI Bank Marketing | Logistic Regression baseline; compare with Random Forest or Gradient Boosting | Estimate campaign-response propensity and help prioritise outreach. The target is term-deposit subscription, not response to every kind of offer. | [UCI — Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing) |

## Dataset-to-workflow notes

### 1. Customer Churn & Retention
Use the labelled churn field as the prediction target. Evaluate with precision, recall, F1-score, ROC-AUC, and a confusion matrix; because retention interventions have costs, do not rely on accuracy alone. Recommendations must be framed as suggestions, not guaranteed ways to prevent churn.

### 2. Customer Segmentation
The dataset is transaction-level, so first aggregate transactions by customer and derive features such as recency, purchase frequency, and monetary value. K-Means cluster IDs (for example, `Cluster 0` or `Cluster 1`) are arbitrary labels. After clustering, calculate and display each cluster's profile and supporting statistics so the assistant can explain what a cluster represents. Do not assign a business label unless the observed profile supports it.

### 3. Sales & Revenue Growth
Use chronological train/validation splits to avoid leakage from future dates. The dataset includes store/date sales information and related variables. Report the forecast horizon and suitable error metrics such as MAE or RMSE. Any claim about the effect of a promotion should be described as an association unless a valid causal analysis supports it.

### 4. Loss Reduction & Risk Analysis
Fraud is a highly imbalanced target in this dataset. Evaluate precision, recall, PR-AUC, and the false-positive burden, not accuracy alone. The dataset supports transaction-fraud risk demonstration; it does **not** represent every source of business loss (such as inventory waste, operational inefficiency, or declining margins).

### 5. Customer Targeting & Personalised Offers
The label indicates whether a contacted person subscribed to a bank term deposit. It can demonstrate response-propensity modelling, but the result should not be presented as proof that a particular offer causes conversion. Avoid using sensitive or inappropriate attributes to make unfair targeting decisions.

## Shared implementation rules

1. **Validate inputs first:** check required columns, data types, missing values, invalid values, and file size before analysis.
2. **Keep model outputs traceable:** show the prediction, relevant evidence or feature statistics, limitations, and appropriate confidence/uncertainty information.
3. **Explain results honestly:** the LLM may explain model outputs, but must not invent causes, statistics, or explanations unsupported by the data.
4. **Keep workflows specialised:** use a task-appropriate model or analytical method for each problem; do not use one universal ML model for all five.
5. **Record reproducibility details:** document dataset source, version/download date, preprocessing, train/test strategy, model version, and evaluation metrics.
6. **Review terms before redistribution:** confirm each dataset's current licence and usage conditions before bundling data with the application or redistributing it. Link to the source rather than committing raw datasets to the repository unless permitted.

## MVP priority for the 48-hour hackathon

Implement and test one complete end-to-end workflow first (recommended: Customer Churn & Retention), including input validation, prediction, explanation, evidence, recommendation, and follow-up context. Then implement the remaining workflows in priority order. The five workflows should only be described as fully functional once each has been implemented and tested; otherwise, label unfinished ones as planned or prototype functionality.

---

<div align="center">
  <sub>DecisionNex AI · Data-grounded analysis → interpretation → actionable business decisions</sub>
</div>
