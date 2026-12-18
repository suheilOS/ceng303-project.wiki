# Troubleshooting

- **`Missing .env` error:** Copy `.env.example` to `.env` (`cp .env.example .env`) and re-run `./scripts/start.sh`.
- **Database connection error:** Run `./scripts/status.sh` to check that both `sis-postgres` and `sis-app` are running on `sis-network`.
- **Permission denied on `docker`:** Make sure your user is in the `docker` group (`sudo usermod -aG docker $USER`) and restart your shell.
- **Need a clean slate:** Run `./scripts/reset.sh` followed by `./scripts/start.sh`.
