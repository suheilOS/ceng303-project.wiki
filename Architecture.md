# Architecture

The system runs as two separate Docker containers connected over a private bridge network:

1. **PostgreSQL Container (`sis-postgres`)**
   - Uses the official `postgres:latest` image.
   - Stores database files in a named Docker volume (`sis-pgdata`) so student records survive container restarts.

2. **C++ Application Container (`sis-app`)**
   - Built from `Dockerfile` on `ubuntu:24.04` with `g++`, `cmake`, and `libpqxx-dev`.
   - Compiles `sis` and keeps the container running so commands can be executed with `./sis` (which calls `docker exec`).

3. **Private Network (`sis-network`)**
   - Allows `sis-app` to reach PostgreSQL by its container name (`sis-postgres`) using Docker's internal DNS.
