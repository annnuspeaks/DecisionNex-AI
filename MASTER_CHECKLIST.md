<div align="center">

<img src="assets/decisionnex-ai-logo.webp" alt="DecisionNex AI logo" width="780" />

# DecisionNex AI
### PU Digital Hackathon 2.0 · Master Build Checklist

**Conversational business decision support · Evidence-led analysis · No fake capabilities**

</div>

---

## 0. Project Control Panel

| Control | Current decision |
|---|---|
| Project | **DecisionNex AI** |
| Hackathon | PU Digital Hackathon 2.0 |
| Build window | 18 Dec 2026, 11:00 AM → 20 Dec 2026, 11:00 AM |
| Immediate objective | Build and demonstrate a working, credible prototype for Round 1 and continue toward Round 2 / Finale |
| Product | ChatGPT-style business decision assistant with guided business workflows |
| Primary channel | Web application |
| Secondary channel | WhatsApp conversational assistant, subject to WhatsApp Business Platform access and configuration |
| Core business workflows | 4 priority workflows, shown alongside **Anything Else** |
| General entry | Sixth option: **Anything Else** |
| Data strategy | Publicly available datasets for model development and demo; never imply access to private company data |
| Frontend | React + Vite + React Router |
| Backend | Python + FastAPI + Uvicorn |
| ML / analytics | pandas, NumPy, scikit-learn; add forecasting libraries only if justified |
| Model serving | Shared backend services used by the web UI and, when integrated, WhatsApp |
| Deployment target | Vercel for frontend; backend deployment must be verified for Python/model compatibility before choosing the final host |
| Execution method | Agile SDLC: Plan → Build → Test → Review → Accept |
| Hands-on time | 10–15 focused hours is the initial planning target, not a guarantee that all four priority workflows can be completed in that time |
| Current stage | **Phase 1 — scope and workflow definition** |

> **Reality check:** The prototype has four priority business workflows, but they do not all need separate, deeply optimized ML models. Prioritize reliable end-to-end paths, reuse common validation/analytics services, and clearly label any workflow that is a baseline or limited prototype. Never claim a capability is complete until it passes its acceptance tests.

## 1. Product Definition — Keep This Consistent

### Product goal

DecisionNex AI helps small-business owners and non-technical business teams turn business questions and structured data into understandable findings, model-backed predictions where appropriate, and practical next-step recommendations through a conversational interface.

### Intended users

- Small and medium-sized business owners
- Sales and marketing teams
- Customer-success and retention teams
- Operations and business analysts
- Non-technical managers who need actionable insights from data

### Welcome experience

The assistant should greet the user, ask for their name optionally, and then ask **“How may I assist you today?”** Present the four priority workflows and the separate **Anything Else** entry:

1. **Customer Churn & Retention** — identify customers at risk and explore retention actions.
2. **Customer Segmentation** — group customers using relevant behaviour or transaction features.
3. **Offer & Campaign Recommendations** — identify suitable customer groups for targeted offers and campaigns, based on available fields and evidence.
6. **Anything Else** — accept a free-text business question, clarify the goal, and provide only analysis the system can support; otherwise explain the limitation and suggest the data or capability needed.

**Frozen 1.1.5 scope decision:** The four priority workflows are **Customer Churn & Retention**, **Customer Segmentation**, **Offer & Campaign Recommendations**, and **Customer Prioritisation / At-Risk Customer Focus**. **Sales & Demand Forecasting** and **Loss, Risk & Anomaly Detection** are not core options for this hackathon MVP; revisit them only after the four priority workflows are stable. The separate general-entry option remains **Anything Else**.

The four priority workflows must be visible and selectable alongside **Anything Else**. Do not present any workflow as fully implemented unless it passes its tests.

### Common user journey

1. Greet the user and show the four priority workflows plus “Anything Else”.
2. User chooses a workflow or types a question.
3. Assistant asks only for the data/context required by that workflow.
4. User enters figures or uploads a supported CSV.
5. Validate the input and explain any errors before analysis.
6. Run the appropriate model or deterministic statistical analysis.
7. Present findings, assumptions, limitations, and recommended next steps.
8. Where relevant, allow the user to download the results.
9. Do not invent data, causes, probabilities, accuracy, or business outcomes.

---

## 2. Non-Negotiable Build Rules

- [ ] Work phase-by-phase and pass each phase's exit gate before expanding scope.
- [ ] Keep the checklist as the single execution tracker.
- [ ] Use public datasets with a verifiable source and appropriate usage terms.
- [ ] Do not claim that public demo data represents a particular company's private data.
- [ ] Do not hard-code example outputs and present them as live model predictions.
- [ ] A model prediction is not proof of causation. Recommendations must be framed as evidence-informed suggestions to test.
- [ ] All four priority workflows and the “Anything Else” entry must be accessible in the UI. Their actual capabilities and limitations must be transparent.
- [ ] “Anything Else” must not pretend to solve every possible business problem; it must clarify, answer within capability, or state the limitation.
- [ ] Use the minimum necessary inputs, but never omit a field required by the selected analysis.
- [ ] Validate inputs at both UI and API layers.
- [ ] Validate every row in CSV batch processing and return row-specific errors.
- [ ] Use consistent schemas and preprocessing between individual and batch paths for the same workflow.
- [ ] Keep the model/analytics services separate from the UI so another channel can reuse them.
- [ ] Do not put API keys, tokens, passwords, `.env` files, or private data in Git.
- [ ] Never report unmeasured model metrics or guaranteed business impact.
- [ ] Prioritize working functionality, validation, testing, and submission over decorative UI polish.
- [ ] Do not commit to live WhatsApp functionality until Meta/WhatsApp Business Platform access, credentials, webhook configuration, and testing are available.

---

# BUILD ROADMAP

| Phase | Focus | Suggested timebox | Exit condition |
|---|---|---:|---|
| 1 | Scope, workflows, data and API decisions | 1–1.5 h | Target users, four priority workflows, data plan and boundaries agreed |
| 2 | Public data and core analytics/model services | 3–4 h | Each in-scope workflow has a tested analysis path or an explicitly documented blocker |
| 3 | Conversational web UI | 2–3 h | Six options, guided questions, data entry/upload and results work |
| 4 | Backend, integration and channel readiness | 2–3 h | UI calls validated APIs; WhatsApp is integrated only if prerequisites are available |
| 5 | Testing, deployment, demo and submission | 2–3 h | Honest end-to-end demo, tested critical paths and submission materials ready |
| | **Total planning range** | **10–14.5 h** | Keep contingency time; reduce optional polish before reducing test coverage |

These are planning estimates, not guarantees. If time becomes constrained, preserve a functional, honest demonstration and make any incomplete workflow limitation explicit.

---

# PHASE 1 · SCOPE & PROJECT SETUP
**Status: IN PROGRESS**

## 1.1 — Lock the problem, workflows and MVP

- [x] Confirm the final hackathon problem statement and keep the official problem wording in the project notes. (See `docs/PROJECT_NOTES.md`.)
- [x] Freeze the one-sentence product goal.
- [x] Confirm the target users and the real decision-making problem they face.
- [x] Confirm the assistant-first experience: greeting → “How may I assist you?” → four priority workflows plus “Anything Else” → workflow-specific questions → analysis → recommendations.
- [x] 1.1.5 Confirm the four priority workflows and explicitly defer Sales & Demand Forecasting and Loss, Risk & Anomaly Detection:
  - [x] **Churn & Retention:** use a suitable public customer-churn dataset; define the target label and input schema; return a churn-risk prediction only if supported by the trained model; give evidence-linked retention suggestions.
  - [x] **Customer Segmentation:** use customer-level public data; select sensible features; create and explain segments using a clustering or other justified segmentation method; avoid presenting arbitrary cluster IDs as meaningful labels without interpretation.
  - [ ] **Offer & Campaign Recommendations:** use public transaction/customer/product data if available; produce a defensible customer/offer ranking or targeting analysis; do not claim causal uplift without experimental evidence.
  - [ ] **Customer Prioritisation / At-Risk Customer Focus:** rank or shortlist customers using explicit risk/value/priority criteria supported by available data; explain the ranking drivers and limitations.
- [ ] Define **Anything Else** as a safe general entry point: clarify the question, identify required data, answer with supported analysis, or state the limitation. It is not a promise of universal problem-solving.
- [ ] For each workflow, define the minimum input fields, data types, accepted ranges/categories, outputs and error states.
- [ ] Decide which workflows use a trained ML model and which may use transparent statistical/rule-based analysis for the prototype.
- [ ] Select and verify a public dataset for each workflow before making claims about implementation feasibility.
- [ ] Record dataset source, target/columns, licence or usage terms, size, known limitations and preprocessing requirements.
- [ ] Freeze the 48-hour MVP boundary and the “Not in MVP” list.
- [ ] Decide whether the live WhatsApp channel can be implemented during this event based on actual Meta/WhatsApp Business Platform access. If not, keep the code channel-ready and clearly identify live integration as pending—not completed.

### Initial “Not in MVP” boundary

- [ ] No claim that four separate models are production-grade or universally accurate.
- [ ] No direct connection to private company systems or confidential company datasets.
- [ ] No guaranteed revenue growth, churn reduction, loss reduction or other business outcome.
- [ ] No unsupported causal claims or fabricated explanations.
- [ ] No universal open-ended AI that claims to answer every business question.
- [ ] No authentication, billing, enterprise permissions or multi-tenant security unless required and achievable after the core paths work.
- [ ] No live WhatsApp capability claim until the official platform integration has been configured and tested.

## 1.2 — Repository and workspace

- [ ] Verify the existing GitHub repository and local project folder.
- [ ] Review `.gitignore` for Python, React/Vite, environment files, model artefacts and local datasets.
- [ ] Create `.env.example` only for configuration keys actually used; never include real secrets.
- [ ] Create/confirm the following initial layout:

```text
DecisionNex-AI/
├── assets/
│   └── decisionnex-ai-logo.webp
├── README.md
├── MASTER_CHECKLIST.md
├── PROJECT_DECISIONS.md
├── API_CONTRACT.md
├── frontend/
│   ├── public/
│   └── src/
└── backend/
    ├── app/
    │   ├── api/
    │   ├── schemas/
    │   ├── services/
    │   └── main.py
    ├── data/
    │   └── README.md
    ├── models/
    ├── tests/
    └── requirements.txt
```

> This is a planned starter structure, not a claim that all folders already exist. Create folders when their phase begins. Keep datasets/large artefacts out of Git unless deliberately required and permitted. Place the supplied logo in `assets/decisionnex-ai-logo.webp`; update the filename/path if the actual asset uses another format.

- [ ] Confirm the root README logo path matches the actual asset.
- [ ] Make a small, clean Git commit after the project structure is accepted.

## 1.3 — Decision notes and API contract

- [ ] Create `PROJECT_DECISIONS.md` with the problem, users, four priority workflows, input/output definitions, public datasets, chosen methods, MVP boundary, channel plan and deployment decision.
- [ ] Create `API_CONTRACT.md` with endpoint names, request/response examples, validation errors and common response shape.
- [ ] Define a consistent response structure where appropriate: workflow, summary, findings, model/statistical outputs, recommendations, assumptions, limitations and validation warnings.
- [ ] Agree on the API contract before frontend/backend integration.
- [ ] Commit the approved scope notes.

### Phase 1 exit gate

- [ ] Product goal and target users are unambiguous.
- [ ] Four priority workflows and the separate “Anything Else” entry are defined.
- [ ] Public data source and target/input schema are identified for each workflow intended to be demonstrated.
- [ ] MVP and “Not in MVP” boundaries are written down.
- [ ] Web and WhatsApp channel responsibilities are clear.
- [ ] API contract and repository structure are agreed.

**Do not start building multiple workflow implementations until the schemas, datasets and scope are understood.**

---

# PHASE 2 · PUBLIC DATA, ML & ANALYTICS SERVICES

## 2.1 — Dataset verification

Repeat for every workflow being implemented:

- [ ] Verify the dataset is publicly accessible and its source is recorded.
- [ ] Confirm usage terms/licence are suitable for the intended demonstration.
- [ ] Inspect columns, data types, row count, missing values, duplicates and target distribution.
- [ ] Identify leakage risks, biased sampling and other material limitations.
- [ ] Create a small, reproducible preprocessing pipeline.
- [ ] Keep raw datasets separate from application code and avoid committing large files unnecessarily.
- [ ] Document the exact dataset used in the demo.

## 2.2 — Churn & Retention workflow

- [ ] Select a suitable public churn dataset and confirm its target label.
- [ ] Split data into train/test sets appropriately; avoid leakage.
- [ ] Build a simple baseline before trying a more complex model.
- [ ] Choose metrics suited to class imbalance (for example, precision, recall, F1 and ROC-AUC where appropriate).
- [ ] Record actual held-out metrics; do not invent them.
- [ ] Save the complete fitted preprocessing + model pipeline.
- [ ] Define and validate the inference input schema.
- [ ] Return a prediction and probability only if the chosen model/API actually supports them.
- [ ] Explain that a risk prediction is not proof of why a customer churned.
- [ ] Generate practical retention suggestions tied to observed fields/findings and clearly label them as suggestions to test.
- [ ] Test a valid single record, invalid record and supported batch input.

## 2.3 — Customer Segmentation workflow

- [ ] Select a public dataset with suitable customer-level features.
- [ ] Choose relevant numeric/categorical features and preprocessing.
- [ ] Establish a reasonable baseline segmentation method.
- [ ] Fit the method and describe each resulting segment using actual feature summaries.
- [ ] Check whether the clusters are interpretable and useful; do not overstate their business meaning.
- [ ] Define single-customer assignment and/or whole-dataset segmentation behaviour clearly.
- [ ] Return segment summaries and suggested actions grounded in segment characteristics.
- [ ] Test missing values, invalid fields and a small valid dataset.

## Deferred workflow (not a core option): Sales & Demand Forecasting

- [ ] Choose public time-ordered sales/demand data.
- [ ] Validate date and target columns, time frequency, gaps and duplicates.
- [ ] Define the forecast horizon and minimum history required.
- [ ] Establish a simple baseline and evaluate using a time-aware split.
- [ ] Report actual evaluation results and limitations.
- [ ] Return historical summary and forecast only when the input supports it.
- [ ] Avoid causal claims about why sales rose/fell unless evidence supports them.
- [ ] Test insufficient history, invalid dates and malformed inputs.

## 2.4 — Offer & Campaign Recommendations workflow

- [ ] Select a public transaction, product, rating or customer dataset appropriate to the intended task.
- [ ] Decide whether the prototype provides product recommendations, customer targeting, offer-rule suggestions or another clearly bounded function.
- [ ] Implement the simplest defensible ranking/association/targeting method.
- [ ] Explain the evidence behind a recommendation where feasible.
- [ ] Do not claim that an offer will cause conversion or incremental revenue without experimental evidence.
- [ ] Test missing product/customer fields and empty/no-match results.

## Deferred workflow (not a core option): Loss, Risk & Anomaly Detection

- [ ] Choose a public dataset relevant to transactions, operations, loss or risk.
- [ ] Define what an “anomaly” means for this dataset and what the method can detect.
- [ ] Implement a baseline statistical or ML method justified by the data.
- [ ] Return flagged records, scores/reasons where supported, and limitations.
- [ ] Distinguish “unusual pattern” from confirmed fraud, misconduct or financial loss.
- [ ] Test normal, unusual, missing and invalid records.

## 2.7 — Shared service and model acceptance

- [ ] Keep workflow logic in backend service modules, not inside frontend components.
- [ ] Define clear functions for validation, analysis/prediction and response formatting.
- [ ] Reuse preprocessing and schema rules consistently between individual and batch requests.
- [ ] Return predictable, structured errors.
- [ ] Write smoke tests for every implemented workflow.
- [ ] Add model version/dataset/method metadata where practical.
- [ ] Ensure results are reproducible enough for the demo.
- [ ] Mark a workflow **Implemented** only when its acceptance tests pass; otherwise mark it **Partial** or **Blocked**.

### Phase 2 exit gate

- [ ] Every workflow shown as working has a real, tested analysis path.
- [ ] All reported metrics are measured.
- [ ] Inputs, outputs, assumptions and limitations are documented.
- [ ] No hard-coded demo result is represented as a live prediction.
- [ ] At least one complete end-to-end workflow is stable before broadening further.

---

# PHASE 3 · CONVERSATIONAL WEB UI

## 3.1 — App shell and brand

- [ ] Build a responsive React + Vite application.
- [ ] Use the DecisionNex AI logo from the `assets/` directory (or copy it into `frontend/public/assets/` if needed for web serving).
- [ ] Create a clean ChatGPT-style conversational layout with readable messages, input area, loading state and error feedback.
- [ ] Make the initial greeting clear and friendly; ask the user's name optionally, not as a barrier.
- [ ] Display **“How may I assist you today?”** with six visible options.
- [ ] Ensure all four priority workflows remain easy to find; “Anything Else” is the separate general entry.
- [ ] Keep layout usable on desktop and mobile widths.

## 3.2 — Guided workflow conversations

- [ ] Clicking a core option opens the relevant guided workflow.
- [ ] Ask only for fields needed by that workflow.
- [ ] Explain why a file or field is needed where the requirement is not obvious.
- [ ] Support structured manual entry where feasible.
- [ ] Support CSV upload for workflows whose batch semantics are defined.
- [ ] Display required columns and a downloadable/sample schema if practical.
- [ ] Show validation errors before submission.
- [ ] Show a progress/loading state while processing.
- [ ] Present findings, predictions or summaries separately from recommendations and limitations.
- [ ] Do not display made-up charts, probabilities, metrics or explanations.
- [ ] Allow the user to start a new question or return to the four priority workflows plus “Anything Else”.
- [ ] “Anything Else” asks clarifying questions and falls back honestly when the requested capability is unsupported.

## 3.3 — Results and accessibility

- [ ] Use clear labels and plain language for non-technical users.
- [ ] Display warnings, assumptions and known limitations.
- [ ] Provide downloadable results for batch workflows if time allows.
- [ ] Ensure controls are keyboard accessible and labels are readable.
- [ ] Test empty state, invalid input, loading state, success state and server error state.

### Phase 3 exit gate

- [ ] Greeting and all four priority workflows plus “Anything Else” are accessible.
- [ ] Each implemented workflow asks the correct questions.
- [ ] UI sends valid requests to the API and shows real responses.
- [ ] Errors are understandable and the interface remains responsive.

---

# PHASE 4 · BACKEND, CHANNELS & DEPLOYMENT

## 4.1 — FastAPI backend

- [ ] Create the FastAPI app and run locally with Uvicorn.
- [ ] Add a health endpoint.
- [ ] Add a workflow discovery/metadata endpoint if useful.
- [ ] Add typed request/response schemas.
- [ ] Add one endpoint per workflow or a clearly structured workflow endpoint; keep routing maintainable.
- [ ] Add individual and batch endpoints only where the workflow supports those modes.
- [ ] Validate payloads, file types, file sizes, CSV columns, row values and row counts.
- [ ] Return structured validation errors with row/field information where possible.
- [ ] Configure CORS for the actual frontend origin.
- [ ] Verify `/docs` locally.
- [ ] Add API tests for valid and invalid requests.

## 4.2 — WhatsApp assistant channel

**This channel depends on access to the official WhatsApp Business Platform/Cloud API and a reachable webhook endpoint. A link that opens WhatsApp is not itself an integrated AI assistant.**

- [ ] Confirm the project has the necessary Meta developer/business setup and WhatsApp Business Platform access.
- [ ] Confirm phone number, access token, webhook verification and messaging configuration requirements.
- [ ] Store credentials in environment variables or the deployment secret manager; never commit them.
- [ ] Create a WhatsApp webhook endpoint and verify incoming requests.
- [ ] Map incoming text to the same workflow router used by the web assistant.
- [ ] Reuse the same validation and analysis services; do not duplicate business logic.
- [ ] Keep conversational state per sender/session safely and minimally.
- [ ] Handle unsupported messages, invalid inputs, CSV/file limitations and API failures gracefully.
- [ ] Verify any relevant message-template, user-consent, session-window and platform policy requirements before production use.
- [ ] Test a complete message → workflow selection → follow-up question → analysis → response loop.
- [ ] Add a “Chat on WhatsApp” link/button in the web UI only when a valid destination is configured.
- [ ] If credentials or setup are unavailable during the hackathon, mark **Live WhatsApp integration: Blocked by external prerequisite**. Do not fake a live integration; demonstrate the planned architecture and preserve a clean integration point.

## 4.3 — Deployment

- [ ] Deploy the frontend to Vercel.
- [ ] Choose a backend host that supports the Python API and model dependencies reliably; use Vercel for the backend only if the chosen FastAPI/model structure is compatible.
- [ ] Configure the frontend API base URL using deployment environment variables.
- [ ] Configure CORS for the deployed frontend.
- [ ] Confirm the deployed health endpoint responds.
- [ ] Confirm frontend-to-backend connectivity.
- [ ] Confirm each implemented workflow works on the deployed environment.
- [ ] Confirm file uploads, timeouts, memory and model artefact size are within host limits.
- [ ] Configure a public HTTPS webhook URL if WhatsApp integration is being attempted.
- [ ] Never expose private keys/tokens in frontend code or logs.

### Phase 4 exit gate

- [ ] Deployed web frontend calls the real backend successfully.
- [ ] API validation and error handling work.
- [ ] Any claimed live WhatsApp integration has passed a real end-to-end test.
- [ ] Blocked external prerequisites are stated honestly.

---

# PHASE 5 · INTEGRATION, TESTING & HACKATHON SUBMISSION

## 5.1 — End-to-end test matrix

- [ ] First-time visit → greeting → four priority workflows plus “Anything Else”.
- [ ] Each of the four priority workflows and the separate “Anything Else” option can be selected.
- [ ] Each workflow requests only its defined required inputs.
- [ ] Valid request returns real analysis/prediction output.
- [ ] Invalid manual input produces a useful error.
- [ ] Missing/extra CSV columns are handled clearly.
- [ ] Empty/malformed CSV is rejected safely.
- [ ] Row-level errors identify affected rows where possible.
- [ ] Large input/file is handled within defined limits.
- [ ] API unavailable/timeout returns a useful error state.
- [ ] “Anything Else” handles an unclear request by asking a clarifying question.
- [ ] “Anything Else” refuses to pretend an unsupported analysis was performed.
- [ ] Outputs distinguish predictions/observations from recommendations.
- [ ] Model metrics and dataset provenance shown in the demo are genuine.
- [ ] Test desktop and mobile layouts.
- [ ] If WhatsApp is claimed as integrated, test the real WhatsApp round trip.
- [ ] Fix release-blocking issues before adding polish.

## 5.2 — Demo and pitch readiness

- [ ] Prepare a concise story: business problem → assistant → selected workflow → public data/input → real result → recommendation → limitations/impact.
- [ ] Demonstrate the four priority workflows and the “Anything Else” entry in the UI.
- [ ] Run the most reliable end-to-end workflow live.
- [ ] Demonstrate other workflows only to the extent they are actually implemented and tested.
- [ ] Clearly explain why public datasets are used: no private company data is assumed at prototype stage.
- [ ] Explain the difference between the web channel and the WhatsApp integration dependency.
- [ ] Prepare concise answers on feasibility, innovation, data, model evaluation, validation, limitations, privacy and scalability.
- [ ] Do not claim production readiness or guaranteed business outcomes.
- [ ] Verify all submission links and artefacts before the deadline.

## 5.3 — Final repository and release checks

- [ ] Update `README.md` with current features, architecture, setup, dataset sources, limitations and deployment status.
- [ ] Confirm logo path is correct and asset is included where intended.
- [ ] Confirm no secrets, private datasets or unnecessary generated files are committed.
- [ ] Run frontend build and backend tests.
- [ ] Verify a fresh clone can follow the setup instructions.
- [ ] Commit and push accepted changes.
- [ ] Keep a working version available for demo.
- [ ] Submit before the official deadline and preserve time for verification.

### Phase 5 exit gate

- [ ] A working, honest demo is ready.
- [ ] Critical paths and error cases have been tested.
- [ ] Only capabilities that passed tests are described as complete.
- [ ] Submission artefacts and links are verified.

---

## 3. Workflow Status Board

Update this board as work proceeds. Do not mark a workflow complete just because its button exists.

| Workflow | Data source verified | Analysis/model implemented | API tested | UI tested | Status |
|---|---|---|---|---|---|
| Customer Churn & Retention | [ ] | [ ] | [ ] | [ ] | Not started |
| Customer Segmentation | [ ] | [ ] | [ ] | [ ] | Not started |
| Sales & Demand Forecasting (deferred; not core MVP) | N/A | N/A | N/A | N/A | Deferred |
| Offers & Recommendation Targeting | [ ] | [ ] | [ ] | [ ] | Not started |
| Loss, Risk & Anomaly Detection (deferred; not core MVP) | N/A | N/A | N/A | N/A | Deferred |
| Anything Else (bounded general entry) | N/A | [ ] | [ ] | [ ] | Not started |
| WhatsApp channel | [ ] | [ ] | [ ] | [ ] | Blocked until platform prerequisites are confirmed |

Allowed status labels: **Not started · In progress · Partial · Blocked · Tested · Complete**.

---

## Agile Task Loop

For each task:

1. **Plan** — choose the smallest next task.
2. **Build** — implement only that task.
3. **Test** — run its acceptance check.
4. **Review** — inspect the result and update this checklist.
5. **Commit** — save a working milestone.
6. **Proceed** — move to the next task only after acceptance passes.

## Definition of Done

A task is done only when:
- The intended behaviour works.
- Relevant valid, invalid and edge cases have been tested.
- The result uses real input/data rather than a hard-coded pretend result.
- Any limitations are stated.
- No secrets or private data have been exposed.
- The corresponding checklist item is checked and the accepted change is committed.

---

<div align="center">

**DECISIONNEX AI · Four priority business workflows plus Anything Else. One conversational assistant. Evidence before claims.**

</div>
