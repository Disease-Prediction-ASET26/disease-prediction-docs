# Non-functional test results

This page records the non-functional tests run against the backend service
(`disease-prediction-be`) and their results. The tests measure how the running
system behaves under load and how it reacts to a database outage, and they
include the security scans of dependencies and container images, rather than
whether individual features are correct.

All runs used a local environment: the backend on `http://localhost:8080`,
backed by the Compose stack from the backend repository (PostgreSQL, Hanko, and
Mailpit). Every API route requires a Hanko session token, so an unauthenticated
request returns HTTP 401. That response still passes through the full Spring
Security and resource-server filter chain, so it is a valid way to exercise the
request pipeline. The tests treat 401 as the expected status and assert on
latency, throughput, and stability.

## Summary

| Test | Type | Result |
| --- | --- | --- |
| Health endpoint load and stress | Load / stress | Passed all thresholds |
| Database outage and restore | Recovery | Application survived and recovered |
| Dependency and image scans | Security | No known vulnerabilities |

## Load and stress test

The test drove traffic at `GET /actuator/health` with the k6 tool, ramping
virtual users to find the pipeline's behavior under sustained load and a spike.

- **Tool:** k6 (run from the official container image).
- **Target:** `GET /actuator/health` on the backend.
- **Profile:** ramp to 50 virtual users and hold for 1 minute, spike to 150 and
  hold for 1 minute, then ramp down. Total duration 3 minutes 30 seconds.

### Thresholds

| Threshold | Target | Actual |
| --- | --- | --- |
| 95th percentile latency | < 500 ms | 25.76 ms |
| 99th percentile latency | < 1000 ms | 38.41 ms |
| Expected (401) response rate | > 99% | 99.96% |

### Throughput and reliability

- 709,524 requests at about 3,379 requests per second.
- Latency: average 11.1 ms, median 9.2 ms, 90th percentile 20.6 ms, maximum
  139.6 ms.
- No 5xx server errors. The 0.04% of responses that were not 401 were
  connection-level blips during the 50-to-150 user spike, matching the small
  number of iterations interrupted at ramp-down.

The request pipeline stayed fast and stable through a threefold load spike with
no server errors.

## Recovery test

The test confirmed that the application survives a database outage and
reconnects on its own once the database returns, without a restart.

### Scenario

1. Confirm the application and PostgreSQL are both up (baseline).
2. Stop the PostgreSQL container to inject the fault.
3. Hold the outage for about 18 seconds while sampling the application.
4. Restart the PostgreSQL container and wait for it to report healthy.
5. Confirm the application keeps serving and the connection pool recovers.

### Timeline

| Phase | Application behavior | Database |
| --- | --- | --- |
| Baseline | Responding normally (HTTP 401) | Healthy |
| Fault injected | `docker stop` on PostgreSQL | Down |
| Database down | Stayed up and kept responding, no crash | Down |
| Pool reacts | Connection pool invalidates dead connections | Down |
| Database restored | `docker start`; healthy within about 8 seconds | Healthy |
| Recovery | Still serving; pool rebuilds connections automatically | Healthy |

### Findings

- The application process never crashed during the outage and kept serving
  requests throughout.
- The HikariCP connection pool detected the closed connections and discarded
  them, which is the expected self-healing behavior.
- After the database returned, the pool rebuilt its connections without an
  application restart.
- No fatal errors appeared in the application logs.

### Scope note

The probe endpoint (`/actuator/health`) is handled by the security filter
before any database access, so it proves that the process survived rather than
measuring request-level database behavior. Connection-pool recovery is confirmed
from the pool's own logs. A stronger version of this test would call an
authenticated, database-backed endpoint during the outage to measure
request-level failures and recovery; that requires a valid session token.

## Security scanning

These scans check dependencies and container images for known vulnerabilities
(CVEs). They mirror the checks the CI pipeline runs: OWASP Dependency-Check and
`pip-audit` for Python, `npm audit` for the frontend, and a Trivy image scan for
each container. The dependency scans run against manifests and need no running
service.

| Target | Tool | Result |
| --- | --- | --- |
| AI dependencies (`disease-prediction-ai`) | pip-audit | 0 vulnerabilities |
| Frontend dependencies (`disease-prediction-fe`) | npm audit | 0 vulnerabilities |
| Backend runtime image (`disease-prediction-be`) | Trivy | 0 HIGH / CRITICAL |
| Frontend runtime image (`disease-prediction-fe`) | Trivy | 0 HIGH / CRITICAL |

- **AI dependencies:** `pip-audit` against `requirements.txt` (83 resolved
  packages), checked against the PyPI advisory / OSV database. No known
  vulnerabilities.
- **Frontend dependencies:** `npm audit`. No known vulnerabilities at any
  severity.
- **Container images:** Trivy, HIGH and CRITICAL with fixed findings only (the
  same gate the CI container scan applies). The backend and frontend runtime
  images report 0 findings.
