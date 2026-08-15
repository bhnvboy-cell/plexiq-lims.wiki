# Troubleshooting

| Symptom | Cause & Fix |
|---------|-------------|
| `'php' is not recognized` | PHP is not on the PATH. Use the full path (`C:\xampp\php\php.exe`) or add `C:\xampp\php` to your system PATH. |
| `could not find driver` | PostgreSQL drivers disabled. Uncomment `extension=pdo_pgsql` and `extension=pgsql` in `php.ini` and restart the server. |
| `database "limsdb" does not exist` | Create the database and load `database/schema.sql`, `database/seed_data.sql`, then the migrations. |
| `undefined table` / `undefined column` errors | Re-run all files under `database/migrations/` — several modules depend on them (e.g. `011_notification_settings.sql` for `/notifications/settings`). |
| `relation "notification_settings" does not exist` | Run `database/migrations/011_notification_settings.sql`. Default rows are auto-created for each user on first visit to `/notifications/settings`. |
| 500 on a specific module | Check `storage/logs/lims-error.log` — it logs the exact failing query with a stack trace. |

## Console Commands

```bash
php bin/console queue:work --queue=webhooks --once
php bin/console queue:monitor
php bin/console cache:clear
php bin/console key:generate
php bin/console backup:run --type=manual
php bin/console instrument:scan
```

## Queue Worker

Webhooks and instrument imports are processed asynchronously through the `jobs` table:

```bash
php bin/worker.php                          # run forever
php bin/worker.php --once                   # process a single job
php bin/worker.php --queue=webhooks --stop-when-empty
```

Monitor via the CLI console: `php bin/console queue:monitor` (also lists pending/failed counts).
