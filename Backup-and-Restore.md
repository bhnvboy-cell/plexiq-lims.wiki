# Backup & Restore

Backups are plain SQL dumps (`pg_dump -Fp --clean --if-exists --no-owner`) stored in `storage/backups/`, each with a `.meta.json` sidecar (sha256 checksum, size, type, app version) used to detect tampering.

## Web UI

Administrators: **Administration → Backup & Restore** (`/backups`). Create, download, restore (type `RESTORE` to confirm — this **overwrites the database**), delete, and set retention / binary paths.

## CLI

```bash
# Create a manual backup
php bin/console backup:run --type=manual

# List backups
php bin/console backup:list

# Restore (destructive!)
php bin/console backup:restore <file.sql>

# Prune old backups (apply retention)
php bin/console backup:prune
```

## Scheduled Backups

Add a cron job (Linux) or Scheduled Task (Windows):

```bash
0 2 * * * cd /path/to/plexiq && /usr/bin/php bin/console backup:run --type=scheduled
```

## Configuration

`.env` or the Backup Settings UI:

| Variable | Description |
|----------|-------------|
| `BACKUP_RETENTION` | Number of backups to keep (default `10`, min `1`) |
| `PG_DUMP_PATH` | Path to `pg_dump.exe` (auto-detected if empty) |
| `PSQL_PATH` | Path to `psql.exe` (auto-detected if empty) |

Restore replays the dump with `psql -v ON_ERROR_STOP=1`, so any SQL error aborts the restore. Every operation is written to the audit trail.
