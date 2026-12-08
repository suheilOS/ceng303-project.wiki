# Student Information System (CENG303)

A C++ command-line Student Information System backed by PostgreSQL, running in Docker containers orchestrated with Bash scripts.

- **Repository:** https://github.com/suheilOS/ceng303-project
- **Docker Hub:** https://hub.docker.com/r/suheilfbu/sis-project-app
- **Branch Strategy:** `main` (releases), `develop` (integration), `feature/*` (feature PRs with self-reviews)

---

## Weekly Progress Notes

### Week 1 — Setup & Skeletons
- Initialized repository with `main` and `develop` branches, `README.md`, `LICENSE`, `.gitignore`, and PR self-review template.
- Configured GitHub Projects board (`CENG303 Project`) and milestones (`Setup`, `Containers and scripts`, `App, tests and submission`).
- Set up the development environment (`g++`, `cmake`, `libpqxx`, `docker`, `shellcheck`).
- Added initial `scripts/start.sh` and `scripts/stop.sh` skeletons (PR #11).

### Week 2 — Docker Containers & Bash Orchestration
- Added `.env.example` and idempotent PostgreSQL setup in `scripts/start.sh` with private network `sis-network`, named volume `sis-pgdata`, and `pg_isready` readiness check (PR #12).
- Created `Dockerfile` (`ubuntu:24.04`), `CMakeLists.txt`, and minimal `src/main.cpp` verifying `libpqxx` connectivity over `sis-network`; pushed initial `suheilfbu/sis-project-app:latest` image to Docker Hub (PR #13).
- Completed idempotent `scripts/stop.sh` (preserving `sis-pgdata`) and added `scripts/status.sh` (PR #14).

### Week 3 — Application, Tests & Submission *(Upcoming)*
- Implement C++ CLI CRUD operations with `libpqxx` transactions, validation, and logging (#7).
- Add unit/integration tests and GitHub Actions CI (#8).
- Add `reset.sh`, `push.sh`, documentation (`INSTALL.md`, `MANUAL.md`), and `v1.0` release (#9).