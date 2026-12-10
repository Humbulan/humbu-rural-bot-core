# Security Policy

Humbu Wandeme Trading Enterprise (Pty) Ltd takes the security of
`humbu-rural-bot-core` seriously. Report vulnerabilities privately — do not
open a public issue.

## Reporting

Email: getfriendhumbulani30@gmail.com

Please include:
- Affected component and commit hash
- Steps to reproduce (or PoC)
- Impact assessment
- Suggested remediation

## Response targets

- Acknowledgement: 3 business days
- Initial triage: 7 business days
- Fix/mitigation: 30 days (High/Critical), 90 days (Medium/Low)
- Coordinated disclosure: after fix or 90 days, whichever later

## Scope

In scope:
- Code in this repository (`api/`, `hardware/`, `scripts/`, `monitoring/`,
  `start_humbu_system.sh`, `generate_audit.py`, `test_system.py`)
- Flask API routes: `/`, `/health`, `/revenue`, `/api/v1/process_rural_data`,
  `/api/v1/hardware/read`, `/api/v1/hardware/command`, `/docs`

Out of scope:
- Third-party dependency issues (report upstream; we will track and patch)
- Resource-exhaustion DoS on public unauthenticated endpoints (rate-limiting
  is on the roadmap)
- `scripts/revenue_*.py` and `scripts/victory_*.py` — demonstration utilities,
  no real data processing

## Safe harbour

We will not pursue legal action against researchers who act in good faith,
do not access/modify/exfiltrate data beyond what is needed to demonstrate the
issue, do not publicly disclose before coordinated fix, and do not exploit
for personal or financial gain.

## Known limitations

- Flask API runs without authentication on `/health`, `/`, `/revenue`, `/docs`.
  `/api/v1/*` endpoints require an API key (see `config/settings.yaml`).
- No rate limiting, WAF, or ingress TLS in the app itself — provided by
  deployment environment.
- Observability instrumentation (traces, structured audit events) and scoped
  least-privilege tokens are in active development (Project 1). Audit-trail
  coverage today: `Audit_Proof_of_Load.txt` and `data/logs/`.

Updated as those limitations are addressed.
