# Database & Transactions

The `Database` class (`include/database.h`, `src/database.cpp`) uses `libpqxx` to talk to PostgreSQL:

- **Schema:** `ensure_schema()` creates the `students` table (`id`, `name`, `surname`, `dept`, `email`) if it does not already exist.
- **Transactions:** Every write (`add_student`, `update_student`, `delete_student`) runs inside a `pqxx::work` transaction and commits only if the query succeeds; reads use `pqxx::read_transaction`.
- **Parameterized Queries:** Queries use `exec_params` (`$1`, `$2`, ...) to safely pass user input.
- **Validation & Errors:** `src/validation.cpp` checks positive IDs, non-empty fields, and email format before hitting the database. Duplicate IDs or emails catch `pqxx::unique_violation` and print a clear error message.
