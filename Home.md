# Student Information System (CENG303)

A C++ command-line Student Information System backed by PostgreSQL, running in two Docker containers managed with Bash scripts.

- **Repository:** https://github.com/suheilOS/ceng303-project
- **Docker Hub:** https://hub.docker.com/r/suheilfbu/sis-project-app
- **Release:** `v1.0`

---

## Weekly Progress Notes

### Week 1 — Setup & Skeletons
- Set up the repository with `main` and `develop` branches, `README.md`, `LICENSE`, `.gitignore`, and the PR self-review template.
- Configured the GitHub Projects board (`CENG303 Project`) and milestones.
- Added initial `scripts/start.sh` and `scripts/stop.sh` skeletons (PR #11).

### Week 2 — Docker Containers & Bash Orchestration
- Added `.env.example` and idempotent PostgreSQL setup in `scripts/start.sh` with private network `sis-network`, named volume `sis-pgdata`, and `pg_isready` check (PR #12).
- Created `Dockerfile` (`ubuntu:24.04`), `CMakeLists.txt`, and initial `src/main.cpp`; pushed the first `suheilfbu/sis-project-app:latest` image to Docker Hub (PR #13).
- Completed idempotent `scripts/stop.sh` and added `scripts/status.sh` (PR #14).

### Week 3 — Application, Tests & Release (`v1.0`)
- Implemented full student CRUD (`add`, `list`, `update`, `delete`) using `libpqxx` transactions, input validation, and file logging (PR #15).
- Added 10 unit and integration tests with CTest and a green GitHub Actions CI workflow (PR #16).
- Added `scripts/reset.sh`, `scripts/push.sh`, `INSTALL.md`, and `MANUAL.md`, and tagged release `v1.0` (PR #17).
