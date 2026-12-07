# Copilot Instructions

## Project

Mergington High School Activities is a small web app for students and teachers. It uses FastAPI, MongoDB, and a static HTML/CSS/JavaScript frontend. Keep the experience straightforward and the code easy to maintain; do not add another app or service.

## Where to make changes

- `src/app.py` creates the FastAPI app, initializes the database, serves static files, and registers routers.
- `src/backend/routers/` contains API endpoints. Keep endpoint paths, query parameters, authentication checks, and response shapes consistent with the existing API.
- `src/backend/database.py` defines the MongoDB client, collections, and seed data. Persist application data in MongoDB rather than adding in-memory substitutes.
- `src/static/` contains the browser interface.
- `src/requirements.txt` pins Python dependencies. Add or change dependencies only when needed.
- `.devcontainer/` contains the MongoDB installation and startup scripts.

## Development and verification

- Install Python dependencies with `pip install -r src/requirements.txt`.
- The app connects to MongoDB at `mongodb://localhost:27017/`. Start the local database with `bash .devcontainer/startMongoDB.sh`.
- Run the app from the repository root with `python -m uvicorn src.app:app --host 0.0.0.0 --port 8000`.
- Use `/docs` to inspect and manually exercise the API.
- For Python changes, run the relevant tests if present and at least check syntax with `python -m compileall -q src`. For API or UI changes, verify the affected behavior in the running app.
- Keep setup and usage documentation accurate when changing commands, dependencies, API behavior, or persistence.

## Implementation guidelines

- Follow the existing Python and frontend patterns; keep route handlers focused and avoid unnecessary abstractions.
- Preserve simple student and teacher workflows and the school context described in `.github/copilot-instructions-ext.md`.
- Do not expose password data in API responses or add credentials, tokens, or other secrets to source control.
- Make changes narrowly, and do not claim behavior or tests that have not been verified.

## Documentation

- Keep setup and usage instructions accurate and easy for staff to follow.
