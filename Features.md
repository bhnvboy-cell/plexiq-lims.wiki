# Features

## Sample & Batch Management

- Full lifecycle tracking (login → testing → approval → COA)
- Multi-stage approval workflow (Analyst → Reviewer → Approver)
- Barcode/QR code generation and scanning
- Test result entry with specification limits and **measurement uncertainty** (value ± expanded uncertainty with coverage factor k and confidence interval)
- **Chain of custody** tracking (`/coc`) — sealed custody transfers, receipt acknowledgment, and a per-sample custody timeline

## Quality Management

- OOS (Out-of-Specification) investigations
- CAPA (Corrective and Preventive Actions)
- Deviation management with action tracking
- Analysis parameter management (spec limits, per-sample assignment, Analyst → Reviewer → Approver result workflow)
- **SPC control charts** (X-bar, R, Sigma) with Nelson out-of-control rules (all 8 rules, violations highlighted on chart)
- **QC control module** (`/qc`) — control lots, Levey-Jennings charts with ±1/2/3 SD bands, Westgard multi-rules (1₃ₛ, 2₂ₛ, R₄ₛ, 4₁ₛ, 10ₓ)
- Stability studies with multi-timepoint tracking

## Regulatory Compliance

- 21 CFR Part 11 electronic signatures & audit trail
- **Two-factor authentication** (TOTP) with per-user QR setup and recovery codes
- **Soft deletes** across all master records — historical data and audit trails are retained while records are hidden from active workflows
- GDPR data privacy & consent logging
- HIPAA compliance controls
- Data retention policies
- Comprehensive audit logging

## Integrations

- SAP HANA (OData + ODBC, bidirectional sync)
- Instrument file import (CSV, XML, text parsers) with column-to-parameter mapping and auto-fetch from watch folders
- REST API with token authentication & webhooks
- SSO provider support
- Email notifications with per-user preference settings

## Additional Modules

- Electronic Lab Notebook (ELN) with attachments
- Environmental monitoring with alerts
- Customer self-service portal
- Chemical inventory management
- Calibration scheduling & tracking
- Supplier qualification management
- Training management with course assignments
- BI analytics with custom report builder
- Billing & invoicing
- Multi-language i18n
- Plugin system
- Backup & Restore (SQL dumps with integrity verification)
