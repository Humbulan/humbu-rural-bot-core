# Humbu Rural Bot Core

A lightweight Python + Flask service for rural service delivery automation,
hardware telemetry, and municipal SaaS workflows — designed to run on both
standard Linux servers and low-resource Android Termux nodes.

> See [MILESTONES.md](MILESTONES.md) for the shipped-artifact record.

---

## What it does

`humbu-rural-bot-core` provides a single HTTP service that:

- Accepts rural service data (agricultural, livestock, crop, or device
  metrics) and returns structured processing results
  (`POST /api/v1/process_rural_data`)
- Reads from and issues commands to field hardware over serial
  (`GET /api/v1/hardware/read`, `POST /api/v1/hardware/command`)
- Exposes service health and simulator transaction aggregates
  (`GET /health`, `GET /revenue`)
- Ships a watchdog (`monitoring/api_watchdog.sh`) that restarts the service
  if it stops responding
- Produces an auditable proof-of-load report
  (`generate_audit.py` → `Audit_Proof_of_Load.txt`) from local telemetry
  and the sample transaction dataset

Everything runs on a single Flask process. There is no external database
dependency for the default profile — data is stored in `data/` as JSON and
CSV. MariaDB is an optional deployment path.

**Revenue-related endpoints describe a simulator, not realized income.**
`/revenue` responses include `"mode": "simulation"` and `*_simulated`
field suffixes so they cannot be misread as billing data.

---

## Quick start

### On Linux (standard server)

    git clone https://github.com/Humbulan/humbu-rural-bot-core.git
    cd humbu-rural-bot-core
    python3 -m venv .venv && source .venv/bin/activate
    pip install -r requirements.txt
    chmod +x start_humbu_system.sh && ./start_humbu_system.sh

### On Termux (Android / mobile)

    pkg install python
    git clone https://github.com/Humbulan/humbu-rural-bot-core.git
    cd humbu-rural-bot-core
    pip install -r requirements_light.txt
    chmod +x start_humbu_system.sh && ./start_humbu_system.sh

### Verify it's running

In a second terminal:

    curl -s localhost:5050/health

Expected output:

    {
      "api_uptime": "24/7",
      "hardware_connected": false,
      "status": "healthy",
      "timestamp": "2026-12-10T21:42:51.008698"
    }

`"hardware_connected": false` is expected on machines without a serial
device at `/dev/ttyUSB0`. The service runs in simulation mode.

### Run the system test suite

    python3 test_system.py

Expected: 3 of 4 checks pass. The hardware-read test fails without a
physical serial device attached — this is by design in simulation mode.

    ============================================================
    📊 TEST RESULTS
    ============================================================
    ✅ Passed: 3
    ❌ Failed: 1
    📈 Success Rate: 75.0%

### Generate the audit report

    python3 generate_audit.py && cat Audit_Proof_of_Load.txt

Expected: a proof-of-load report derived from local telemetry and the
sample transaction dataset in `data/sample/`.

---

## API surface

The Flask service listens on **port 5050** by default. Override with the
`PORT` environment variable.

| Method | Route | Purpose |
|--------|-------|---------|
| GET | `/` | Service info and simulator status |
| GET | `/health` | Liveness check |
| GET | `/revenue` | Simulator transaction aggregates |
| POST | `/api/v1/process_rural_data` | Process a rural service data payload |
| GET | `/api/v1/hardware/read` | Read current state from serial hardware |
| POST | `/api/v1/hardware/command` | Send a command to serial hardware |
| GET | `/docs` | Human-readable API reference |

`/api/v1/*` endpoints require an `X-API-Key` header. Development keys ship
in `GOVERNMENT_CLIENTS` (in `api/government_saas.py`) as fallbacks; set the
environment variables `APEX_API_KEY`, `LEDA_API_KEY`, `GOVERNMENT_API_KEY`
to override them in any deployment.

---

## Repository structure

    humbu-rural-bot-core/
    ├── api/government_saas.py       # Flask application and all routes
    ├── config/
    │   ├── settings.yaml            # Server profile configuration
    │   └── termux_config.yaml       # Termux-optimized profile
    ├── data/
    │   ├── sample/                  # Synthetic sample data (transactions)
    │   └── logs/                    # Runtime logs (gitignored)
    ├── hardware/
    │   ├── serial_interface.py      # Serial device I/O
    │   └── simulator.py             # Hardware simulator for testing
    ├── monitoring/api_watchdog.sh   # Restarts the service if it stops responding
    ├── scripts/                     # Device detection, orchestration, reporting
    ├── generate_audit.py            # Produces Audit_Proof_of_Load.txt
    ├── Audit_Proof_of_Load.txt      # Latest audit output
    ├── start_humbu_system.sh        # Primary entrypoint (Linux + Termux)
    ├── test_system.py               # End-to-end sanity checks
    ├── requirements.txt             # Full Linux/server profile
    └── requirements_light.txt       # Minimal Termux/mobile profile

---

## Demo

A short screen-capture demo is in active production — see
[`MILESTONES.md`](MILESTONES.md), item "Demo media". Until it ships,
`/docs` and the `curl localhost:5050/health` above are the fastest way to
see the system working.

---

## Roadmap

Active development tracked in [`MILESTONES.md`](MILESTONES.md). Current
focus:

- OpenTelemetry trace instrumentation across request lifecycle
- Prometheus `/metrics` endpoint (internal-network gated)
- Append-only, hash-chained audit log with `/admin/audit/export`
- `docker-compose.yml` + `Dockerfile` for one-command deployment
- Lazy hardware import so Flask starts without `pyserial`

---

## Security

Report vulnerabilities privately — see [`SECURITY.md`](SECURITY.md).

## License

Proprietary. See [`LICENSE`](LICENSE) — no license is granted for external
use without prior written permission.
