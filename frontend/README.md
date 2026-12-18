# DecisionNex AI Frontend Prototype

Responsive React + Vite UI based on the provided reference image.

## Run
Install Node.js 20+, extract this folder, then run:

```bash
npm install
npm run dev
```

## Included
- Responsive dashboard and sidebar navigation
- Five priority workflows plus **Anything Else**
- CSV file picker (local UI only)
- Chat composer and local conversation preview
- Analysis panel with placeholder values, explicitly marked as a preview

## Not connected yet
No FastAPI backend, trained models, real CSV upload, authentication, persistent analysis storage, or WhatsApp integration is connected. The UI intentionally does not present placeholder metrics as real predictions.

## Next milestone
Implement FastAPI contracts for workflow routing, dataset validation, and task-specific model execution; then connect frontend loading, error, and results states.
