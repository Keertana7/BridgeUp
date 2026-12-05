# BridgeUp

BridgeUp is a web application for exploring interview experiences and questions, practicing interview questions, and accessing student-focused support. The repository contains a React/Vite frontend, a FastAPI backend, and Python ingestion utilities that connect to Supabase and external AI/Google Sheets services.

## Project layout

- `frontend/` — React application served by Vite.
- `backend/` — FastAPI application, API routes, and Python dependencies.
- `ingestion/` — shared ingestion and data-processing scripts used by the backend and for manual data workflows.
- `tests/` — tests for ingestion utilities.
- `backend/INGESTION.md` — detailed notes on ingestion triggers, PDF uploads, and the optional form-answer backfill.

## Prerequisites

Install the following before setting up BridgeUp:

- Git
- Python 3.10 or later
- Node.js 20.19+ or 22.12+ and npm (required by the Vite 8 frontend)
- A Supabase project with the tables and authentication configuration expected by the application
- API credentials for the external services you intend to use (see [Configuration](#configuration))

The repository does not include database migrations or a Supabase schema setup. Configure the Supabase project and required tables separately before expecting database-backed features to work.

## Clone the repository

```bash
git clone https://github.com/Keertana7/BridgeUp.git
cd BridgeUp
```

## Configuration

Create local environment files from the examples:

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

On Windows Command Prompt, use `copy` instead of `cp`. Replace the example values with credentials and URLs for your own services. The `.env` files are ignored by Git; do not commit secrets.

### Backend: `backend/.env`

Set the following values as needed:

| Variable | Required for | Description |
| --- | --- | --- |
| `SUPABASE_URL` | Backend startup and database features | URL of your Supabase project. |
| `SUPABASE_KEY` | CRUD routes and authentication-related Supabase access | Supabase anon/public key. This is not a replacement for the service-role key. |
| `SUPABASE_SERVICE_ROLE_KEY` | Backend services and ingestion | Server-side Supabase service-role key. Keep it private; never put it in the frontend environment. |
| `NVIDIA_API_KEY` | NVIDIA text generation | NVIDIA API key. |
| `GEMINI_API_KEY` | Gemini text generation and ingestion | Google Gemini API key. |
| `AI_TEXT_PROVIDER` | Optional | Preferred text provider: `nvidia` or `gemini`. Defaults to `nvidia`; the backend can fall back to the other provider if its key is configured. |
| `NVIDIA_MODEL` | Optional | NVIDIA model name. Defaults to `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning`. |
| `GEMINI_MODEL` | Optional | Gemini text model. The example defaults to `gemini-3.8-flash`. |
| `GEMINI_EMBEDDING_MODEL` | Ingestion/embedding workflows | Gemini embedding model; the example defaults to `gemini-embedding-001`. |
| `GOOGLE_SHEET_API_URL` | Scheduled/manual Google Sheets ingestion | Read-only HTTP endpoint that returns form responses as a JSON list of objects. |

### Frontend: `frontend/.env`

| Variable | Description |
| --- | --- |
| `VITE_API_URL` | Primary FastAPI base URL. For the local setup below, use `http://localhost:8001`. |
| `VITE_AI_API_URL` | Optional separate AI API base URL. The repository's `backend/main.py` includes the AI and chat routes in the same FastAPI app, so you can set this to `http://localhost:8001` for the single-backend setup. Use `http://localhost:8000` only if you separately run an AI API at that address. |
| `VITE_SUPABASE_URL` | Supabase project URL used by the browser for client-side authentication. |
| `VITE_SUPABASE_ANON_KEY` | Supabase anon/public key used by the browser. Never use a service-role key here. |
| `VITE_GOOGLE_FORM_URL` | Share URL of the Google Form used to collect interview experiences. |

Only values prefixed with `VITE_` are exposed to browser code. Do not put private keys in the frontend environment.

## Install dependencies

### Backend

From the repository root, create and activate a virtual environment, then install the pinned Python dependencies:

**macOS/Linux**

```bash
python3 -m venv backend/venv
source backend/venv/bin/activate
python -m pip install --upgrade pip
pip install -r backend/requirements.txt
```

**Windows PowerShell**

```powershell
py -m venv backend\venv
.\backend\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r backend\requirements.txt
```

If PowerShell prevents environment activation, use the equivalent executable directly: `backend\venv\Scripts\python.exe`.

### Frontend

```bash
cd frontend
npm ci
```

`npm ci` installs the exact dependency versions recorded in `frontend/package-lock.json`.

## Run the application locally

Start the backend and frontend in separate terminals. Confirm both environment files are configured first.

### 1. Start the backend

From the repository root:

**macOS/Linux**

```bash
cd backend
../backend/venv/bin/python -m uvicorn main:app --reload --host 127.0.0.1 --port 8001
```

**Windows PowerShell**

```powershell
cd backend
.\venv\Scripts\python.exe -m uvicorn main:app --reload --host 127.0.0.1 --port 8001
```

The API is available at `http://localhost:8001`. Visit `http://localhost:8001/docs` for the interactive OpenAPI documentation and `http://localhost:8001/health` for the health check.

### 2. Start the frontend

In another terminal, from the repository root:

```bash
cd frontend
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`). The backend's CORS configuration allows this local development origin.

## Tests and checks

### Backend tests

From the repository root, with the backend dependencies installed:

```bash
python -m unittest discover -s backend/tests -p "test_*.py"
```

The backend integration tests mock external services, including Supabase and ingestion adapters; production credentials are not required for those tests. The root `tests/` directory also contains tests for ingestion modules. Run the tests relevant to the utility being changed in the project's configured Python environment.

### Frontend checks

From `frontend/`:

```bash
npm run lint
npm run build
```

To preview a production build locally after building:

```bash
npm run preview
```

## Ingestion and data workflows

Ingestion is not automatically scheduled by the local app, and this repository does not include production scheduler configuration.

- To run one Google Sheets ingestion poll, configure `GOOGLE_SHEET_API_URL`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, and `GEMINI_API_KEY`, then run from the repository root:

  ```bash
  python backend/ingestion_worker.py
  ```

  The configured endpoint must return a JSON list of row objects. For production polling, configure a scheduled job on your hosting platform and prevent concurrent pollers. The current adapter does not implement Google OAuth/service-account authentication or in-request network retries; see `backend/INGESTION.md` for details.

- PDF uploads are handled by the authenticated `POST /ingestion/pdfs` endpoint. The deployed database must expose the required `submitted_by` and extraction-status fields. Upload processing uses in-process FastAPI background tasks, so a host restart can interrupt work; see `backend/INGESTION.md` before deploying this workflow.

- Form-answer backfill is a manual operation, not part of startup or normal ingestion. It defaults to a dry run. Review the report and the instructions in `backend/INGESTION.md` before explicitly applying updates.

## Production notes

- Configure secrets through the deployment platform's secret/environment-variable manager rather than committing `.env` files.
- Deploy the frontend and backend with the correct API URLs and Supabase project settings. Ensure the backend CORS allowlist includes the deployed frontend origin; the current code permits localhost and Vercel origins.
- Provide a persistent/durable design for PDF processing if uploads must survive backend restarts; the current background-task implementation is not a durable queue.
- Configure and test the database schema, authentication, and required external API access in the target environment. The repository does not provision these external resources.

## Troubleshooting

- **Backend fails on startup with missing Supabase credentials:** check `backend/.env`, confirm it contains `SUPABASE_URL`, `SUPABASE_KEY`, and `SUPABASE_SERVICE_ROLE_KEY`, and start Uvicorn from the `backend/` directory as shown above.
- **AI features report missing credentials:** configure at least one of `NVIDIA_API_KEY` or `GEMINI_API_KEY` in `backend/.env`. Check `AI_TEXT_PROVIDER` if you set it.
- **Frontend cannot reach the API:** verify the backend is listening on port `8001` and that `VITE_API_URL` (and `VITE_AI_API_URL`, if used) matches it. Restart Vite after changing `.env` values.
- **Browser reports a CORS error:** verify the frontend origin is permitted by the CORS settings in `backend/main.py`.
- **Database-backed pages return errors:** verify the Supabase project has the expected tables, columns, policies, and authentication setup. This repository does not include database migrations.
