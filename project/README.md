# Project overview

Pocket Doc helps a patient describe symptoms, receive a ranked assessment, and share a report with a
specialist. Doctors review assigned reports and publish appointment availability. Administrators
manage invitations, verification, and account status.

## What the system does

1. Hanko signs the user in. The backend checks the session and the local account.
2. A patient completes a profile and gives consent before submitting symptoms.
3. The prediction service maps symptoms, checks red flags, and produces a result. It can ask
   follow-up questions before completing an assessment.
4. The backend saves the assessment and its draft report. The patient can send an eligible report to
   a verified specialist and later read the review.
5. A patient can search availability and book a doctor's slot. Booking and report sharing are
   separate actions.

## Boundaries and limits

- Results are project predictions, not a medical diagnosis or proof of clinical accuracy.
- Dataset scores and probability calibration do not establish clinical performance.
- Patient, doctor, and administrator views share one React application.
- The Java backend owns authorization and persistence. The Python service receives prediction inputs
  and does not own patient sessions or saved records.
- Some interface routes are placeholders. Requirements are not all shipped features; see
  [implementation scope](#implementation-scope).

## Repositories

Use each repository for commands and detailed guides. Application links use `develop`; other links
use `main`.

| Repository                                                                                   | Owns                                                                       | Practical guides                                                                                |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| [Frontend](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe)               | Patient, doctor, and administrator web views.                              | [Guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/tree/develop/docs)  |
| [Backend](https://github.com/Disease-Prediction-ASET26/disease-prediction-be)                | Application API, access rules, database changes, and local identity setup. | [Guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/docs)  |
| [Prediction service](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai)     | Symptom parsing, prediction, training, and model runtime images.           | [Guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/docs)  |
| [Local containers](https://github.com/Disease-Prediction-ASET26/disease-prediction-docker)   | Shared local Compose profiles and optional SonarQube.                      | [Guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-docker/tree/main/docs) |
| [Continuous integration](https://github.com/Disease-Prediction-ASET26/disease-prediction-ci) | Shared workflows, scan policies, release versions, and tool pins.          | [Guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ci/tree/main/docs)     |
| [Infrastructure](https://github.com/Disease-Prediction-ASET26/disease-prediction-infra)      | Oracle resources, Terraform, email resources, and resource limits.         | [Guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-infra/tree/main/docs)  |
| [GitOps](https://github.com/Disease-Prediction-ASET26/disease-prediction-gitops)             | Cluster bootstrap, workloads, routes, secrets, monitoring, and recovery.   | [Guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-gitops/tree/main/docs) |
| [Documentation](https://github.com/Disease-Prediction-ASET26/disease-prediction-docs)        | Project explanations and lab work.                                         | [Project](./) and [labs](../organizatorial/)                                                    |

## Implementation scope

The [original lab requirements](../organizatorial/requirements.md) state the intended behavior. The
scope below describes the checked-in application.

### Actors and use cases

- **Patient:** gives or withdraws consent, submits symptoms, reads assessments, shares a report, and
  books a visit.
- **Doctor:** receives assigned reports, writes clinical notes, and publishes slots.
- **Administrator:** invites users, verifies doctors, and manages account status.
- **Prediction service:** maps symptoms and returns predictions and red-flag results.

**UC1, symptom assessment and specialist routing:** a consenting patient submits symptoms, receives
an assessment, and can send an eligible report to a specialist. **UC2, emergency detection:** a
red-flag result interrupts the normal prediction view and displays the emergency path. **UC3, data
erasure:** account and medical-data deletion is a requirement. The current account-deactivation
feature is not an implemented erasure workflow.

### Functional requirements

| ID    | Requirement                                                   | Implementation scope                                                          |
| ----- | ------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| FR-P1 | Accept symptom text or a structured checklist.                | Frontend input and backend assessment contract.                               |
| FR-P2 | Return ranked conditions with probability scores.             | Python classifier and calibration support, returned through the backend.      |
| FR-P3 | Provide descriptions, explanations, and precautions.          | Prediction enrichment and result views; follow-up can refine an assessment.   |
| FR-P4 | Map conditions to medical specialties.                        | Specialty mapping and patient-triggered report routing to an eligible doctor. |
| FR-P5 | Detect emergency symptoms and stop normal triage.             | Red-flag rules, backend response, and emergency view.                         |
| FR-D1 | Give doctors a secure report inbox.                           | Assigned-report list, detail, and review.                                     |
| FR-G1 | Let patients grant and withdraw consent.                      | Stored consent and backend access checks.                                     |
| FR-G2 | Let patients erase their account and associated medical data. | No complete self-service erasure workflow in the current API.                 |

### Quality requirements

| ID    | Requirement                                                          | Implementation and limit                                                                                                                                                 |
| ----- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| NFR-1 | Protect personal and health data and support privacy obligations.    | Session and role checks, consent, ownership checks, encrypted fields, and access audit. These controls alone do not prove General Data Protection Regulation compliance. |
| NFR-2 | Remove identifying data before including health records in training. | An anonymization utility exists in the prediction repository. Current training uses an external dataset; no automatic production-data training path is documented.       |

## Read next

- [Architecture](architecture.md): components, clusters, access, and telemetry.
- [Application flows](flows.md): assessments, report review, and appointments.
- [Delivery](delivery.md): provisioning, builds, promotion, and deployment.
- [Lab records](../organizatorial/): the original reports, models, research, and team information.
