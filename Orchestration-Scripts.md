# Orchestration Scripts

All container management is done with Bash scripts in `scripts/` (no `docker-compose.yml`). Every script uses `set -euo pipefail`, an `EXIT` trap via `scripts/common.sh`, and passes `shellcheck`.

- **`scripts/start.sh`**: Loads `.env`, creates `sis-network` and `sis-pgdata` if missing, starts `sis-postgres`, waits with `pg_isready`, builds the C++ image, and starts `sis-app`. Safe to run twice.
- **`scripts/stop.sh`**: Stops and removes `sis-app`, `sis-postgres`, and `sis-network` while keeping `sis-pgdata`. Safe to run twice.
- **`scripts/status.sh`**: Prints the status of both containers, the network, and the volume.
- **`scripts/reset.sh`**: Runs `stop.sh` and also deletes the `sis-pgdata` volume. Safe to run twice.
- **`scripts/push.sh`**: Builds and pushes `latest` and `v1.0` to Docker Hub.
