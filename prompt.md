# Task Tracker — DevOps-First Project Prompt

## Project Overview

Build a **Task Tracker web application** whose primary purpose is to demonstrate professional-grade DevOps engineering. The web app itself should be clean, functional, and presentable — but the real deliverable is the infrastructure, automation, and operational discipline surrounding it. Think of the app as a vehicle to showcase Docker, GitHub Actions, CI/CD pipelines, environment management, and container orchestration.

---

## Guiding Philosophy

> "The app ships because the pipeline works — not the other way around."

Every decision should prioritize **operational correctness** over feature richness. A reviewer should be able to clone this repo, run one command, and have a fully working local environment. A push to any branch should trigger automated quality gates. A merge to `main` should deploy without manual intervention.

---

## The Web Application

### What It Does

A minimal task management interface. Nothing more, nothing less. Users can:

- View a list of tasks (with status indicators for complete/incomplete)
- Add a new task (title required, optional description)
- Toggle a task between complete and incomplete
- Delete a task

### Design Standards

The frontend should look **intentional and professional** — not a tutorial app. Use a clean, dark or neutral color palette. Typography should be readable. Layout should be responsive. No Bootstrap or UI component libraries; write your own CSS or use Tailwind utility classes. The goal is a UI that someone would not be embarrassed to show in a portfolio.

### Frontend Stack

- **React** (via Vite) — fast dev server, optimized production builds
- **Axios** — HTTP client for API calls
- **Tailwind CSS** — utility-first styling
- Environment variables prefixed with `VITE_` for API base URL configuration
- No routing library needed — single page is sufficient

### Backend Stack

- **Node.js with Express** — RESTful API server
- **SQLite with better-sqlite3** — zero-config, file-based database; the DB file lives in a Docker volume
- **CORS configured** to accept requests from the frontend origin
- **Helmet.js** — sets secure HTTP headers
- **Morgan** — HTTP request logging to stdout (so Docker logs capture it)
- Environment variables loaded via `dotenv`

### API Contract

```
GET    /tasks           → returns array of all tasks
POST   /tasks           → creates a task, returns the created task
PUT    /tasks/:id       → toggles completed status, returns updated task
DELETE /tasks/:id       → deletes task, returns 204 No Content
GET    /health          → returns { status: "ok", timestamp } — used by Docker healthcheck
```

All responses use `Content-Type: application/json`. All error responses follow `{ error: "message" }` shape.

### Database Schema

```sql
CREATE TABLE IF NOT EXISTS tasks (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  title      TEXT NOT NULL,
  description TEXT DEFAULT '',
  completed  INTEGER DEFAULT 0,
  created_at TEXT DEFAULT (datetime('now'))
);
```

---

## Repository Structure

```
task-tracker-cicd/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── TaskList.jsx
│   │   │   ├── TaskItem.jsx
│   │   │   └── AddTaskForm.jsx
│   │   ├── api/
│   │   │   └── tasks.js          ← all Axios calls centralized here
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   ├── index.html
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── .env.example              ← VITE_API_URL=http://localhost:3001
│   ├── Dockerfile
│   ├── .dockerignore
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   │   └── tasks.js
│   │   ├── controllers/
│   │   │   └── tasksController.js
│   │   ├── db/
│   │   │   ├── database.js       ← SQLite connection + initialization
│   │   │   └── migrate.js        ← runs CREATE TABLE IF NOT EXISTS
│   │   └── app.js                ← Express app setup (no listen here)
│   ├── tests/
│   │   ├── tasks.test.js         ← integration tests using supertest
│   │   └── health.test.js
│   ├── server.js                 ← entry point, calls app.listen
│   ├── .env.example              ← PORT=3001, DB_PATH=./data/tasks.db
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── jest.config.js
│   └── package.json
│
├── .github/
│   └── workflows/
│       ├── ci.yml                ← runs on every push to any branch
│       └── deploy.yml            ← runs on push/merge to main only
│
├── docker-compose.yml            ← local development orchestration
├── docker-compose.prod.yml       ← production overrides
├── .env.example                  ← top-level combined example
├── .gitignore
├── Makefile                      ← convenience commands (make up, make test, etc.)
└── README.md
```

---

## Docker Architecture

### Design Principles

- Each service has its own `Dockerfile` using **multi-stage builds**
- Images must be as small as possible — use `node:20-alpine` as base
- No secrets baked into images — all config via environment variables
- The backend container mounts a **named Docker volume** for the SQLite database file, so data persists across container restarts
- Containers communicate over a **user-defined bridge network** (not the default bridge)
- The frontend container serves the Vite production build via a lightweight static server (`serve` package or nginx-alpine)

### Frontend Dockerfile Stages

1. **builder** — installs deps, runs `vite build`, outputs to `/app/dist`
2. **runner** — copies only the `dist` folder, installs `serve`, exposes port 80

### Backend Dockerfile Stages

1. **builder** — installs all deps including devDependencies (for build tools if any)
2. **runner** — copies source + installs only production deps (`npm ci --omit=dev`), copies in the built app

### docker-compose.yml (local dev / shared baseline)

- Defines `frontend` and `backend` services
- Defines a named volume `db_data` mounted at `/app/data` inside the backend container
- Defines a custom bridge network `task-tracker-net`
- Backend uses `healthcheck` hitting `GET /health` every 30s
- Frontend `depends_on` backend with `condition: service_healthy`
- Both services read from `.env` files via `env_file` directive
- Ports: frontend on `8080:80`, backend on `3001:3001`

### docker-compose.prod.yml

- Overrides image references to use registry-tagged images instead of local builds
- Sets `restart: always` on all services
- Removes volume mounts that are only needed locally (like source code)

### .env.example (root level)

Documents every environment variable the project uses:

```
# Backend
PORT=3001
DB_PATH=/app/data/tasks.db
NODE_ENV=production

# Frontend (build-time)
VITE_API_URL=http://localhost:3001
```

---

## CI Pipeline — `ci.yml`

**Trigger:** Push to any branch, Pull Request to `main`

**Jobs:**

### Job 1: `lint-and-test-backend`

- Checkout code
- Set up Node 20
- `cd backend && npm ci`
- Run ESLint on `src/` directory
- Run Jest tests with coverage (`npm test -- --coverage`)
- Upload coverage report as a GitHub Actions artifact
- Cache `node_modules` using `actions/cache` keyed on `package-lock.json` hash

### Job 2: `lint-frontend`

- Checkout code
- Set up Node 20
- `cd frontend && npm ci`
- Run ESLint on `src/` directory
- Run `vite build` to confirm the build succeeds
- Cache `node_modules`

### Job 3: `build-docker-images`

- Runs only after jobs 1 and 2 succeed (`needs: [lint-and-test-backend, lint-frontend]`)
- Checkout code
- Set up Docker Buildx
- Log in to GitHub Container Registry (GHCR) using `GITHUB_TOKEN`
- Build backend image with tag `ghcr.io/<owner>/<repo>/backend:sha-${{ github.sha }}`
- Build frontend image with tag `ghcr.io/<owner>/<repo>/frontend:sha-${{ github.sha }}`
- Push both images to GHCR
- On `main` branch only: also tag and push with `latest`

### Job 4: `security-scan` (runs in parallel with job 3)

- Use `aquasecurity/trivy-action` to scan both Docker images for HIGH and CRITICAL vulnerabilities
- Output results in SARIF format, upload to GitHub Security tab
- Do **not** fail the pipeline on scan results — surface as informational only (this is a portfolio project, failing on CVEs in base images is noisy)

---

## CD Pipeline — `deploy.yml`

**Trigger:** Push to `main` branch only (after CI passes, using `workflow_run` or `on: push` with branch filter)

**Pre-condition:** All CI jobs must be green (enforce via branch protection rules on `main`)

### Strategy: Deploy to a VPS / EC2 / Render

The deploy job should be written for **self-hosted SSH deployment** as the primary target (most portable and demonstrable). Document in README how to adapt for Render or Railway.

**Steps:**

1. Checkout code
2. Set up SSH key from `secrets.DEPLOY_SSH_KEY`
3. Add target server to `known_hosts` using `secrets.DEPLOY_HOST`
4. SSH into server and run a deploy script:
   - `docker pull ghcr.io/<owner>/<repo>/backend:latest`
   - `docker pull ghcr.io/<owner>/<repo>/frontend:latest`
   - `docker compose -f docker-compose.prod.yml up -d --remove-orphans`
   - `docker image prune -f` (clean up old images)
5. Run a post-deploy health check — `curl --fail http://<server>/health || exit 1`
6. On failure: notify via GitHub Actions job summary with clear error message

**Required GitHub Secrets:**

```
DEPLOY_SSH_KEY       ← private key of deploy user on target server
DEPLOY_HOST          ← IP or hostname of target server
DEPLOY_USER          ← SSH username (e.g., deploy)
GHCR_TOKEN           ← PAT or use GITHUB_TOKEN where possible
```

---

## Testing Requirements

### Backend Tests (Jest + Supertest)

- Use an **in-memory SQLite database** for tests (`:memory:` path) so tests never touch the real DB file
- `beforeEach` runs the migration to set up a fresh schema
- `afterEach` clears all rows
- Tests cover:
  - `GET /health` returns 200 with correct shape
  - `GET /tasks` returns empty array on fresh DB
  - `POST /tasks` with valid body returns 201 and the created task
  - `POST /tasks` with missing title returns 400
  - `PUT /tasks/:id` toggles completed field
  - `PUT /tasks/9999` returns 404
  - `DELETE /tasks/:id` returns 204
  - `DELETE /tasks/9999` returns 404

### ESLint Config

- Use `eslint:recommended` + `plugin:react/recommended` for frontend
- Use `eslint:recommended` for backend
- Enforce: no unused variables, no `console.log` in production code (warn level), consistent semicolons, single quotes

---

## Makefile — Developer Experience

Provide a `Makefile` at the root with these targets:

```
make up           → docker compose up --build -d
make down         → docker compose down
make logs         → docker compose logs -f
make test         → cd backend && npm test
make lint         → lint both frontend and backend
make shell-be     → docker compose exec backend sh
make shell-fe     → docker compose exec frontend sh
make clean        → docker compose down -v --remove-orphans (destroys DB volume too)
make prod-up      → docker compose -f docker-compose.prod.yml up -d
make rebuild-be   → docker compose up -d --build backend (rebuild only backend)
make rebuild-fe   → docker compose up -d --build frontend
```

---

## README Requirements

The README must read like **professional documentation**, not a tutorial. Include:

1. **Project badge row** — CI status badge from GitHub Actions, Docker image size badge, license badge
2. **Architecture diagram** — ASCII or embedded image showing frontend → backend → SQLite relationship, with Docker network overlay
3. **Prerequisites** — Node 20+, Docker Desktop, Make (optional)
4. **Quick Start** — clone, copy `.env.example` to `.env`, `make up`, open browser. Should be 4 commands maximum
5. **Environment Variables** — table with variable name, description, default, required/optional
6. **API Reference** — table with method, path, request body, response, status codes
7. **CI/CD Pipeline** — describe what runs, when, and why each step exists
8. **Deployment Guide** — step-by-step for SSH deploy target; brief notes on adapting for Render/Railway
9. **Rollback Procedure** — how to roll back to a previous image tag using `docker pull` + `docker compose up`
10. **Project Structure** — annotated directory tree
11. **Contributing** — branch naming conventions, commit message format (conventional commits), PR checklist

---

## Non-Negotiables (Quality Gates)

These things must be true of the finished project — they will be the first things a technical reviewer checks:

1. `docker compose up --build` works from a clean clone with only a `.env` file added
2. All backend tests pass with `npm test`
3. ESLint passes on both frontend and backend with zero errors
4. `GET /health` returns 200 inside the running container
5. The CI pipeline runs end-to-end on GitHub without manual steps
6. No secrets, API keys, or passwords are committed to the repository
7. `.gitignore` excludes: `node_modules/`, `.env`, `*.db`, `dist/`, Docker build artifacts
8. The SQLite database file is **never** inside the container image — only in a named volume
9. Images use multi-stage builds — final images contain no devDependencies or build tools
10. The deploy workflow only triggers on `main` — never on feature branches