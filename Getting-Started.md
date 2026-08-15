# Getting Started

## Docker (Recommended)

```bash
docker compose up -d
```

Then visit `http://localhost:8080` and run the web installer.

## Manual (XAMPP / WAMP)

1. Clone the repo into your web root:
   ```bash
   git clone https://github.com/bhnvboy-cell/plexiq-lims.git
   cd plexiq-lims
   ```
2. Copy environment config and edit database credentials:
   ```bash
   copy .env.example .env
   ```
   Set `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` to match your PostgreSQL server.
3. Create the database (or `CREATE DATABASE limsdb;`) and load the schema + seed data:
   ```bash
   psql -U postgres -d limsdb -f database/schema.sql
   psql -U postgres -d limsdb -f database/seed_data.sql
   ```
4. Run migrations (in filename order):
   ```bash
   for %f in (database/migrations/*.sql) do psql -U postgres -d limsdb -f "%f"
   ```
5. Start the dev server (or double-click `serve.bat`):
   ```bash
   C:\xampp\php\php.exe -S 0.0.0.0:8080 -t public public/router.php
   ```
   Use `0.0.0.0` instead of `localhost` to access the app from phones/tablets on the same network.
6. Open **http://localhost:8080** and log in.

## Migrations

Migration files in `database/migrations/` must all be applied, or the affected pages will fail:

| Migration | Purpose |
|-----------|---------|
| `011_notification_settings.sql` | `notification_settings` table (Notifications module) |
| `012_scalability.sql` | `jobs` / `sessions` tables + performance indexes |
| `013_backup.sql` | `backup_settings` / `backup_runs` tables |
| `014_analysis_parameters.sql` | analysis parameter master, sample/batch assignments, instrument column mapping |
| `015_foundation_security.sql` | TOTP 2FA columns, audit/retention security rows |
| `016_coa_template_columns.sql` | COA template layout fields (page size, watermark, QR toggle) |

## Mobile / Tablet Access

1. Start the server bound to all interfaces: `php -S 0.0.0.0:8080 -t public`
2. Allow port 8080 through Windows Firewall (run as Administrator):
   ```bash
   New-NetFirewallRule -DisplayName "PlexiQ LIMS 8080" -Direction Inbound -Protocol TCP -LocalPort 8080 -Action Allow
   ```
3. On the device (same Wi-Fi), open `http://<PC-LAN-IP>:8080` (find it with `ipconfig`).

## Installers

Pre-built installers for Windows are available under `client-installer/` and `server-installer/`.
