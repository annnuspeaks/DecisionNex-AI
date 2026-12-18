# DecisionNex AI — Project Notes

## 1. Official Hackathon Problem Statement

- **Hackathon:** PU Digital Hackathon 2.0
- **Track:** Track 1 — AI, Automation & Intelligent Applications
- **Problem statement ID:** PS-5
- **Official title:** AI-Powered Business Decision Assistant
- **Official wording (verbatim):**

> Create a system that converts business data into actionable insights and recommendations for managers and entrepreneurs.

## 2. Project / Solution Identity

- **Project name:** DecisionNex AI
- **Solution title:** Intelligent Business Decision Support Platform
- **Team name:** annu.codes
- **Team leader:** Anurag Shukla

## 3. Frozen One-Sentence Product Goal

> DecisionNex AI is a conversational business decision assistant that analyzes user-provided or publicly available business data through guided workflows to deliver understandable insights, evidence-backed recommendations, and practical next steps.

**Status:** Frozen for the hackathon prototype. Keep this sentence consistent across the presentation, README, project documentation, and demo introduction unless the project scope is formally revised.

## 4. Initial User Experience — Assistant-First Flow

The product opens with a friendly assistant greeting, then asks **“How may I assist you today?”** The home screen keeps the four priority workflows and the separate **Anything Else** entry visible (five menu cards total).

1. **Customer Churn & Retention** — identify customers at risk of leaving and explore evidence-based retention actions.
2. **Customer Segmentation** — group customers by relevant behaviour or attributes and explain what each segment represents.
3. **Offer & Campaign Recommendations** — identify suitable customer groups for targeted offers or campaigns, subject to available fields and evidence.
4. **Customer Prioritisation / At-Risk Customer Focus** — rank or shortlist customers using defined risk, value, or business-priority criteria.
6. **Anything Else** — clarify the user's question and help with general analysis only where supported; otherwise explain the current limitation.

### Required conversation workflow

**Greeting → “How may I assist you today?” → four priority workflows plus “Anything Else” → workflow-specific questions → data/CSV validation → task-specific analysis or model → explain results and evidence → recommendations and next steps.**

- Selecting a workflow starts a guided conversation and asks only for the information needed for that task.
- The assistant explains technical outputs in plain language. For example, if segmentation returns “Cluster 1,” it should describe the cluster's observed characteristics instead of leaving the label unexplained.
- Results must distinguish observed data, model predictions, and suggested actions. The assistant must not invent results when required data is missing.
- “Anything Else” is a flexible entry point, not a promise that every possible business task is already implemented.

## 5. Hackathon Feasibility Boundary

- Use publicly available datasets with a verifiable source; do not assume access to private company data.
- Build and demonstrate a reliable end-to-end workflow first. The current proposal prioritizes a complete customer-retention workflow for the 48-hour prototype.
- Keep the four priority workflows visible in the product experience, but do not describe a workflow as fully implemented until it passes its acceptance tests. Sales & Demand Forecasting and Loss, Risk & Anomaly Detection are deferred, not core options for this hackathon MVP.
- Separate measured findings, model predictions, and recommendations. A prediction does not prove causation, and recommendations do not guarantee business outcomes.
- Keep model/analytics services separate from the UI so the web interface and a future WhatsApp channel can reuse them.
- A web button that opens WhatsApp is not the same as a live WhatsApp AI integration. Live integration depends on WhatsApp Business Platform access, credentials, webhook configuration, and end-to-end testing.

## 6. Source of Official Wording

- **Source file:** `Hackathon_100 Problem Statements.pdf`
- **Location in source:** Track 1 — AI, Automation & Intelligent Applications, PS-5
- **Verification status:** Title and wording verified against the supplied hackathon problem-statements document.

---

**Scope-control note:** Keep the official problem statement above unchanged. Product goals, implementation details, demo scope, and technical plans may evolve, but must remain aligned with this official statement.

## 7. Target Users and Real Decision-Making Problem

### Primary target users

- **Small-business owners and entrepreneurs** who need to make customer, revenue, and campaign decisions but may not have a dedicated data analyst.
- **Business managers and team leads** in customer success, sales, and marketing who have access to spreadsheets or CSV exports and need to turn them into practical actions.

### The real problem they face

These users often have business data but lack a quick, accessible way to interpret it and decide what to do next. They may struggle to identify which customers are at risk, how customer groups differ, where revenue or demand is changing, which customers may be suitable for a campaign, or which patterns need investigation. Manual spreadsheet analysis can be slow, technical tools may require specialist skills, and generic AI answers may not be grounded in the user's actual data.

### DecisionNex AI's role

DecisionNex AI lets a user select a guided business workflow, answer the assistant's follow-up questions, and/or upload a relevant CSV. It validates the available fields, performs the supported task-specific analysis, explains what the results mean, and offers evidence-linked recommendations and next steps. If the data is insufficient or the request is outside the implemented scope, it should say so rather than inventing results.

### Scope and claims

- **Primary audience for the prototype:** small-business owners/entrepreneurs and non-specialist business managers using structured business data.
- **Primary value:** reduce the effort needed to move from a business question and spreadsheet to understandable evidence and a decision to consider.
- **Not a claim:** DecisionNex AI does not automatically solve every business problem, guarantee outcomes, or replace expert judgement. Results depend on data quality and the capabilities actually implemented and tested.

**Status:** Target users and the decision-making problem are defined for the hackathon prototype. Revisit only if user testing reveals a material mismatch.


## 8. Confirmed Assistant-First Experience (Checklist 1.1.4)

**Decision:** Confirmed. DecisionNex AI is assistant-first, not a dashboard-first product.

**Canonical flow:** Greeting → “How may I assist you?” → four priority workflows plus “Anything Else” → workflow-specific follow-up questions → data/CSV validation → appropriate analysis/model → plain-language explanation → evidence-backed recommendations and next steps.

**Acceptance checks:**
- [ ] A welcoming greeting and the question “How may I assist you today?” are visible on the home screen.
- [ ] The four priority workflows plus “Anything Else” are visible as five menu cards total. Do not invent a fifth core workflow to fill a sixth card.
- [ ] Choosing each priority workflow begins a relevant, task-specific follow-up flow; Anything Else clarifies the question and scopes supported analysis.
- [ ] The assistant validates required inputs and explains missing or invalid data.
- [ ] Results explain labels and metrics in plain language, with supporting evidence where available.
- [ ] Recommendations are clearly separated from measured findings and predictions.
- [ ] Anything Else handles supported general questions and transparently declines or scopes unsupported tasks.

**Status:** Experience and intended flow are confirmed. Mark implementation acceptance checks complete only after each is tested in the running frontend; visual presence alone does not prove the workflow is functional.


## 9. Frozen Core Workflow Scope (Checklist 1.1.5)

**Decision:** The hackathon MVP has four priority business workflows. Sales forecasting and loss/anomaly detection are not core options for this MVP.

1. **Customer Churn & Retention** — identify customers at risk of leaving and recommend evidence-linked retention actions.
2. **Customer Segmentation** — group customers using suitable features and explain the observed characteristics of each segment.
3. **Offer & Campaign Recommendations** — identify suitable customer groups for targeted offers/campaigns based on available data; do not claim causal uplift without experimental evidence.
4. **Customer Prioritisation / At-Risk Customer Focus** — rank or shortlist customers for attention using explicit risk, value, or priority criteria and explain the ranking drivers.

**Additional entry:** **Anything Else** remains available for supported general questions; it is not a fifth core workflow and does not promise universal problem-solving.

**Deferred:** Sales & Demand Forecasting and Loss, Risk & Anomaly Detection may be considered after the four priority workflows are stable. They must not appear as core workflow cards or be claimed as implemented in this MVP.

**Acceptance criteria for 1.1.5:**
- [x] Four priority workflows are explicitly named and described.
- [x] Sales forecasting is removed from the core workflow list.
- [x] Loss/risk/anomaly detection is removed from the core workflow list.
- [x] Anything Else remains a separate general entry point.
- [x] The master checklist and project notes use the same scope.

**Status:** Scope decision documented. Implementation of each workflow remains subject to its own acceptance tests.


## 10. Workflow Specification — Churn & Retention (Checklist 1.1.5.1)

**Status:** Dataset and workflow specification decided. Model training, backend implementation, and acceptance testing are still pending; do not present the workflow as implemented until those steps pass.

### Public prototype dataset

- **Selected dataset:** IBM Telco Customer Churn (publicly distributed through Kaggle).
- **Source:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn
- **Purpose:** Demonstrate supervised customer-churn risk estimation and evidence-informed retention suggestions using public sample data. This dataset is not private company data and must not be represented as a user's real customer base.
- **Target column:** `Churn`, with values `Yes` and `No`. Treat `Yes` as the positive class (the customer churned).
- **Identifier:** `customerID` is for row/customer reference only; exclude it from model features.
- **Usage terms:** Verify the current dataset source and applicable terms before downloading, redistributing, or bundling the data. Prefer linking to the source rather than committing the raw dataset to Git.

### Inference input schema

For a single-customer prediction, accept the following predictor fields (the target `Churn` must not be supplied as an input):

| Field | Expected type / accepted values | Notes |
|---|---|---|
| `gender` | categorical: `Female`, `Male` | Validate against observed dataset categories. |
| `SeniorCitizen` | binary: `0`, `1` | Treat as categorical/binary, not a continuous measurement. |
| `Partner` | categorical: `Yes`, `No` | Validate categories. |
| `Dependents` | categorical: `Yes`, `No` | Validate categories. |
| `tenure` | non-negative integer, within the verified dataset range | Months with the service. |
| `PhoneService` | categorical: `Yes`, `No` | Validate categories. |
| `MultipleLines` | categorical values present in dataset, including `No phone service` where applicable | Preserve service-specific category meaning. |
| `InternetService` | categorical values present in dataset, expected `DSL`, `Fiber optic`, `No` | Validate against dataset. |
| `OnlineSecurity` | categorical values present in dataset, including `No internet service` where applicable | Preserve service-related category meaning. |
| `OnlineBackup` | categorical values present in dataset, including `No internet service` where applicable | Preserve service-related category meaning. |
| `DeviceProtection` | categorical values present in dataset, including `No internet service` where applicable | Preserve service-related category meaning. |
| `TechSupport` | categorical values present in dataset, including `No internet service` where applicable | Preserve service-related category meaning. |
| `StreamingTV` | categorical values present in dataset, including `No internet service` where applicable | Preserve service-related category meaning. |
| `StreamingMovies` | categorical values present in dataset, including `No internet service` where applicable | Preserve service-related category meaning. |
| `Contract` | categorical: `Month-to-month`, `One year`, `Two year` | Validate categories. |
| `PaperlessBilling` | categorical: `Yes`, `No` | Validate categories. |
| `PaymentMethod` | categorical values present in dataset | Validate against the exact downloaded version. |
| `MonthlyCharges` | numeric, non-negative | Validate range against the downloaded data. |
| `TotalCharges` | numeric, non-negative after cleaning | Source commonly contains blank strings for some new customers; parse carefully and handle missingness consistently with training. |

The final schema must be checked against the exact downloaded file before coding; reject unexpected columns/categories or handle them through explicit, tested validation. For CSV batch inference, require the same predictor columns for each row and return row-level validation errors. Never accept `Churn` as a predictor.

### Initial modelling and evaluation plan

1. Inspect the source file: row count, column names/types, missing values, duplicates, target balance, and usage terms.
2. Clean `TotalCharges` consistently (blank strings should be treated as missing, not silently converted to zero unless a justified rule is documented). Decide how to handle affected rows and apply the same transformation at inference.
3. Use a stratified train/test split for the classification baseline. Fit preprocessing only on training data to avoid leakage.
4. Start with a scikit-learn `Pipeline` using categorical encoding and numeric preprocessing, with Logistic Regression as the baseline. A tree-based model may be compared only if time permits.
5. Evaluate on held-out data and record actual precision, recall, F1-score, ROC-AUC where appropriate, and a confusion matrix. Do not report any metric until it has actually been measured. Select the operating threshold based on the trade-off between missed churners and unnecessary retention outreach.
6. Save the fitted preprocessing-plus-model pipeline and its metadata; inference must load that exact pipeline. Return a churn probability only if the trained model supports `predict_proba` (or another explicitly validated probability method). Otherwise return the supported class/score and explain its meaning.

### Output contract and recommendation guardrails

The workflow response should contain:

- **Prediction:** predicted churn class and, only if supported, estimated probability/risk band.
- **Evidence:** relevant available input values and measured model-level signals/feature contributions if the chosen method supports them. Do not invent individual explanations or claim that correlation/feature importance proves causation.
- **Recommended actions:** practical suggestions tied to observed fields or supported patterns. Examples to consider only when the relevant fields and evidence support them include reviewing value/plan fit for high monthly charges, offering an appropriate longer-term plan to a month-to-month customer, or checking whether relevant support/add-on needs are unmet.
- **Limitations:** public demo data, training population differences, model uncertainty, possible bias, and the fact that a prediction does not establish why a customer will leave.
- **Follow-up:** ask for clarification or additional fields when the input is insufficient; never fabricate a result.

Recommendations are hypotheses for a business to test, not proven interventions. Do not claim causal uplift or guaranteed churn reduction without experimental evidence. Avoid suggesting discounts automatically; consider margin, eligibility, customer context, and the cost of outreach.

### Acceptance criteria before marking implementation complete

- [ ] Dataset source/terms and actual columns are verified and documented.
- [ ] Data cleaning and preprocessing are reproducible and shared by training and inference.
- [ ] A trained baseline is evaluated on held-out data; real metrics and limitations are recorded.
- [ ] Valid single-record and CSV inputs produce outputs from the fitted pipeline.
- [ ] Invalid/missing fields and malformed values produce clear validation errors.
- [ ] Predictions, supporting evidence, recommendations, and limitations are clearly separated.
- [ ] No hard-coded prediction, unmeasured metric, unsupported causal claim, or guaranteed outcome is shown.
- [ ] Tests pass for valid, invalid, and edge-case inputs.

**Decision summary:** The IBM Telco Customer Churn dataset and its target/input schema are selected for the MVP. The implementation is not yet complete; Phase 2 tasks remain the source of truth for build and test progress.


## 11. Workflow Specification — Customer Segmentation (Checklist 1.1.5.2)

**Status:** Dataset and workflow specification decided. Dataset inspection, data cleaning, implementation, cluster diagnostics, and acceptance testing remain pending. Do not describe segmentation as implemented until those steps pass.

### Public prototype dataset

- **Selected dataset:** UCI Online Retail.
- **Official source:** https://archive.ics.uci.edu/dataset/352/online+retail
- **Purpose:** Demonstrate customer grouping from public transaction history. It is a public demonstration dataset, not a user's private customer database.
- **Data shape:** Transaction-line-level records, not one row per customer. Customer-level features must be derived before clustering.
- **Key fields expected in the commonly distributed dataset:** `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, and `Country`. Verify the exact downloaded version before coding.
- **Usage terms:** Confirm the current source terms and any attribution/redistribution conditions before downloading, bundling, or redistributing the dataset. Prefer linking to the official source rather than committing the raw data to Git.

### Feature plan: RFM

Aggregate valid transactions by customer to calculate:

| Feature | Definition | Interpretation |
|---|---|---|
| `Recency` | Number of days between the customer's latest valid purchase and a documented snapshot date | Lower values mean a more recent purchase. |
| `Frequency` | Count of distinct valid purchase invoices for the customer | Higher values indicate more frequent purchasing in the observed period. |
| `Monetary` | Sum of valid transaction-line value (`Quantity × UnitPrice`) for the customer | Higher values indicate greater recorded spend in the observed period; this is not profit or lifetime value. |

Use a reproducible snapshot date, normally one day after the maximum valid transaction timestamp in the selected dataset. Record the date and data window in the analysis output. Do not describe Monetary as profit, margin, or customer lifetime value.

### Data-quality and preprocessing rules to verify

1. Parse `InvoiceDate` as a date/time and inspect the date range, missingness, duplicate rows, and data types.
2. Inspect invoice numbers marked as cancellations (commonly an `InvoiceNo` beginning with `C`) and determine how returns/cancellations are handled. For a straightforward positive-purchase RFM baseline, exclude cancellation lines and non-positive quantity/price lines from the purchase aggregation, while reporting the exclusions. Do not silently discard them.
3. Exclude rows without a usable `CustomerID` from customer-level clustering and report how many records/customers this affects.
4. Validate `Quantity` and `UnitPrice`; document exclusions and never convert invalid values to plausible values without a justified rule.
5. Check exact duplicates and avoid counting duplicated lines twice unless source inspection shows they are legitimate separate transactions.
6. Calculate line value as `Quantity × UnitPrice` only after applying the documented cleaning rules.
7. Apply transformations and scaling only after the customer-level aggregation. RFM values can be strongly skewed; inspect distributions and consider a documented `log1p` transformation for positive Frequency/Monetary values before scaling. Fit preprocessing on the data used to fit the clustering model and reuse the fitted transformer consistently.

These are proposed rules to verify against the actual file, not claims that the dataset has already been downloaded or cleaned.

### Initial segmentation method

1. Build one row per customer with the documented RFM features.
2. Inspect feature distributions, extreme values, and correlations; handle outliers transparently rather than allowing a few large spenders to dominate without review.
3. Establish **K-Means** as the initial baseline because it is a simple, explainable clustering method for numeric features after suitable transformation/scaling.
4. Compare a small, reasonable range of candidate cluster counts using more than one consideration where feasible (for example, silhouette score, inertia/elbow behaviour, segment sizes, stability, and business interpretability). Do not hard-code a cluster count as optimal before inspection.
5. Record actual diagnostics and the selected configuration. Cluster IDs are arbitrary and may change when the model is refit; do not treat `Cluster 0` or `Cluster 1` as meaningful labels by themselves.
6. Create a segment profile table using customer count/share and median or mean Recency, Frequency, and Monetary values. Prefer medians or distribution summaries where outliers make means misleading.
7. Assign plain-language descriptions only when supported by the actual profile, e.g. “recent, frequent, high-spend customers” only if the measured cluster statistics justify that description.

### Output contract and conversational explanation

The segmentation response should include:

- **Summary:** number of customers segmented, selected feature set, method, and relevant data window.
- **Segment profile:** cluster ID, customer count/share, and RFM summaries.
- **Plain-language interpretation:** explain what the cluster represents using its observed characteristics. If the user asks “What is Cluster 1?”, the assistant must answer from the calculated profile—not from a generic prewritten definition.
- **Suggested actions:** optional ideas grounded in the observed profile (for example, loyalty engagement for a demonstrably frequent/high-spend segment, or re-engagement testing for a segment with high recency). Present these as hypotheses to test, not proven outcomes.
- **Limitations:** segmentation is descriptive, not a churn prediction; clusters depend on the selected features, time window, preprocessing, and chosen model settings. RFM does not explain customer motivations or establish causation.
- **Validation warnings:** disclose excluded records/customers, missing identifiers, cancellation/return handling, and any material data limitations.

### New-customer assignment decision

For the first prototype, prioritize **whole-dataset segmentation and segment-profile explanation**. If single-customer assignment is included, it must use the exact fitted preprocessing transformer and clustering model; do not independently refit scaling or clustering for each new customer. Explain that RFM values require a consistent reference window/snapshot date and sufficient purchase history. If the user provides only a single customer row without transaction history, do not fabricate RFM features or force a segment assignment.

### Acceptance criteria before implementation can be marked complete

- [ ] Official dataset source and current usage terms are checked and recorded.
- [ ] Exact columns, data types, date range, missingness, duplicates and cleaning counts are inspected and documented.
- [ ] Customer-level RFM aggregation is reproducible, with a documented snapshot date and explicit cancellation/return handling.
- [ ] Transformations and scaling are fitted consistently and saved with the clustering pipeline.
- [ ] Candidate cluster counts and actual diagnostics are recorded; no unsupported claim that a cluster count is optimal.
- [ ] Each cluster has measured profile statistics, size/share, and a defensible plain-language interpretation.
- [ ] Recommendations are linked to observed segment profiles and are not presented as causal or guaranteed.
- [ ] Valid, empty, insufficient, and malformed inputs are handled with clear messages; tests pass.
- [ ] If new-customer assignment is offered, it reuses the fitted preprocessing/model and rejects insufficient transaction history.

**Decision summary:** UCI Online Retail with customer-level RFM features and K-Means as the initial baseline is selected for the segmentation workflow specification. Dataset inspection, model fitting, diagnostics, backend/API/UI integration, and testing remain open tasks in Phase 2.


## 12. Workflow Specification — Offer & Campaign Recommendations (Checklist 1.1.5.3)

**Status:** Workflow scope and initial public-data approach documented. Dataset inspection, feature engineering, ranking implementation, validation, and UI/API integration remain pending. Do not describe campaign recommendations as implemented until those steps pass.

### Public dataset approach

- **Preferred dataset for the MVP:** UCI Online Retail, the same public transaction dataset selected for Customer Segmentation, subject to verifying the current source terms and exact downloaded version.
- **Official source:** https://archive.ics.uci.edu/dataset/352/online+retail
- **Why reuse it:** It contains transaction-level purchase history that can support descriptive product/customer targeting demonstrations without requiring private company data. Reusing one verified dataset also reduces setup and integration work for the prototype.
- **Important limitation:** This dataset does not contain campaign exposure, offer assignment, redemption, or randomized experiment outcomes. It therefore cannot establish which offer causes a customer to buy or quantify causal campaign uplift.
- **Alternative if campaign-response data becomes necessary:** Select a public marketing-campaign dataset only after verifying its provenance, fields, license/terms, and whether it contains actual campaign contact and response outcomes. Do not assume those fields exist in Online Retail.

### Initial analytical approach

1. Inspect and clean transaction records using the documented rules in the Customer Segmentation workflow; verify exact columns and source terms before implementation.
2. Aggregate transactions into customer and product summaries over a documented time window. Candidate features may include purchase recency, purchase frequency, recorded spend, product/category affinity where supported, and repeat-purchase patterns. Do not invent customer demographics, campaign history, margins, or offer eligibility when those fields are absent.
3. Generate a transparent **targeting/ranking shortlist** using explicit business rules and/or a validated baseline score. The first version should rank customer-product or customer-segment opportunities using observed purchase behaviour, not claim to predict an offer response unless a suitable labelled response dataset is obtained and evaluated.
4. Explain why each customer or segment appears in the shortlist by showing the fields and rule/score components that support the ranking. State the ranking window and any minimum-data requirements.
5. Recommend candidate products or campaign themes only when transaction history supports the association. Treat discounts as optional and account for margin, eligibility, contact cost, and business constraints when those data are available. Do not automatically recommend discounts to every customer.

### Output contract

- **Target audience:** ranked customers or customer segments, with a clear statement of the criteria used.
- **Suggested offer/campaign theme:** only where the available transaction/product fields provide a defensible basis.
- **Evidence:** purchase recency, frequency, spend, product affinity, or other verified fields used by the actual score.
- **Rationale and caveats:** explain why the target was selected, what fields were unavailable, and how reliable the ranking is.
- **Next step:** recommend a small, measurable campaign test where appropriate; track assignment, exposure, redemption/conversion, revenue, and cost before claiming effectiveness.

### Causal-claim guardrail

A ranking from observational transaction history is a targeting heuristic, not proof that an offer will work. Do not claim causal uplift, incremental revenue, conversion probability, guaranteed sales growth, or that one offer is best for a particular customer unless suitable response labels and/or experimental evidence support that claim. A randomized controlled campaign or other defensible experimental design is needed to estimate causal uplift. Clearly distinguish descriptive association, predicted response, and experimentally estimated treatment effect.

### Acceptance criteria before implementation can be marked complete

- [ ] Public dataset source, terms, exact columns, and date window are verified and documented.
- [ ] Cleaning and customer/product feature aggregation are reproducible, with exclusions reported.
- [ ] Targeting criteria or scoring method are explicit, testable, and supported by available fields.
- [ ] Ranked outputs include evidence and understandable reasons; missing fields do not get fabricated.
- [ ] Offer suggestions respect available product/customer information and clearly disclose constraints.
- [ ] No causal uplift or campaign-response prediction is claimed without suitable labels and evaluation/experimental evidence.
- [ ] Empty, invalid, and insufficient data are handled clearly; tests cover ranking and explanation logic.

**Decision summary:** Start with an evidence-linked customer/product/segment targeting shortlist using verified public transaction data. If the MVP needs genuine offer-response prediction or uplift estimation, identify a suitable public campaign-response dataset or design an experiment before making those claims. Implementation and testing remain pending.

## 13. Workflow Specification — Customer Prioritisation / At-Risk Customer Focus (Checklist 1.1.5.4)

**Status:** Workflow specification documented. Dataset inspection, prioritisation logic, implementation, validation, and acceptance testing remain pending. Do not describe this workflow as implemented until those steps pass.

### Purpose and boundary

Create a transparent, evidence-linked shortlist that helps a business decide which customers to review or contact first. Prioritisation is a decision-support ranking, not an additional independent prediction model by default. Reuse verified data and outputs from the Churn & Retention and Customer Segmentation workflows where appropriate, rather than building redundant models under the hackathon time limit.

### Public-data strategy

- **Primary data source:** IBM Telco Customer Churn public dataset already selected for Checklist 1.1.5.1, subject to verifying the downloaded version, source provenance, terms, and exact columns.
- **Optional complementary data:** UCI Online Retail, already selected for segmentation and offer/campaign targeting, if purchase recency, frequency, and recorded spend are useful and the required customer identifiers are available.
- **Important boundary:** These datasets describe different populations and must not be joined as though they represent the same customers. Do not merge their customer records without a valid shared identifier and documented provenance.
- **No private company data is required for the public-data demonstration.** User-uploaded data can be supported later only through the same explicit schema and validation rules.

### Initial prioritisation method

1. Define the decision being supported for each run (for example, review customers with higher model-estimated churn risk first). State the scope and ranking criteria before producing a list.
2. For the Telco dataset, use the fitted and evaluated churn model's output only if that model is successfully trained and its output is supported by held-out evaluation. If calibrated or otherwise validated probabilities are unavailable, use only the score/class the model genuinely supports and label it accurately.
3. Rank customers using a transparent primary criterion such as supported churn-risk score, with optional secondary criteria only when those fields are available and their role is explicitly defined. Do not silently combine incomparable values into an arbitrary “priority score.”
4. If using Online Retail instead, define a separate purchase-based prioritisation rule from verified RFM features (for example, long recency combined with historical frequency/spend). Label this as purchase-activity prioritisation, not churn prediction.
5. Choose and document the sorting direction, tie handling, minimum-data requirements, and any filters. Show the criteria and score components that explain why each row appears near the top.
6. Return a ranked list or shortlist with an option to change the shortlist size. Do not imply that the ranking proves a customer will churn or that contacting them will prevent churn.

### Output contract

- **Rank / shortlist:** position and customer identifier or a privacy-conscious row reference from the uploaded/public dataset.
- **Priority basis:** the exact criterion or model-supported score used, with its meaning.
- **Drivers:** available fields or supported model explanations that contributed to the ordering; distinguish direct input facts from model-level explanations.
- **Suggested next action:** a cautious action tied to the evidence, such as reviewing contract fit or checking service concerns, only when relevant fields support it.
- **Limitations:** missing data, uncertainty, public-demo population mismatch, lack of verified customer identity, and any unavailable value/margin/contact-cost information.

### Guardrails

- Do not fabricate customer values, model probabilities, explanations, or business outcomes.
- Do not call a customer “at risk” based on an arbitrary cluster ID alone.
- Do not describe purchase inactivity as churn unless the chosen definition and observation window explicitly support that label.
- Do not claim that prioritisation or outreach causes retention improvement without experimental evidence.
- If necessary inputs or a valid trained model are unavailable, explain the limitation and return no unsupported ranking.
- Keep personal data to the minimum necessary for the demonstration and avoid exposing unnecessary identifiers in displayed results.

### Acceptance criteria before implementation can be marked complete

- [ ] Dataset source/terms, exact columns, and supported ranking target are verified.
- [ ] Prioritisation objective, criteria, sorting direction, tie handling, and shortlist size are documented.
- [ ] Ranking uses only verified fields and/or output from an evaluated fitted model.
- [ ] Each ranked result exposes understandable drivers and appropriately qualified next actions.
- [ ] Missing, malformed, and insufficient data are handled with clear validation messages.
- [ ] Tests cover ranking order, ties, missing values, edge cases, and absence of a trained model.
- [ ] Output does not imply guaranteed churn, causal retention impact, or unsupported customer value.

**Decision summary:** Start with transparent churn-risk-based prioritisation using the evaluated Telco churn model when available. Treat Online Retail RFM-based prioritisation as a separate optional mode, not as the same customer population or a substitute churn label. Implementation and testing remain pending.


## 14. Remaining 1.1 Product and Feasibility Decisions

### Anything Else — safe general entry

- Treat free text as an intent-clarification entry, not a promise of universal problem-solving.
- Ask a concise follow-up when the business goal, metric, time period, entity, or dataset is unclear.
- Identify the data/columns needed before analysis. Use only implemented, tested analyses and data actually supplied or selected.
- If evidence or capability is insufficient, say what is missing and offer a supported next step; never fabricate an analysis, prediction, or citation.
- Return the question understood, assumptions, analysis/evidence, answer and limitations. Error states include unclear intent, unsupported request, missing data/columns, invalid data, and insufficient records.

### Cross-workflow input/output contract (prototype baseline)

All CSV workflows should validate file type, parseability, required columns, non-empty rows, nulls, duplicates, data types, and reasonable values before analysis. Preserve a clear distinction between validation errors (ask for correction), insufficient data (explain what is needed), and successful analysis. Never silently invent missing values or produce a score when the required evidence is absent.

| Workflow | Minimum inputs and expected types | Accepted values / validation | Output | Main error states |
|---|---|---|---|---|
| Churn & Retention | IBM Telco-style customer rows; numeric tenure/charges, categorical service/contract/payment fields; `Churn` label for training/evaluation only | Validate numeric parsing, nonnegative charges/tenure, known categories, target Yes/No; prediction inputs must not require the target label | If a trained and evaluated model exists: risk score/class, key supported drivers and cautious retention suggestions | Missing required features, unknown categories, invalid numbers, model unavailable, insufficient evidence |
| Customer Segmentation | Customer-level rows or transaction rows with customer ID, transaction date, quantity and unit price; date/numeric types | Valid IDs/dates, positive quantities/prices for purchase analysis; exclude/correct returns and cancellations only under documented rules | Segment assignment, segment profile and interpretable RFM/feature summaries | Missing customer/date/value fields, no usable customers, too few rows, invalid dates/numbers, unstable/uninterpretable clusters |
| Offer & Campaign Recommendations | UCI Online Retail-style transaction rows: invoice, stock code, description, quantity, invoice date, unit price, customer ID; country optional | Parse dates; distinguish cancellations/returns using documented policy; validate quantity/price; do not infer campaign exposure or response | Ranked customers/products/categories based on observed purchase history, with evidence and limitations | Missing key columns, no customer history, no valid products, insufficient history, ambiguous category mapping |
| Customer Prioritisation | Customer ID plus supported risk/value inputs; initially reuse churn model outputs only if model is trained/evaluated, or transparent descriptive measures if suitable data exists | Explicit criteria and direction for each score; normalize only documented numeric fields; missing features cannot be silently treated as zero | Ranked shortlist, criteria/weights or rule, row-level drivers and limitations | Required ranking fields missing, incompatible data, tied/empty ranking, model unavailable, unsupported value/risk inference |

**Important:** exact schemas, dataset versions, row counts, licence/usage terms and preprocessing must be verified against the downloaded files before implementation feasibility is claimed. These are minimum design contracts, not proof that files or models have been tested.

### Prototype method decisions

- **Churn & Retention:** supervised ML is intended; predictions are disabled until a model has been trained, evaluated, and integrated.
- **Customer Segmentation:** transparent RFM feature engineering plus K-Means is the initial candidate; inspect data quality and cluster diagnostics before claiming usable segments.
- **Offer & Campaign Recommendations:** transparent purchase-history/statistical ranking; no causal uplift, conversion-probability, or incremental-revenue claims.
- **Customer Prioritisation:** reuse validated churn risk where available; otherwise use explicit, transparent criteria supported by available fields. Do not invent risk/value scores.
- **Anything Else:** supported deterministic/statistical analysis and clarification; no separate general-purpose ML model is promised in the MVP.

### Public dataset register — selected, verification pending

- **Churn:** IBM Telco Customer Churn (Kaggle distribution selected). Target `Churn` (Yes/No); `customerID` is an identifier, not a feature. Verify downloaded version, actual columns/row count, provenance and usage terms. Known limitation: public sample data is not the user's real customer base and does not establish that recommendations will improve retention.
- **Segmentation:** UCI Online Retail selected. Candidate fields include invoice, stock code, description, quantity, invoice date, unit price, customer ID and country; confirm exact names, file format, row count and applicable UCI terms. Preprocessing needs date parsing, missing customer IDs, cancellations/returns, duplicates and invalid quantities/prices.
- **Offer/Campaign:** UCI Online Retail selected, using transaction/product/customer history. It does not supply randomized campaign exposure and response outcomes, so causal uplift and campaign conversion claims are out of scope.
- **Customer Prioritisation:** IBM Telco dataset/model outputs may support churn-risk prioritisation; Online Retail may support a separate purchase-activity ranking. Do not merge incompatible datasets or present purchase activity as churn risk.

**Dataset verification status:** source selections are recorded; actual file inspection, exact size/columns, terms, and preprocessing checks remain open. No claim of verified data or implementation feasibility until these checks pass.

### Frozen 48-hour MVP boundary

**In scope:** assistant-first web UI; four priority workflows; CSV upload/validation; a reliable end-to-end path first; churn model only if trained/evaluated in time; explainable segmentation and purchase-history ranking baselines; customer shortlist with explicit criteria; clear limitations and error handling; basic tests and demo-ready public sample data.

**Not in MVP:** sales/demand forecasting; loss/risk/anomaly detection as a separate workflow; causal campaign uplift or guaranteed outcomes; unsupported predictions; universal open-ended problem solving; private enterprise integrations; production-grade security/multi-tenancy/billing; a claim that all four workflows use separate trained models; live WhatsApp unless access, credentials, webhook and end-to-end test are confirmed.

### WhatsApp channel decision

Live WhatsApp feasibility is **not confirmed in project notes**. Check actual Meta/WhatsApp Business Platform access, business/app setup, credentials, phone-number eligibility, webhook reachability and time remaining. If these prerequisites are unavailable, keep backend/channel interfaces reusable where practical and mark live integration **pending/blocked by external prerequisites**. A link or mock screen is not a live integration. Do not claim it is complete without a real end-to-end test.

**1.1 status:** product/scope decisions and specifications documented. Dataset verification, local implementation, model training, API/UI integration, test execution, and WhatsApp access confirmation remain pending as applicable.
