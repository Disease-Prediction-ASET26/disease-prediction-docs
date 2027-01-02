# Functional test results

This page records the functional (automated) test suites for the three
application services and the results of running them locally. Functional tests
check that individual units and features behave correctly: service logic, the
API, the machine-learning pipeline, and the frontend components and routing.

The runs used a local environment on Windows. The backend suite uses
Testcontainers, which starts a throwaway PostgreSQL container per run, so Docker
must be available. The AI suite runs with `pytest` in the service's virtual
environment. The frontend suite runs with Vitest, split into unit and
integration projects.

## Summary

| Service | Framework | Tests | Passed | Failed | Notes |
| --- | --- | --- | --- | --- | --- |
| Backend (`disease-prediction-be`) | JUnit + Testcontainers | 147 | 147 | 0 | All green |
| AI (`disease-prediction-ai`) | pytest | 189 | 189 | 0 | Excludes a Windows-only shell-script suite (see below) |
| Frontend unit (`disease-prediction-fe`) | Vitest | 141 | 141 | 0 | All green |
| Frontend integration (`disease-prediction-fe`) | Vitest | 62 | 62 | 0 | All green |

## Backend

- **Command:** `./mvnw test`
- **Result:** 19 test suites, 147 tests, 0 failures, 0 errors, 0 skipped.
- Testcontainers started a PostgreSQL 18 container, Flyway applied all four
  schema migrations, and the full suite passed, covering controllers, services,
  persistence, and the Hanko identity and access-guard integration tests.

## AI service

- **Command:** `pytest tests`
- **Result:** 189 tests passed across the parser, classifier, calibration,
  explanation, follow-up, knowledge, red-flags, specialty, anonymization,
  persistence, API, and training suites.
- **Excluded suite:** `test_publish_model_runtime.py` (5 tests) was not counted.
  Those tests invoke the `publish-model-runtime.sh` shell script through a
  subprocess, which cannot run on Windows without a bash interpreter, so they
  fail with a process-launch error rather than an assertion failure. They are
  environment-specific and are expected to pass on the Linux CI runners.

## Frontend

- **Commands:** `npm test` (unit) and `npm run test:integration`.
- **Unit result:** all 141 tests passed.
- **Integration result:** all 62 tests passed, covering the assessment page,
  authentication, navigation, and workspace routing flows.

### Test-environment fix

One unit test (`App.test.tsx > switches and remembers the chosen theme`) failed
on the first local run with `TypeError: Cannot read properties of undefined
(reading 'removeItem')`. The cause was the test environment, not the
application: Node 22 and later expose a native `globalThis.localStorage` that is
`undefined` unless Node is started with `--localstorage-file`, and it shadowed
the `localStorage` that jsdom provides. The application code already guards every
`localStorage` access in `try/catch`, so only the test tripped over it. The fix
adds an in-memory `localStorage` implementation to `src/test/setup.ts`, cleared
before each test; the suite is green afterward.

## Notes on reproducibility

- The frontend dependencies were reinstalled with `npm ci` before the run,
  because the lockfile had changed; a stale `node_modules` otherwise caused
  import-resolution errors unrelated to the tests themselves.
- The backend run used `./mvnw test` (without `clean`) because the `target`
  directory was held open by an IDE language server; this does not affect the
  test outcomes.
