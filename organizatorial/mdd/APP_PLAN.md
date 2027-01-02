# Pocket Doc application map and implementation plan

This map uses `docs/main` at `ba7bb7d`, frontend `develop` at `0a0de57`, backend
`develop` at `5291516`, AI `develop` at `93f19ec`, CI `main` at `2503da0`, and the local
[Iteration 12c changes](iteration12c.md). It also uses the admin design
notes on `origin/docs/mdd-iteration12c-admin-console`.

Local verification of the follow-on passed 239 backend tests, including the first-admin invitation
and Mailpit SMTP tests, and 153 frontend unit and 87 integration tests. The production frontend
build also passed. Admin setup and mail delivery still need verification in the deployment
environment.

## How the app fits together

```mermaid
flowchart LR
    Hanko[Hanko sign-in] --> Web[React Pocket Doc]
    Web --> Patient[Patient assessment and reports]
    Web --> Doctor[Doctor workspace]
    Web --> Admin[Admin console]
    Patient --> Spring[Spring Boot API]
    Admin --> Spring
    Doctor --> Spring
    Spring --> DB[(PostgreSQL)]
    Spring --> AI[FastAPI prediction service]
    Spring --> Mail[SMTP invitations and admin email]
```

| Workspace | What the app currently does | What remains |
| --- | --- | --- |
| Patient | Hanko sign-in, onboarding and consent, symptom assessment, adaptive questions, urgency screens, and report history with patient-controlled sharing and specialist notes. | [Appointments](iteration12d/README.md) implemented locally. Doctor invitations include a clinic. Email notices remain. |
| Doctor | Accept an invitation with a licence number, see verification status, and use the assessment inbox to open assigned reports and submit clinical notes. | [Schedule](iteration12d/README.md) implemented locally. Verify rollout with the patient calendar. |
| Admin | Overview, invitations, doctor verification, user search, account status and access audit. | Verify SMTP and first-admin bootstrap in the target environment. The AI model page shows a placeholder. |

The React router defines the public, signed-in, consent and role gates. Spring Boot enforces API access, owns encrypted assessment snapshots and report state, and calls the synchronous FastAPI service. FastAPI parses symptoms, ranks conditions, calculates urgency, and adds follow-up questions and specialty data. The CI repo supplies reusable workflows for the app repos. See the [frontend route map](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/blob/develop/src/routing/appRouter.tsx), [backend contracts](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/main/resources/openapi), [prediction API](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/blob/develop/prediction_service/api.py), and [CI workflow guide](https://github.com/Disease-Prediction-ASET26/disease-prediction-ci/tree/main).

## MDD iteration map

| Iteration | Status in the reviewed branches | Scope |
| --- | --- | --- |
| 0 | Baseline | Requirements, UML/C4, and domain and pattern skeletons. |
| 1–2 | Implemented | Python symptom mapping and the Java assessment API. The HTTP prediction client supersedes the original stub path. |
| 3–4 | Implemented | React assessment form, API client, result and urgency routes. The frontend plan records the original design and the aggregate iteration document still labels these iterations planned. |
| 5–6 | Implemented | User and consent persistence, encrypted fields, Hanko identity, onboarding, role guards and access audit. The original roadmap named Keycloak. |
| 7 | Implemented | Encrypted assessments, stored follow-up state, owner-scoped list/detail and patient report pages. |
| 8–9 | Implemented | Prediction web API, trained classifier pipeline, probability calibration, explanations and specialty mapping. An anonymization helper exists. Its presence does not establish a production patient-data training pipeline. |
| 9b–9c | Implemented | Adaptive follow-up persists on the same assessment. The UI branches on urgency and suppresses predictions for emergencies. The send endpoint blocks emergency assessments. |
| 10 | Partial | Spring-to-FastAPI HTTP calls, timeouts and error mapping exist. The planned circuit breaker and shared prediction contract still need work. |
| 11 | Planned | Kafka topics and report delivery notifications. Admin invitation mail uses in-process Spring events. |
| 12a–12b | Implemented | Role workspaces, specialty routing and the doctor inbox API. |
| 12c | Implemented locally | Admin verification, patient send action, React doctor inbox and review, and patient-visible clinical notes. Deployment verification is open. |
| 12d | Implemented locally in part | Doctor slots, patient reservations, cancellations and the report shortcut. Notifications and rollout remain open. |
| 13 | Partial foundations | AI health and readiness endpoints and access audit exist. The roadmap still calls for application metrics, correlation IDs and distributed tracing. The DevOps docs describe Grafana infrastructure. |

Sources include the [MDD iteration record](MDD_ITERATIONS.md), [frontend plan](MDD_ITERATIONS_FE_PLAN.md), [original roadmap](roadmap.png), [health-data persistence](iteration7/README.md), [urgency design](iteration9c/README.md), [role workspaces](iteration12a/README.md), [specialty routing](iteration12b/README.md), and [DevOps overview](../../project/architecture.md).

## Remaining delivery order

1. **Verify admin rollout.** Walk through configured first-admin bootstrap, SMTP delivery, doctor invitation, licence verification and report assignment in the target environment. Check deactivation, report handoff and audit as part of the same journey. [Iteration 12c wiring](iteration12c.md) · [DevOps overview](../../project/architecture.md)
2. **Harden the service boundary and add operational visibility.** Complete Iteration 10 with a shared contract, bounded failure behavior and tests across Spring and FastAPI. Add Iteration 13 request correlation, metrics and tracing, then measure authenticated assessment and report flows during load and outages. The documented load probe mainly measured unauthenticated responses. [Original roadmap](roadmap.png) · [Non-functional test report](../testing/non-functional-tests.md)
3. **Build the remaining roadmap features.** For Iteration 11, start with report notification and define delivery and retry behavior before expanding to asynchronous prediction. Deliver appointments and the doctor's schedule together using the [reservation plan](iteration12d/README.md). Treat the admin model-status screen as a separate slice backed by AI model metadata. [Original roadmap](roadmap.png) · [Workspace pages](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/blob/develop/src/routing/routes/workspaces.tsx)
