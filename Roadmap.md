# Roadmap

## Phase 0 — Foundation
- [x] Fix dead-code bugs (schema drift in controllers/services)

## Phase 1 — Security & Compliance
- [x] Two-factor authentication (TOTP) with QR setup and recovery codes
- [x] Real email delivery (SMTP mailer)
- [x] Soft deletes + audit-compliant retest

## Phase 2 — Laboratory Operations
- [x] SPC control charts (X-bar/R, all 8 Nelson rules)
- [x] QC control module (Levey-Jennings, Westgard multi-rules)
- [x] Pagination across all list pages
- [x] Chain of custody tracking
- [x] Measurement uncertainty on results and COAs
- [ ] Final regression pass and UAT sign-off

## Planned

- Instrument calibration scheduling enhancements
- BI analytics with custom report builder
- Plugin SDK documentation
- SSO provider configuration guide
- Docker production hardening

See also the [[Commercial_LIMS_Gap_Analysis|Commercial LIMS Gap Analysis]] and [[UAT_Test_Script|UAT Test Script]] documents in the repository for detailed coverage tracking.
