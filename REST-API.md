# REST API

Full API documentation is available at [`docs/api.md`](https://github.com/bhnvboy-cell/plexiq-lims/blob/main/docs/api.md) in the repository.

## Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /api/samples` | List samples |
| `POST /api/samples` | Create a sample |
| `GET /api/samples/{id}` | Get sample details |
| `GET /api/batches` | List batches |
| `GET /api/instruments` | List instruments |
| `POST /api/webhooks` | Register a webhook |

**Authentication:** Bearer token in the `Authorization` header.

## Webhooks

Webhooks are delivered **asynchronously** through the `jobs` table. Events include `sample.created` and sample status changes.

```bash
# Process queued webhook deliveries
php bin/worker.php --once
php bin/worker.php --queue=webhooks --stop-when-empty
```

Failed jobs are retried up to 3 times with exponential backoff. Manage tokens and webhooks at `/api-management/tokens` and `/api-management/webhooks`.

## Instrument Auto-Fetch

Uploading an instrument file enqueues an `ImportInstrumentFile` job (queue `imports`) instead of blocking the request:

```bash
php bin/worker.php --queue=imports --stop-when-empty
php bin/console instrument:scan
```

The worker parses the file, resolves each row to a sample by `sample_code`, converts the value, writes `sample_analysis_parameters` (spec validation + auto-OOS), and records the raw row in `instrument_results` with the `source_file` for dedupe/audit.
