# Requirements and implementation scope

These requirements retain the identifiers used by the lab models. A requirement states the intended
behavior. The implementation column describes the checked-in application; it does not certify
deployment or regulatory compliance.

## Actors and use cases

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

## Functional requirements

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

## Quality requirements

| ID    | Requirement                                                          | Implementation and limit                                                                                                                                                 |
| ----- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| NFR-1 | Protect personal and health data and support privacy obligations.    | Session and role checks, consent, ownership checks, encrypted fields, and access audit. These controls alone do not prove General Data Protection Regulation compliance. |
| NFR-2 | Remove identifying data before including health records in training. | An anonymization utility exists in the prediction repository. Current training uses an external dataset; no automatic production-data training path is documented.       |

## Related evidence

- [Application flows](../flows/) explain implemented interactions.
- [Repository map](../repositories/) links to contracts and implementation guides.
- [Lab models](../../organizatorial/) trace the requirements to modeling work.
