# DecisionNex AI — Master Build Checklist
**PU Digital Hackathon 2.0 | Target: 10–15 focused hours | Working rule: no scope drift**

> The event schedule allows 48 hours, from **18 Dec 2026, 11:00 AM to 20 Dec 2026, 11:00 AM**, but our own implementation budget is only **10–15 focused hours**. Build the smallest reliable end-to-end product first. The hackathon schedule includes feedback/mentoring rounds and a final submission deadline, so preserve time for testing and submission.

## Non-negotiable execution rules
- [ ] Work phase-by-phase in the order below. Do not start a later phase until the current phase's exit criteria pass.
- [ ] Follow Agile SDLC: **Plan → Build → Test → Review → Accept → Next task**. Keep tasks small and demonstrable.
- [ ] This is a task checklist, not project documentation. Write the code and make the implementation decisions yourself; use this file to track work.
- [ ] No unapproved features, redesigns, refactors, extra libraries, or scope expansion.
- [ ] Every task must have a visible result and a pass/fail acceptance check.
- [ ] Use the minimum necessary inputs, but never omit an input required for a valid prediction.
- [ ] Support both **single-record prediction** and **batch prediction from CSV**.
- [ ] Validate inputs at the UI and API layers. Errors must be clear, specific, and user-friendly.
- [ ] Frontend: **React + Vite + React Router**. Backend/API: **FastAPI**, run locally with Uvicorn and expose OpenAPI/Swagger docs. Target **Vercel for both frontend and backend**; choose the compatible project structure/runtime configuration during implementation.
- [ ] Do not claim predictive accuracy or business impact unless measured and verified.

---

## Phase 1 — Project Initiation & Decisions
**Time budget: 1–1.5 hours**

### 1.1 Lock scope
- [ ] Confirm the exact problem statement and one-sentence product goal.
- [ ] Define the exact prediction target and intended user workflow from the selected problem statement and available dataset before coding. Individual/group prediction describes the two access modes; age was only an example of validation, not a required input.
- [ ] Define the MVP only: one trained model, one single-prediction flow, one CSV batch-prediction flow, results, and validation.
- [ ] List the required input fields and valid range/allowed values for each field.
- [ ] Define the output fields and what a prediction result means.
- [ ] Freeze a short “Not in MVP” list.

### 1.2 Create the project workspace
- [ ] Create the project root and agreed frontend/backend/model folders.
- [ ] Initialise Git and make the first commit.
- [ ] Create the GitHub repository and push the initial commit.
- [ ] Add `.gitignore`; ensure datasets, secrets, virtual environments, build output, and local environment files are excluded where appropriate.
- [ ] Create `.env.example` for required configuration keys; never commit real secrets.
- [ ] Create `MASTER_CHECKLIST.md` in the repository root and use it as the single task tracker.

### 1.3 Save decisions as lightweight Markdown (not documentation)
- [ ] Create `PROJECT_DECISIONS.md` with: problem, target user, prediction target, input schema, output schema, chosen stack, MVP boundary, and deployment plan.
- [ ] Create `API_CONTRACT.md` with planned endpoints and request/response examples.
- [ ] Review both files once; do not expand them into full documentation now.

**Exit gate:** scope, prediction target, inputs/outputs, repo, and API contract are agreed and committed.

---

## Phase 2 — AI Model (Core)
**Time budget: 3–3.5 hours**

### 2.1 Data and target
- [ ] Identify the dataset and verify its source, licence/usage suitability, target column, and required features.
- [ ] Inspect rows, columns, data types, missing values, duplicates, class/target distribution, and obvious invalid values.
- [ ] Separate features from the target; prevent target leakage.
- [ ] Define a reproducible train/test split and the correct evaluation metric for the task.

### 2.2 Train and evaluate
- [ ] Build the smallest valid preprocessing + model pipeline.
- [ ] Train a baseline model first; only try another model if time and evidence justify it.
- [ ] Evaluate on held-out data using appropriate metrics; record the actual results.
- [ ] Check representative inputs and edge cases.
- [ ] Save the fitted pipeline/model and the exact feature order/schema needed at inference.
- [ ] Create one reusable prediction function that accepts one record and returns a structured result.
- [ ] Create one reusable batch function that accepts multiple records and returns one result per record.

### 2.3 Model acceptance
- [ ] Confirm the saved model can be loaded in a fresh process.
- [ ] Confirm single-record and batch predictions use the same preprocessing and feature order.
- [ ] Record model filename, required features, target meaning, and measured evaluation results in `PROJECT_DECISIONS.md`.

**Exit gate:** saved model loads reliably and passes a repeatable single-record and batch smoke test.

---

## Phase 3 — Frontend (React + Vite)
**Time budget: 2–2.5 hours**

### 3.1 App shell and routes
- [ ] Create the Vite React app.
- [ ] Configure React Router with only the required routes: Home, Prediction, Individual Prediction, Group Prediction, and Results/error states as needed.
- [ ] Build a consistent, responsive layout and clear navigation.
- [ ] Keep the Prediction page to **two parallel cards**: Individual Prediction and Group Prediction.

### 3.2 Individual prediction flow
- [ ] Individual card navigates to the individual prediction form.
- [ ] Render only the required model input fields, with labels, units, placeholders, and valid ranges.
- [ ] Add strict client-side validation for **every input field**: requiredness, type, range, format, and allowed values wherever applicable.
- [ ] Show clear, friendly, field-specific errors for any invalid input; validation rules must come from the agreed input schema, not assumptions about a particular field.
- [ ] Add loading, success, and API-error states.

### 3.3 Group prediction flow
- [ ] Group card opens its own page.
- [ ] Allow CSV upload and show the selected filename.
- [ ] State the required column names and supported file type/size constraints.
- [ ] Apply strict validation to every CSV row and required column; show understandable errors for missing columns, invalid values, empty files, and malformed CSVs.
- [ ] Provide a clear results state for multiple records.

### 3.4 Frontend acceptance
- [ ] Verify all routes and browser refresh behaviour.
- [ ] Verify keyboard-friendly controls and readable validation messages.
- [ ] Use a small mock response only where needed to build the UI before the API is ready; remove the mock before final acceptance.

**Exit gate:** both flows are navigable, validated, responsive, and ready to connect to the API.

---

## Phase 4 — Backend, API & Deployment
**Time budget: 2.5–3 hours**

### 4.1 FastAPI service
- [ ] Create the FastAPI application and run it locally with Uvicorn.
- [ ] Confirm Swagger/OpenAPI is available at `/docs` and the OpenAPI schema is available.
- [ ] Implement a health endpoint.
- [ ] Implement a single-record prediction endpoint using the saved model pipeline.
- [ ] Implement a batch prediction endpoint that accepts validated records or a CSV upload, according to the agreed API contract.
- [ ] Validate all inputs server-side: required fields, types, ranges, formats, allowed values, and missing/extra columns. Apply equivalent rules to individual and batch prediction paths.
- [ ] Return structured, consistent responses and useful HTTP error messages.
- [ ] Keep model loading efficient; avoid retraining during API requests.
- [ ] Add only the CORS configuration required by the deployed frontend.

### 4.2 Local API checks
- [ ] Test health, valid single prediction, invalid single input, valid batch input, malformed CSV, missing columns, and empty input.
- [ ] Confirm batch results map back to the correct input rows.
- [ ] Confirm API errors do not expose secrets or internal stack traces to users.

### 4.3 Vercel deployment
- [ ] Configure the FastAPI backend for Vercel using a deployment pattern compatible with its Python runtime; use Uvicorn for local development and API/Swagger verification.
- [ ] Configure frontend and backend deployment settings, build commands, environment variables, and API base URL.
- [ ] Deploy the backend/API and verify the live health endpoint and `/docs`.
- [ ] Deploy the frontend and verify it uses the deployed API URL.
- [ ] Keep secrets in deployment environment settings, never in source code.
- [ ] If the selected model/runtime cannot be deployed within the available time or platform constraints, stop and choose the simplest compatible deployment approach rather than adding infrastructure.

**Exit gate:** deployed frontend can successfully call the deployed API for both individual and batch predictions.

---

## Phase 5 — Integration, Final Testing & Submission
**Time budget: 1.5–2 hours**

### 5.1 End-to-end testing
- [ ] Test the complete individual path: form → validation → API → prediction → displayed result.
- [ ] Test the complete batch path: CSV upload → validation → API → per-row results.
- [ ] Test boundary values and invalid inputs for every field in the agreed schema, plus invalid CSV rows and missing/extra columns.
- [ ] Test missing columns, wrong data types, empty CSV, malformed CSV, and API unavailable state.
- [ ] Test on a fresh browser session and at least one narrow/mobile viewport.
- [ ] Fix only release-blocking bugs; defer non-essential polish.

### 5.2 Final delivery
- [ ] Confirm GitHub contains the working code and no secrets.
- [ ] Add a concise `README.md` with setup, run commands, deployed links, API docs link, input schema, and known limitations.
- [ ] Capture genuine screenshots of the working app and Swagger docs if required for submission.
- [ ] Prepare a short demo path: problem → upload/enter data → prediction → result → value.
- [ ] Verify deployed links and the required submission artefacts.
- [ ] Make a final Git commit and push.
- [ ] Reserve time to submit before the official **11:00 AM, 20 Dec 2026** deadline.

**Exit gate:** the deployed MVP works end-to-end, the repository is clean, and submission links/materials are ready.

---

## Time budget (target: 12–13.5 focused hours)

| Phase | Target |
|---|---:|
| 1. Initiation & decisions | 1–1.5 h |
| 2. AI model | 3–3.5 h |
| 3. Frontend | 2–2.5 h |
| 4. Backend & deployment | 2.5–3 h |
| 5. Integration, testing & submission | 1.5–2 h |
| **Total** | **10–12.5 h** |

Keep the remaining available time as contingency. If a task threatens the time budget, cut optional polish—not validation, core functionality, testing, or submission readiness.

## Agile task rule
For each unchecked task:
1. **Plan:** identify the smallest next task.
2. **Build:** implement only that task.
3. **Test:** run its acceptance check immediately.
4. **Review:** inspect the result and update this checklist.
5. **Commit:** commit a working milestone.
6. **Proceed:** move to the next task only after acceptance passes.

**Definition of Done:** the feature works in the intended flow, validation/error states are tested, no secrets are committed, and the relevant checklist item is checked.
