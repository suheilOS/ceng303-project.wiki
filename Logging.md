# Logging

`Logger` (`include/logger.h`, `src/logger.cpp`) writes timestamped `[INFO]` and `[ERROR]` messages to `/app/logs/sis.log` inside `sis-app`.

To view the log file:
```bash
docker exec sis-app cat /app/logs/sis.log
```
