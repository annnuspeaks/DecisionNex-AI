<div align="center">

<img src="assets/decisionnex-ai-orbital-logo.webp" alt="DecisionNex-AI Logo" width="900" />

# DecisionNex-AI

### AI-Powered Business Decision Support Platform

**Turn business data into clearer predictions, insights, and decisions.**

[Repository](https://github.com/annnuspeaks/DecisionNex-AI)

</div>

---

## Overview

DecisionNex-AI is a proposed AI-powered business decision-support platform being developed for **PU Digital Hackathon 2.0**. The goal is to help users submit business data, run supported machine-learning predictions, and interpret the results through a clean, accessible interface.

The project will be built in focused phases, following an Agile SDLC workflow and a task-based master checklist. Features will be described as complete only after they have been implemented and verified.

## Planned MVP

- **Individual prediction:** choose a prediction and enter the required input through a dedicated form.
- **Group prediction:** upload a CSV containing rows with the same required input fields and receive results for multiple records.
- **Input validation:** validate all submitted values and uploaded CSV data against the selected model's schema, types, allowed ranges, required fields, and other applicable constraints. Show clear, user-friendly errors for invalid data.
- **Prediction results:** present individual and batch results in a clear, understandable format.
- **Responsive interface:** provide a clean experience across common screen sizes.

The final prediction options and required inputs will be determined during model selection and implementation. No specific model or feature should be treated as completed until it is verified.

## User Flow

The Prediction page will present two parallel choices:

| Individual Prediction | Group Prediction |
| --- | --- |
| Select an available prediction. | Open the batch prediction page. |
| Complete a validated input form. | Upload a CSV using the required input columns. |
| Submit and view the prediction result. | Validate the file and rows, then view results for the accepted records. |

Both paths will use consistent validation rules. Invalid inputs or CSV files should produce actionable messages rather than silent failures.

## Planned Technology Stack

| Area | Planned technology |
| --- | --- |
| Frontend | React |
| Frontend tooling and development server | Vite |
| Client-side routing | React Router |
| Backend API | Python with FastAPI |
| API server for local development | Uvicorn |
| API exploration and testing | FastAPI-generated Swagger UI |
| Deployment | Vercel, subject to validating the deployment setup for the Python API and frontend |

The final deployment architecture will be chosen during project initiation and verified with a working deployment. Frontend and backend hosting may require separate Vercel projects or configuration depending on runtime and platform constraints.

## Development Approach

Development will follow an Agile, phase-based workflow with small, verifiable tasks. The master checklist is the working source of truth for implementation progress.

1. **Project initiation** — confirm scope, requirements, architecture, repository setup, and key decisions.
2. **AI model** — identify suitable data, establish the prediction approach, train/evaluate the model, and define its input/output contract.
3. **Frontend** — build the routing, prediction landing page, individual form, group upload flow, validation feedback, and result views.
4. **Backend** — implement prediction APIs, request/file validation, model integration, and error handling.
5. **Testing and documentation** — verify end-to-end workflows, deployment, and project instructions.

The development target is a tightly scoped MVP. The event's 48-hour window is the overall event limit; implementation time is being planned realistically around available working hours. Scope will be prioritised rather than expanded with unrelated features.

## Repository Structure

The repository will grow as each phase is implemented. The intended high-level layout is:

```text
DecisionNex-AI/
├── assets/
│   └── decisionnex-ai-orbital-logo.webp
├── frontend/                 # React + Vite application (planned)
├── backend/                  # FastAPI application and model API (planned)
├── tests/                    # Automated tests (planned)
├── MASTER_CHECKLIST.md        # Task-based implementation checklist
├── README.md                 # Project overview and setup instructions
├── .gitignore
└── LICENSE
```

This is a planned structure, not a claim that all folders or features already exist.

## Project Status

**Current stage: Project initiation**

- [x] GitHub repository created.
- [x] Local project directory connected to the GitHub repository.
- [x] Master development checklist committed.
- [ ] Finalise the project scope and technical decisions.
- [ ] Implement and evaluate the prediction model.
- [ ] Build the frontend and backend MVP.
- [ ] Test individual and CSV-based group predictions.
- [ ] Deploy and verify the working application.

Update this section as tasks are completed and verified.

## Local Development

The frontend and backend setup commands will be added once their project files and dependency manifests have been created. Until then, avoid running setup commands for folders that do not yet exist.

When implementation begins, the expected local workflow will be:

1. Install the documented frontend and backend dependencies.
2. Configure required environment variables without committing secrets.
3. Run the frontend using Vite.
4. Run the FastAPI application using Uvicorn.
5. Test API endpoints through the generated Swagger UI.
6. Verify individual prediction, CSV validation, batch prediction, and error states.

## Responsible Data Handling

- Do not commit API keys, credentials, private datasets, or environment files containing secrets.
- Validate data on the backend even when the frontend also validates it.
- Avoid exposing sensitive row-level data in logs or error messages.
- Clearly report invalid files, invalid rows, and prediction failures.

## License

This project is distributed under the repository's MIT License. See [`LICENSE`](LICENSE) for details.

---

<div align="center">

**DecisionNex-AI · PU Digital Hackathon 2.0**

*Built step by step. Tested before claimed complete.*

</div>
