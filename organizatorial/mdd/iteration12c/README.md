# Iteration 12c: invitations, verification, and review

Connect administrator eligibility decisions with patient sharing and specialist review.

## Requirements

This slice relates to FR-P4, FR-D1. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

Invitation services create role profiles. Administrator verification enables eligible doctors.
Patients send reports and read the returned notes.

## Models

```mermaid
sequenceDiagram
  actor Admin
  actor Patient
  actor Doctor
  participant API as Backend
  Admin->>API: Verify doctor
  Patient->>API: Send completed report
  API-->>Doctor: Assigned report in inbox
  Doctor->>API: Open and review report
  Patient->>API: Read saved assessment
  API-->>Patient: Specialist notes
```

## Model-to-code mapping

| Area                     | Current source                                                                                                                                                       |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Main implementation      | [Invitations, verification, and review](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/main/java/com/diseaseprediction/service) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/test)                                                                    |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/docs)                                                            |

## Validation

Check invitation acceptance, verification, assigned review, patient readback, and role isolation.
Use the linked source and current CI results for the latest test status. Model diagrams are not
evidence that a deployment was verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).
