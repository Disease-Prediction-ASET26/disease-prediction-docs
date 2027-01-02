# Iteration 12d: appointments and doctor schedules

Let doctors publish times and patients book, read, and cancel appointments.

## Requirements

This slice relates to Appointment extension to UC1. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

Appointment services use account checks, locks, uniqueness constraints, and retry handling. The
frontend separates slot publication, availability search, and visits.

## Models

### Reservation lifecycle

[Editable model](reservation_lifecycle.mmd)

```mermaid
stateDiagram-v2
    [*] --> Open: Doctor publishes
    Open --> Withdrawn: Doctor withdraws or is deactivated
    Open --> Booked: Patient confirms
    Booked --> Open: Patient cancels before start
    Booked --> Withdrawn: Doctor cancels or is deactivated
    Open --> Expired: Start reached
    Booked --> Past: End reached
```

## Model-to-code mapping

| Area                     | Current source                                                                                                                                                               |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Main implementation      | [Appointments and doctor schedules](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/main/java/com/diseaseprediction/service/appointment) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/test)                                                                            |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/docs)                                                                    |

## Validation

Check batch publication, concurrent booking, cancellation, consent, closed slots, and lost
responses. Use the linked source and current CI results for the latest test status. Model diagrams
are not evidence that a deployment was verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).

## Interface evidence

The existing browser evidence was recorded on 31 December 2026 using fictional accounts and a local
token-signing stand-in. It did not verify real Hanko sign-in or a screen reader. It is not a new
verification run.

| View                 | Desktop                                                                     | Phone                                                                     |
| -------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Doctor preview       | ![Doctor preview at 1440 pixels](screenshots/doctor-preview-1440.png)       | ![Doctor preview at 360 pixels](screenshots/doctor-preview-360.png)       |
| Patient confirmation | ![Patient confirmation at 1440 pixels](screenshots/patient-review-1440.png) | ![Patient confirmation at 360 pixels](screenshots/patient-review-360.png) |

The [screenshots folder](screenshots/) also contains the tablet views.
