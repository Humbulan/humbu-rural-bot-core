# Milestones

Authoritative record of what has shipped in `humbu-rural-bot-core`. Engineering
history only — commercial status, financial figures, and pilot outcomes live
outside this repository, disclosed under NDA for institutional diligence.

> **Reading this file**
> - Entries describe *shipped* artifacts only. Work not in `main` is under
>   "In progress" or "Planned".
> - Dates are commit-accurate. Hashes included so reviewers can
>   `git show <hash>`.
> - Financial figures are never recorded here. Revenue, target, or projection
>   figures in early commits and scripts are *simulation*, not realized revenue.
>   See "Historical note" below.
> - This file is not a delivery commitment for planned work.

---

## Shipped

### 2026-11 — Documentation refresh
- **`c1bf4e3`** 2026-11-19 — README overview and feature summary.
- **`518e715`** 2026-11-27 — README quick start; Termux/Linux dual dependency
  paths; repository structure map.
- **Motivation:** external review as a first-time user flagged missing
  quick-start as the primary onboarding blocker.
- **Known gap:** the `518e715` subject references a "demo image" that was not
  added in that commit. Demo media is a Project 1 deliverable.

### 2026-11 — Repository hygiene
- **`1914dc1`** — add `.gitignore`; untrack build artifacts and application logs.
- **`3b47508`** — expand `.gitignore` (simulator state, env files); untrack
  `data/{revenue_database,milestones,milestones_history}.json` (regenerable);
  move `data/transactions.csv` -> `data/sample/transactions.sample.csv`
  (documented as synthetic); add `data/logs/.gitkeep`.

### 2025-12-19 — Initial build sprint (~2h 21m)
The current architecture and implementation were completed in a single evening
sprint on 19 December 2025.

- **`9218dd4`** 19:51 — Initial commit. Flask API (`api/government_saas.py`,
  port 8083, 7 routes); config profiles (`config/`); hardware interface +
  simulator (`hardware/`); watchdog (`monitoring/api_watchdog.sh`); audit
  generator (`generate_audit.py` -> `Audit_Proof_of_Load.txt`); system test
  (`test_system.py`); orchestration (`start_humbu_system.sh`); dual dependency
  profiles.
- **`f348ab5`** 20:02 — Termux optimization; mobile control script.
- **`0fba203`** 20:18 — System enhancements: detect_hardware,
  optimize_performance, setup_rural_bot.
- **`b889a51`** 22:12 — Milestone/simulation tooling: `scripts/revenue_*.py`,
  `scripts/milestone_celebrator.py`, `scripts/victory_celebration.py`; simulated
  state files.

**Not claimed:** revenue, customer count, deployed sites, or pilot contracts.
The `revenue_*` and `victory_*` scripts simulate milestone attainment against
internal targets; they are not financial-recording systems.

### 2025-12 to 2026-11 — Dormancy
No commits for ~11 months. Repository public and unchanged. Documentation work
resumed 2026-11.

---

## In progress

### Project 1 — Observability & Developer-Onboarding Overhaul
Target window: 4 weeks, ~6-8 h/week.

- [ ] OpenTelemetry trace instrumentation across Flask request lifecycle and
      downstream hardware/payment calls. Framework: Flask retained for v0.1;
      FastAPI migration deferred to Phase 2.
- [ ] Prometheus `/metrics` endpoint, internal-network gated.
- [ ] Least-privilege token scoping for bot core only; migration path
      documented for sibling services.
- [ ] Append-only, hash-chained audit log with `/admin/audit/export`
      (JSONL + CSV) and `/admin/audit/verify`.
- [ ] `docker-compose.yml` + `Dockerfile` (target: Flask on 8083).
- [ ] Demo media (10s MP4 or Termux screen recording) — closes the `518e715`
      gap.
- [x] `.env.example` + venv step in quick start.
- [ ] Lazy hardware import: `api/government_saas.py` line 21 imports
      `hardware.serial_interface` at module level; Flask fails to start
      without `pyserial` installed even when `simulation: true`
- [ ] Add `pyserial` to `requirements.txt` and `requirements_light.txt`
      (currently missing; Flask cannot start on clean install)
- [ ] Centralise port: `8083` was hard-coded in ~40 places across 30
      files before this session; replaced with `5050` via repo-wide sed,
      but real fix is `HUMBU_API_BASE` env var read everywhere
- [ ] `test_system.py`: hardware test should SKIP cleanly without
      `/dev/ttyUSB0` instead of FAIL
- [ ] `scripts/revenue_*.py` and `scripts/victory_*.py` still contain
      fabricated revenue/contract strings; rename to `*_simulator.py`
      or delete

---

## Planned

Ordered by dependency. Not a delivery commitment.

- **Week 1:** README rewrite (correct port `:8083`, framework, expected
  outputs, demo placeholder); `.env.example`; `docker-compose.yml` +
  `Dockerfile`.
- **Week 2-3:** OpenTelemetry + Prometheus instrumentation (Flask); token
  scoping for bot core only.
- **Week 3-4:** audit export endpoint + hash chain;
  `docs/evidence/observability/`.
- **Week 4:** `v0.1-observability` tag.

---

## Released versions

- No tagged releases yet. First tag planned: `v0.1-observability` at the close
  of Project 1.

---

## Historical note (early commit messages)

Two early commits — `9218dd4` and `b889a51` — contain financial figures
("47,575/month", "257460") in their subjects. These figures refer to *internal
simulation targets* used by `scripts/revenue_*.py` and
`scripts/victory_*.py`; they do not represent realized revenue, signed
contracts, or deployed customers. History is not rewritten. This file is the
authoritative engineering record going forward.

Commit messages from 2026-11 onward describe only the engineering change shipped.

---

## Conventions

- Commit subjects describe the engineering change. Commercial and financial
  framing belongs in `docs/business/` (NDA-gated), not commit subjects.
- This file is updated in the same commit that ships the corresponding work.
- Retrospective additions permitted for early history; flagged in the commit
  body.
- Financial claims are never recorded here.
