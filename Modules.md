# Modules

## SPC Control Charts (`/spc`)

Statistical Process Control charts for parameters. The detail page (`/spc/{id}`) shows the control chart with **all 8 Nelson out-of-control rules** applied. Violations are listed in an alert panel and the offending points are highlighted in red on the chart.

- **Rule 1** — one point beyond ±3σ
- **Rule 2** — 9 consecutive points on the same side of the center line
- **Rule 3** — 6 consecutive points steadily increasing or decreasing
- **Rule 4** — 14 consecutive points alternating up and down
- **Rule 5** — 2 of 3 consecutive points beyond ±2σ (same side)
- **Rule 6** — 4 of 5 consecutive points beyond ±1σ (same side)
- **Rule 7** — 15 consecutive points within ±1σ
- **Rule 8** — 8 consecutive points beyond ±1σ on either side

## QC Control Module (`/qc`)

Create control lots (with mean, SD, and expiry), record control results, and assess them against Westgard multi-rules:

- **1₃ₛ** — one result exceeding ±3 SD
- **2₂ₛ** — two consecutive results exceeding ±2 SD on the same side
- **R₄ₛ** — range across 4 consecutive results exceeding 4 SD
- **4₁ₛ** — four consecutive results exceeding ±1 SD on the same side
- **10ₓ** — ten consecutive results on the same side of the mean

The detail page (`/qc/{id}`) renders a **Levey-Jennings chart** with ±1/2/3 SD bands and a violations table. Record results via the modal on the detail page, selecting instrument, test, and parameter.

## Chain of Custody (`/coc`)

Track the physical chain of custody of samples:

- **Record transfer** from the sample page (`/samples/{id}`) — select transfer from/to, location, custody reason, condition note, optional seal (with seal number)
- **Receive** acknowledgment
- **Delete** transfers (Administrators only)
- Per-sample custody timeline on the sample page
- Dashboard stats card (open custody items)

## Measurement Uncertainty

Result entry captures:

- Uncertainty value
- Coverage factor **k**
- Confidence interval (e.g. 95%)
- Replicate count

The reported result is shown as `value ± uncertainty (k=...)` in review, final approval, and on the COA (both HTML and PDF output).

## Pagination

All large list pages paginate (20/50 rows per page) with prev/next controls and a record count:

- Users, audit login history
- Environmental readings and alerts
- Compliance privacy/consent logs
- Barcode scan logs
- Instrument calibrations, chemical inventory
- Training courses
- SAP sync logs
- Language translations

## Soft Deletes

Master records can be deleted without losing history. The record is flagged `deleted_at`, hidden from active workflows, but retained for audit and regulatory purposes. This is applied across COA documents, client dashboards, and related queries.
