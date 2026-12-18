# Testing & CI

## Test Suite
`tests/test_main.cpp` includes 10 tests registered with CMake `ctest`:
- **4 Unit Tests:** `valid_id`, `non_empty`, `valid_email`, `logger`
- **6 Integration Tests:** `db_schema`, `db_add_list`, `db_duplicate`, `db_update`, `db_delete`, `cli_exit_codes`

Run all tests inside the running container:
```bash
docker exec sis-app ctest --test-dir /app/build --output-on-failure
```

## GitHub Actions CI
`.github/workflows/ci.yml` runs on pushes and pull requests to `main` and `develop`. It runs inside `ubuntu:24.04` with a `postgres:latest` service container, lints all scripts with `shellcheck`, builds with CMake, and runs `ctest`.
