# Application flows

This page explains how the implemented features connect. Use the linked repositories for exact
request fields, configuration, and commands.

## Assessment and follow-up

```mermaid
sequenceDiagram
  actor Patient
  participant Web as React web app
  participant API as Spring Boot API
  participant DB as PostgreSQL
  participant Model as Prediction service
  Patient->>Web: Submit symptoms
  Web->>API: Assessment with Hanko session token
  API->>API: Check session, account, profile, and consent
  API->>Model: Predict from symptoms
  Model->>Model: Parse and check red flags
  alt Emergency detected
    Model-->>API: Emergency result
    API-->>Web: Emergency response
  else Prediction can continue
    Model-->>API: Result or follow-up question
    API->>DB: Save encrypted assessment and draft report
    API-->>Web: Stored assessment and response
    loop While another question is required
      Patient->>Web: Answer question
      Web->>API: Assessment ID and answer
      API->>Model: Stored symptom state and answer
      Model-->>API: Updated result or next question
      API->>DB: Update assessment
      API-->>Web: Updated response
    end
  end
```

The backend owns the stored follow-up state. The prediction service processes each request without
owning a patient record. New assessments and answers need active consent. Patients can read their
own stored assessments after withdrawing consent. Access to another patient's assessment returns the
same not-found response as an unknown record.

The model service rejects text beyond its supported input window. The backend also applies request
limits. Follow-up stops when the configured conditions or round limit are reached. See the
[backend API guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/docs)
and
[prediction API guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/docs).

## Specialist report review

A completed assessment starts with a draft report. The patient chooses to send it. Routing selects
an active, verified doctor with a matching specialty. With no eligible match, the report remains a
draft.

```mermaid
stateDiagram-v2
  [*] --> DRAFT: Assessment saved
  DRAFT --> SENT: Patient sends to eligible specialist
  SENT --> OPENED: Assigned doctor opens
  SENT --> REVIEWED: Assigned doctor saves review
  OPENED --> REVIEWED: Assigned doctor saves review
  SENT --> SENT: Hand over to another doctor
  OPENED --> SENT: Hand over to another doctor
  SENT --> DRAFT: Return without an assignee
  OPENED --> DRAFT: Return without an assignee
```

The patient reads the specialist's notes through the saved assessment. Doctors can open and review
only assigned reports. Administrators control eligibility; the admin console does not provide
general access to clinical notes. Runtime monitors check report and follow-up transitions. The
[monitoring lab report](../../organizatorial/mop/) explains these checks.

## Appointment booking

1. A verified doctor publishes individual times or a day's slots.
2. A patient searches a month of availability, optionally filtered by specialty and selected dates.
3. The patient confirms one slot. The backend checks access and consent and applies database rules
   to prevent two bookings for the same slot.
4. Both workspaces show the appointment after refresh. A participant can cancel before the visit
   under the backend's rules.

Patient cancellation can reopen a future slot. Doctor cancellation closes it. A withdrawn slot needs
explicit intent to reopen. Retry handling preserves the booking request identity when a response is
lost.

Booking a visit does not send an assessment report. Sharing a report does not book a visit. The
[appointment lab record](../../organizatorial/mdd/iteration12d/) contains the model, interface
evidence, and known verification limits.
