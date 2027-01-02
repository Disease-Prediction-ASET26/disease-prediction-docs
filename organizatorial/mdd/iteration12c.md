# Iteration 12c — Doctor verification and report review

This follow-on connects the Iteration 12c invitation and verification flow to the specialty routing
and doctor inbox API from [Iteration 12b](iteration12b/README.md). It covers FR-P4 and FR-D1.
The [12c admin-console design](https://github.com/Disease-Prediction-ASET26/disease-prediction-docs/blob/1755090db312155f6b42ed13b1220d9e9fa9d8e7/mdd/iteration12c/README.md)
records how a doctor accepts an invitation, enters a licence number and waits for verification.

## Wire the three workspaces

| Workspace | UI action | API and effect |
| --- | --- | --- |
| Admin | Verify a doctor's licence on **Doctors** | `POST /api/admin/doctors/{userId}/verify` makes an active doctor eligible for new matching reports. |
| Patient | Open **My reports** and choose **Send to specialist** | `POST /api/assessments/{assessmentId}/report/send` checks ownership and active consent, then assigns an eligible draft to an active, verified doctor based on the top prediction's specialty. The response updates the report status in place. |
| Doctor | Open **Assessments** | `GET /api/doctor/reports` lists reports assigned to the signed-in doctor. The workspace shows **Waiting for verification** while the doctor's profile is unverified. |
| Doctor | Open a report and save clinical notes | `GET /api/doctor/reports/{reportId}` changes `SENT` to `OPENED`. `POST /api/doctor/reports/{reportId}/review` saves the notes and changes the report to `REVIEWED`. |
| Patient | Reopen the report in **My reports** | `GET /api/assessments/{assessmentId}` returns the report status, doctor specialty, review time and clinical notes to the owner. |

```mermaid
sequenceDiagram
    actor Admin
    actor Patient
    actor Doctor
    participant API as Spring Boot API
    Admin->>API: Verify the doctor's licence
    Patient->>API: Complete assessment
    API-->>Patient: Assessment has a DRAFT report
    Patient->>API: Send to specialist
    API-->>Patient: SENT when a verified specialist matches
    Doctor->>API: Open assigned report
    API-->>Doctor: OPENED with symptoms and result
    Doctor->>API: Save clinical notes
    API-->>Doctor: REVIEWED
    Patient->>API: Reopen their assessment
    API-->>Patient: Specialist review and notes
```

An emergency or incomplete assessment cannot be sent. With no matching specialist, the report stays
`DRAFT` and the patient can retry. A repeated send of an already assigned report returns its current
status. Verification makes the doctor eligible when the patient sends a report. A draft can stay
in the patient's history until they take that action.

The backend scopes report detail and review to the assigned doctor. The patient reads the report
through their assessment ID, while the doctor uses the report ID. The admin console manages
eligibility without opening the patient's report or notes.

## Model-to-code trace

| Wiring | Implementation |
| --- | --- |
| Doctor verification | [Admin API](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/develop/src/main/resources/openapi/admin-api.yaml) and [Doctors page](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/blob/develop/src/routing/routes/admin/AdminDoctorsRoute.tsx) |
| Patient send and report assignment | [Assessment API](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/develop/src/main/resources/openapi/assessment-api.yaml), [assessment history service](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/develop/src/main/java/com/diseaseprediction/service/assessment/AssessmentHistoryService.java) and [routing service](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/develop/src/main/java/com/diseaseprediction/service/assessment/ReportRoutingService.java) |
| Doctor inbox and review | [Doctor API](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/develop/src/main/resources/openapi/doctor-api.yaml), [doctor inbox service](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/develop/src/main/java/com/diseaseprediction/service/doctor/DoctorInboxService.java), [doctor HTTP client](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/blob/develop/src/api/HttpDoctorApiClient.ts) and [React routes](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/blob/develop/src/routing/routes/DoctorReportsRoute.tsx) |
| Patient readback | [Assessment API](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/develop/src/main/resources/openapi/assessment-api.yaml) and [patient report detail](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/blob/develop/src/routing/routes/ReportDetailRoute.tsx) |

## Validation

The [backend inbox integration tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/develop/src/test/java/com/diseaseprediction/controller/DoctorInboxIntegrationTest.java)
cover a draft staying out of the inbox until the patient sends it, opening and reviewing the
assigned report, and reading the notes back as the patient. They also cover repeat sends, missing
specialists, emergency reports, foreign ownership and cross-doctor access.
The [admin integration tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/blob/develop/src/test/java/com/diseaseprediction/controller/AdminAccountsIntegrationTest.java)
verify that a doctor becomes eligible after licence verification.
The [frontend workspace integration test](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/blob/develop/src/routing/workspace.integration.test.tsx)
exercises sending, opening, reviewing and reading notes through the React routes with a mocked API.

Local verification passed 239 backend tests, 153 frontend unit tests, 87 frontend integration
tests and the production frontend build. Deployment verification is tracked separately in the
[app plan](APP_PLAN.md).
