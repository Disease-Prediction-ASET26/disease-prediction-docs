# Non-functional test evidence

The existing lab report records a local backend load test and database-outage exercise. It does not
record a source revision, so these observations cannot be treated as measurements of the current
deployment. This page retains the useful results and states their scope.

## Recorded load exercise

| Item                           | Recorded value                            |
| ------------------------------ | ----------------------------------------- |
| Tool and target                | k6 against backend `GET /actuator/health` |
| Load                           | 50 virtual users, then a spike to 150     |
| Duration                       | 3 minutes 30 seconds                      |
| Requests                       | 709,524                                   |
| 95th / 99th percentile latency | 25.76 / 38.41 ms                          |
| Expected 401 response rate     | 99.96%                                    |

The requests were unauthenticated. They exercised security rejection, not an authenticated
assessment, database request, or model prediction. The current configuration does not expose a
health actuator. Do not use this exercise as prediction throughput or present-day endpoint
documentation.

## Recorded database-outage exercise

The report records an approximately 18-second PostgreSQL outage. The backend process remained alive.
Connection-pool logs showed invalid connections being removed and new connections appearing after
the database restarted.

The request probe still received security rejections before database access. It did not measure
authenticated request failures or recovery time for a persisted operation.

## Security evidence

Dependency and image scans are time-specific checks against known advisories. Older zero-finding
counts have been removed as current-state claims. Current scan policies and exceptions are
maintained in the
[CI guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ci/tree/main/docs).
Deployment and monitoring checks belong to the
[GitOps operations guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-gitops/tree/main/docs/operations).
