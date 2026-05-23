\# Task Tracker — Phase Integration \& Rollback Guide



> Each phase is a \*\*stable checkpoint\*\*. Complete and verify a phase fully before moving to the next.

> If a phase fails or produces unexpected behavior, follow its Rollback section to return to the previous stable state.



\---



\## How to Use This Guide



\- Work through phases \*\*sequentially\*\* — each phase builds on the previous one

\- At the end of every phase there is a \*\*Verification Checklist\*\* — do not proceed until every item passes

\- Every phase has a \*\*Rollback\*\* section — if something breaks, follow it exactly

\- Use \*\*git tags\*\* to mark the end of each successful phase:

&#x20; ```

&#x20; git tag phase-1-complete

&#x20; git push origin phase-1-complete

&#x20; ```

&#x20; This gives you a permanent, named recovery point in git history.



\---



\## Phase Overview



```

Phase 1 → Backend API (Express + SQLite, local Node)

Phase 2 → Backend Tests (Jest + Supertest)

Phase 3 → Frontend (React + Vite, local dev server)

Phase 4 → Dockerize Backend

Phase 5 → Dockerize Frontend

Phase 6 → Docker Compose Orchestration

Phase 7 → CI Pipeline (GitHub Actions)

Phase 8 → CD Pipeline (Automated Deployment)

Phase 9 → Hardening (Security, Linting, Health Checks)

```



\---



\## Phase 1 — Backend API (Local Node, No Docker)



\*\*Goal:\*\* A working Express REST API with SQLite running directly on your machine (no containers yet).



\### What You Build



\- Initialize `backend/` as a Node.js project

\- Install: `express`, `better-sqlite3`, `cors`, `helmet`, `morgan`, `dotenv`

\- Set up SQLite connection that creates `tasks.db` on first run and runs the schema migration automatically

\- Implement all 5 routes: `GET /tasks`, `POST /tasks`, `PUT /tasks/:id`, `DELETE /tasks/:id`, `GET /health`

\- Separate `app.js` (Express setup) from `server.js` (the `app.listen` call) — this separation is critical for testability in Phase 2

\- Add a `.env.example` and load `.env` via dotenv



\### Verification Checklist



\- \[ ] `node server.js` starts without errors

\- \[ ] `GET http://localhost:3001/health` returns `{ "status": "ok" }`

\- \[ ] `POST /tasks` with `{ "title": "Buy milk" }` returns 201 and the created task object with an `id`

\- \[ ] `GET /tasks` returns an array containing the task you just created

\- \[ ] `PUT /tasks/1` toggles `completed` from `false` to `true`

\- \[ ] `DELETE /tasks/1` returns 204 and the task is gone from subsequent `GET /tasks`

\- \[ ] `POST /tasks` with no body returns 400 with an error message

\- \[ ] `tasks.db` file is created in your configured `DB\_PATH` location

\- \[ ] `.env` is listed in `.gitignore`



\### Rollback



Phase 1 is the baseline — there is nothing to roll back to. If the API is broken:

1\. Delete `backend/node\_modules/` and `backend/package-lock.json`

2\. Delete `backend/data/tasks.db` (the database file)

3\. `npm install` fresh

4\. Re-run and re-test



\*\*Git tag on success:\*\* `git tag phase-1-complete`



\---



\## Phase 2 — Backend Tests



\*\*Goal:\*\* A full test suite for the API using Jest and Supertest. Tests must be isolated and never touch the real database.



\### What You Build



\- Install devDependencies: `jest`, `supertest`

\- Configure `jest.config.js` to use the Node test environment

\- Modify `database.js` to accept a path override via environment variable (`TEST\_DB\_PATH=:memory:`)

\- Write test files in `backend/tests/`

\- `npm test` script in `package.json` that sets `NODE\_ENV=test` and `TEST\_DB\_PATH=:memory:`



\### Verification Checklist



\- \[ ] `npm test` runs without errors

\- \[ ] All test cases pass (see test list in PROJECT\_PROMPT.md)

\- \[ ] Test run output shows coverage summary

\- \[ ] Tests do \*\*not\*\* create or modify any `.db` file on disk

\- \[ ] `npm test` and `node server.js` can both be run independently without conflict

\- \[ ] A deliberately broken route (e.g., remove a required field check) causes a test to fail — confirming tests are actually validating behavior



\### Rollback



If tests fail after code changes:

1\. `git stash` your current changes

2\. `git checkout phase-1-complete -- backend/src/` to restore last known good source

3\. Investigate what changed in the stash before re-applying

4\. Tests themselves don't affect the running app — you can still use Phase 1 as a working baseline while fixing tests



\*\*Git tag on success:\*\* `git tag phase-2-complete`



\---



\## Phase 3 — Frontend (Local Vite Dev Server)



\*\*Goal:\*\* A working React UI that connects to the Phase 1/2 backend running locally.



\### What You Build



\- Initialize `frontend/` with Vite + React template

\- Install: `axios`, `tailwindcss`, `postcss`, `autoprefixer`

\- Create `.env.example` with `VITE\_API\_URL=http://localhost:3001`

\- Centralize all API calls in `src/api/tasks.js`

\- Build components: `TaskList`, `TaskItem`, `AddTaskForm`

\- Wire up all four operations: view, add, toggle, delete

\- Style with Tailwind — clean, professional appearance



\### Verification Checklist



\- \[ ] `npm run dev` starts the Vite dev server without errors

\- \[ ] Browser shows a task list (empty initially)

\- \[ ] Adding a task via the form shows it in the list immediately

\- \[ ] Clicking toggle changes the visual state of the task (strikethrough or color change)

\- \[ ] Clicking delete removes the task from the list

\- \[ ] Refreshing the page shows the same tasks (confirming data is from the backend, not local state)

\- \[ ] Browser console shows no CORS errors

\- \[ ] `npm run build` completes and produces a `dist/` folder

\- \[ ] `dist/` is in `.gitignore`



\### Rollback



If the frontend breaks:

1\. Backend (Phases 1–2) is completely unaffected — roll back frontend only

2\. `git checkout phase-2-complete -- frontend/src/` to restore last working source

3\. Or simply `git stash` and keep the backend running independently



\*\*Git tag on success:\*\* `git tag phase-3-complete`



\---



\## Phase 4 — Dockerize the Backend



\*\*Goal:\*\* The backend runs identically inside a Docker container. No behavior change — same API, same responses.



\### What You Build



\- Write `backend/Dockerfile` with two stages: `builder` and `runner`

\- `builder`: `node:20-alpine`, copy source, `npm ci`

\- `runner`: `node:20-alpine`, copy from builder, `npm ci --omit=dev`, `CMD \["node", "server.js"]`

\- Write `backend/.dockerignore`: exclude `node\_modules`, `.env`, `\*.db`, `tests/`

\- Expose port 3001

\- Add `HEALTHCHECK` instruction that hits `GET /health`



\### Verification Checklist



\- \[ ] `docker build -t task-tracker-backend ./backend` completes without errors

\- \[ ] `docker run -p 3001:3001 -e PORT=3001 -e DB\_PATH=/app/data/tasks.db task-tracker-backend` starts the server

\- \[ ] `GET http://localhost:3001/health` returns 200 from inside the container

\- \[ ] `docker inspect <container\_id> | grep Status` shows `healthy` after \~35 seconds

\- \[ ] `docker exec <id> sh -c "ls node\_modules | wc -l"` — only production deps present (no jest, supertest, etc.)

\- \[ ] Final image size is reasonable (aim for under 200MB — use `docker images` to check)

\- \[ ] Data is \*\*lost\*\* when the container is removed (expected at this phase — volumes come in Phase 6)



\### Rollback



If the Docker build breaks, the local Node backend from Phase 2 still works:

1\. Stop and remove the failed container: `docker rm -f <id>`

2\. Run `node backend/server.js` locally as a fallback

3\. Fix the Dockerfile, then `docker build` again

4\. Do not proceed to Phase 5 until this phase's checklist is fully green



\*\*Git tag on success:\*\* `git tag phase-4-complete`



\---



\## Phase 5 — Dockerize the Frontend



\*\*Goal:\*\* The frontend production build is served from a Docker container.



\### What You Build



\- Write `frontend/Dockerfile` with two stages: `builder` and `runner`

\- `builder`: copy source, `npm ci`, `npm run build` (outputs `dist/`)

\- `runner`: `node:20-alpine`, install `serve` globally, copy `dist/` from builder, `CMD \["serve", "-s", "dist", "-l", "80"]`

\- The `VITE\_API\_URL` must be passed as a `--build-arg` during `docker build` so Vite can embed it at build time

\- Write `frontend/.dockerignore`



\### Verification Checklist



\- \[ ] `docker build --build-arg VITE\_API\_URL=http://localhost:3001 -t task-tracker-frontend ./frontend` succeeds

\- \[ ] `docker run -p 8080:80 task-tracker-frontend` starts

\- \[ ] Visiting `http://localhost:8080` shows the React app

\- \[ ] The app connects to the backend container from Phase 4 and all operations work

\- \[ ] `dist/` and source files are not present in the runner stage — only the built output

\- \[ ] Frontend image size is reasonable (aim for under 200MB)



\### Rollback



If the frontend container breaks:

1\. Backend container from Phase 4 is unaffected

2\. Run `npm run dev` inside `frontend/` locally as a fallback (Vite dev server)

3\. Fix the Dockerfile issue, rebuild

4\. Frontend and backend containers at this point are not yet linked via a network — they communicate via exposed ports on localhost



\*\*Git tag on success:\*\* `git tag phase-5-complete`



\---



\## Phase 6 — Docker Compose Orchestration



\*\*Goal:\*\* Both containers managed by a single `docker-compose.yml`. Named volume for database persistence. Custom network. Health-check dependency.



\### What You Build



\- Write `docker-compose.yml` at the repo root

\- Define services: `frontend`, `backend`

\- Define named volume: `db\_data` mounted to `/app/data` in backend

\- Define custom bridge network: `task-tracker-net` (both services join it)

\- Backend environment variables via `env\_file: ./backend/.env`

\- Frontend build args for `VITE\_API\_URL`

\- `depends\_on: backend: condition: service\_healthy` on the frontend service

\- Backend `healthcheck` that hits `/health`

\- Port mappings: `8080:80` for frontend, `3001:3001` for backend

\- Write `Makefile` with `up`, `down`, `logs`, `clean`, `rebuild-be`, `rebuild-fe` targets

\- Write `docker-compose.prod.yml` that overrides images to use registry-pulled images with `latest` tags and sets `restart: always`



\### Verification Checklist



\- \[ ] `docker compose up --build` starts both containers in correct order (backend first)

\- \[ ] `docker compose ps` shows both services as `running` and backend as `healthy`

\- \[ ] Frontend at `http://localhost:8080` communicates with backend successfully (all CRUD operations)

\- \[ ] `docker compose down` followed by `docker compose up -d` (no rebuild) restores all previous tasks — data persisted in volume

\- \[ ] `docker volume ls` shows `task-tracker-cicd\_db\_data` (or similar prefixed name)

\- \[ ] `docker compose logs backend` shows Morgan HTTP access logs for requests made from the frontend

\- \[ ] `make up` works as a shortcut

\- \[ ] `make clean` destroys containers AND the volume (tasks are gone) — confirm this behavior is documented



\### Rollback



If Compose breaks but individual containers work:

1\. `docker compose down -v` to remove everything cleanly

2\. Run containers manually as in Phases 4 and 5 while fixing the compose file

3\. Common issues: network name conflicts, port already in use, `depends\_on` condition not met because healthcheck is misconfigured



To roll back to Phase 5 state:

```

git checkout phase-5-complete -- docker-compose.yml

docker compose down -v

docker compose up --build

```



\*\*Git tag on success:\*\* `git tag phase-6-complete`



\---



\## Phase 7 — CI Pipeline (GitHub Actions)



\*\*Goal:\*\* Every push to GitHub automatically lints, tests, builds, and pushes Docker images to GHCR.



\### What You Build



\- Create `.github/workflows/ci.yml`

\- Job 1: `lint-and-test-backend` — checkout, Node 20, `npm ci`, ESLint, Jest with coverage, upload coverage artifact

\- Job 2: `lint-frontend` — checkout, Node 20, `npm ci`, ESLint, `vite build`

\- Job 3: `build-docker-images` — needs jobs 1+2, Docker Buildx, GHCR login via `GITHUB\_TOKEN`, build + push both images tagged with `sha-${{ github.sha }}`, tag `latest` on `main` only

\- Job 4: `security-scan` — Trivy scan both images, upload SARIF to GitHub Security, non-blocking

\- Add `node\_modules` caching to jobs 1 and 2

\- Add CI status badge to `README.md`



\### Verification Checklist



\- \[ ] Push to a feature branch triggers the workflow

\- \[ ] All 4 jobs appear in the GitHub Actions tab

\- \[ ] Jobs 1 and 2 run in parallel; Job 3 waits for both

\- \[ ] A deliberate lint error (unused variable) causes Job 1 or 2 to fail

\- \[ ] A failing test causes Job 1 to fail and blocks Job 3

\- \[ ] On `main`: images appear in GitHub Container Registry (`ghcr.io/owner/repo/...`) with `latest` and `sha-...` tags

\- \[ ] On feature branches: images are built but only SHA-tagged (no `latest` overwrite)

\- \[ ] CI badge in README reflects current status

\- \[ ] Workflow run time is reasonable (target: under 5 minutes total)



\### Rollback



CI runs are non-destructive — they don't touch your local environment or deployed servers (no deploy is wired yet).



If the CI pipeline is broken:

1\. Your local environment (Phase 6) continues to work completely independently

2\. Revert the workflow file: `git checkout phase-6-complete -- .github/`

3\. Push the revert to re-establish a passing pipeline before making further changes

4\. Fix the workflow on a branch, confirm it passes, then merge



\*\*Git tag on success:\*\* `git tag phase-7-complete`



\---



\## Phase 8 — CD Pipeline (Automated Deployment)



\*\*Goal:\*\* A merge to `main` automatically deploys the latest images to a target server.



\### Prerequisites Before Starting This Phase



\- A server is provisioned (VPS, EC2, Render, Railway, etc.)

\- Docker and Docker Compose are installed on the server

\- A `deploy` user exists on the server with SSH access and Docker permissions

\- `docker-compose.prod.yml` from Phase 6 is on the server (or will be synced via the pipeline)

\- GitHub Secrets are configured: `DEPLOY\_SSH\_KEY`, `DEPLOY\_HOST`, `DEPLOY\_USER`



\### What You Build



\- Create `.github/workflows/deploy.yml`

\- Trigger: `push` to `main` only (or `workflow\_run` after CI succeeds)

\- Steps: checkout, configure SSH, add host to known\_hosts, SSH into server and run deploy script

\- Deploy script on server:

&#x20; 1. `docker pull ghcr.io/<owner>/<repo>/backend:latest`

&#x20; 2. `docker pull ghcr.io/<owner>/<repo>/frontend:latest`

&#x20; 3. `docker compose -f docker-compose.prod.yml up -d --remove-orphans`

&#x20; 4. `docker image prune -f`

\- Post-deploy health check step that curls `/health` and fails the job if it returns non-200

\- Failure notification via GitHub Actions job summary



\### Verification Checklist



\- \[ ] Pushing to `main` triggers `deploy.yml` (not feature branches)

\- \[ ] The deploy job only starts after `ci.yml` has completed successfully

\- \[ ] SSH connection to the server succeeds (check step logs)

\- \[ ] `docker ps` on the server shows both containers running after deploy

\- \[ ] Application is accessible at the server's public IP or domain

\- \[ ] Making a code change, pushing to `main`, and waiting shows the change live on the server within \~3 minutes

\- \[ ] A broken deploy (e.g., bad env var) causes the workflow to fail and the old containers continue running (zero-downtime on failure)

\- \[ ] Rollback procedure (below) is tested at least once



\### Rollback



\*\*Immediate rollback to previous version (without code changes):\*\*



1\. Find the previous SHA tag in GHCR (GitHub → Packages → your image → view tags)

2\. SSH into the server

3\. Edit `docker-compose.prod.yml` temporarily to reference the previous SHA tag:

&#x20;  ```yaml

&#x20;  image: ghcr.io/<owner>/<repo>/backend:sha-<previous-sha>

&#x20;  ```

4\. `docker compose -f docker-compose.prod.yml up -d`

5\. Verify the old version is running via health check



\*\*Rollback via git revert (cleaner, triggers full pipeline):\*\*



1\. `git revert HEAD` — creates a new commit that undoes the bad change

2\. `git push origin main` — triggers CI then CD automatically

3\. The reverted code gets built, tested, and deployed



\*\*Git tag on success:\*\* `git tag phase-8-complete`



\---



\## Phase 9 — Hardening



\*\*Goal:\*\* Production-grade finishing touches. Security, linting enforcement, documentation, and operational polish.



\### What You Build



\- \*\*ESLint\*\*: finalize config for both frontend and backend; ensure zero lint errors on `npm run lint`; add `lint` scripts to both `package.json` files

\- \*\*Helmet.js\*\*: confirm security headers are active; test with `curl -I http://localhost:3001/health` and verify headers like `X-Content-Type-Options`, `X-Frame-Options`

\- \*\*Input validation\*\*: backend validates `title` is a non-empty string, returns 400 otherwise

\- \*\*Error handling middleware\*\*: catch-all Express error handler that returns `{ error: "Internal server error" }` and logs to stderr (not stdout) — keeps Morgan logs clean

\- \*\*`.env.example` completeness\*\*: every variable used anywhere in the project is documented with a description and example value

\- \*\*README\*\*: finalize with all required sections from PROJECT\_PROMPT.md; add architecture diagram

\- \*\*Branch protection on `main`\*\*: require CI to pass before merge; require at least one approval (optional for solo projects)

\- \*\*Conventional commits\*\*: document commit message format (`feat:`, `fix:`, `chore:`, `docs:`, `ci:`) in CONTRIBUTING section of README

\- \*\*Final audit\*\*: run `docker compose down -v`, clone the repo fresh into a temp directory, add only `.env`, run `make up` — the entire stack must come up from zero



\### Verification Checklist



\- \[ ] `npm run lint` passes with zero errors in both frontend and backend

\- \[ ] Security headers present on backend responses

\- \[ ] `POST /tasks` with `{ "title": "" }` returns 400

\- \[ ] `POST /tasks` with no `title` field returns 400

\- \[ ] `.env.example` at root level documents all variables

\- \[ ] Fresh clone + `make up` works in under 5 minutes with no additional setup

\- \[ ] README renders correctly on GitHub (check headings, code blocks, badge images)

\- \[ ] All git phase tags are pushed to remote: `git push origin --tags`

\- \[ ] No `.env`, `\*.db`, `node\_modules/`, or `dist/` files are tracked in git (`git status` on a clean checkout shows nothing untracked that shouldn't be there)



\### Rollback



Phase 9 is additive only — it should not break anything that was working in Phase 8. If something breaks:

1\. Identify which hardening change caused the issue via `git log --oneline`

2\. `git revert <commit-hash>` for the specific change that broke things

3\. The pipeline will re-run and redeploy the reverted state automatically



\*\*Git tag on success:\*\* `git tag phase-9-complete \&\& git push origin --tags`



\---



\## Quick Reference — Phase Checklist Summary



| Phase | What It Adds | Stable Without Next Phase? | Rollback Complexity |

|-------|-------------|---------------------------|---------------------|

| 1 | Express API + SQLite | ✅ Yes | Low — delete DB and reinstall |

| 2 | Jest tests | ✅ Yes | Low — tests don't affect runtime |

| 3 | React frontend | ✅ Yes | Low — backend unaffected |

| 4 | Docker backend | ✅ Yes | Low — revert to local Node |

| 5 | Docker frontend | ✅ Yes | Low — revert to Vite dev server |

| 6 | Docker Compose | ✅ Yes | Medium — recreate volume |

| 7 | CI pipeline | ✅ Yes | Low — reverts CI file only |

| 8 | CD pipeline | ✅ Yes | Medium — manual SSH rollback |

| 9 | Hardening | ✅ Yes | Low — all additive changes |



\---



\## Emergency Recovery Cheat Sheet



```bash

\# Restore to any phase from git history

git checkout phase-N-complete



\# Nuclear local reset (destroys all containers, volumes, and images for this project)

docker compose down -v --remove-orphans

docker rmi task-tracker-backend task-tracker-frontend

docker volume prune



\# Rebuild everything from scratch

make clean \&\& make up



\# Check what's running

docker compose ps

docker compose logs --tail=50



\# Manual health check

curl -s http://localhost:3001/health | python3 -m json.tool



\# Inspect DB inside container

docker compose exec backend sh -c "sqlite3 /app/data/tasks.db '.tables'"

docker compose exec backend sh -c "sqlite3 /app/data/tasks.db 'SELECT \* FROM tasks;'"



\# Roll back production to a specific image SHA

ssh deploy@<server> "docker pull ghcr.io/<owner>/<repo>/backend:sha-<old-sha> \&\& \\

&#x20; docker compose -f docker-compose.prod.yml up -d"

```

