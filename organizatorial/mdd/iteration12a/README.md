# Iteration 12a: role workspaces

Provide patient, doctor, and administrator navigation in one web application.

## Requirements

This slice relates to FR-D1, FR-G1. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

The app shell uses role guards and shared navigation. Patient report history reads stored
assessments.

## Models

### App shell class

[Editable model](app_shell_class.mmd)

```mermaid
classDiagram
    namespace Shell {
        class RootLayout {
            +sidebar (NAVIGATION[role])
            +header (name, role)
            +mobile menu
            +Outlet
        }
        class NAVIGATION {
            +PATIENT NavItem[]
            +DOCTOR NavItem[]
            +ADMIN NavItem[]
        }
        class RequireRole {
            +roles Role[]
        }
    }
    namespace Patient_workspace {
        class HomePage {
            +Landing (anonymous)
            +PatientDashboard
        }
        class ReportsRoute {
            +search, status filter
        }
        class ReportDetailRoute
        class AssessmentRoute
        class AccountRoute
        class AppointmentsRoute {
            <<empty state>>
        }
    }
    namespace Doctor_and_admin_workspaces {
        class DoctorDashboard {
            <<empty state>>
        }
        class DoctorProfileRoute {
            +name, email from /api/me
        }
        class AdminDashboard {
            <<empty state>>
        }
    }
    namespace Data {
        class useAssessmentList
        class useAssessmentDetail
        class AssessmentApiClient {
            +submitAssessment()
            +submitFollowUp(assessmentId, answer)
            +listAssessments()
            +getAssessment(id)
        }
        class useProfile {
            +profile.role
        }
    }

    RootLayout --> NAVIGATION : items for profile.role
    RootLayout --> useProfile
    RequireRole --> useProfile
    HomePage --> useAssessmentList : recent assessments
    ReportsRoute --> useAssessmentList
    ReportDetailRoute --> useAssessmentDetail
    useAssessmentList --> AssessmentApiClient : GET /api/assessments
    useAssessmentDetail --> AssessmentApiClient : GET /api/assessments/{id}
    AssessmentRoute --> AssessmentApiClient : POST, follow-up with assessmentId
```

### Baseline vs refined

[Editable model](baseline_vs_refined.mmd)

```mermaid
flowchart TB
    subgraph BEFORE["Baseline (after Iterations 7 and 9c)"]
        direction TB
        B1["Top navigation bar, one set of links for everyone"]
        B2["The backend stores assessments (Iteration 7),<br/>but no page shows them"]:::problem
        B3["Each follow-up answer is stored as a new assessment<br/>(the client does not send assessmentId)"]:::problem
        B4["No place for the doctor and admin roles in the UI"]:::problem
    end
    subgraph AFTER["Refined (Iteration 12a, Pocket Doc design)"]
        direction TB
        A1["App shell: sidebar per role from /api/me,<br/>header with the signed-in user, mobile menu"]
        A2["Patient: overview, My reports and report detail<br/>from GET /api/assessments"]
        A3["Follow-up sends assessmentId:<br/>one stored assessment per session"]
        A4["Doctor and admin workspaces with honest empty states,<br/>RequireRole per workspace"]
        A1 --> A2 --> A3
        A1 --> A4
    end
    BEFORE ==>|"integrate the Pocket Doc design on real data only"| AFTER
    classDef problem fill:#ffe0e0,stroke:#c0392b,color:#7b1e14;
```

### Workspace routing

[Editable model](workspace_routing.mmd)

```mermaid
flowchart TD
    U[User opens a page] --> A{Signed in?}
    A -->|no| P["Public pages: Home (landing), Sign in"]
    A -->|yes| PR{Profile ready?}
    PR -->|no profile| ON[Onboarding]
    PR -->|yes| R{profile.role}
    R -->|PATIENT| PW["Patient workspace: Overview, New assessment,<br/>My reports, Appointments, Account"]
    R -->|DOCTOR| DW["Doctor workspace: Dashboard, Assessments,<br/>Schedule, Doctor profile, Account"]
    R -->|ADMIN| AW["Admin workspace: Overview, Doctors, Users,<br/>AI model, Access audit, Account"]
    PW --> C{Consent active?}
    C -->|yes| NA[New assessment]
    C -->|no| CN["Consent needed (My reports stay readable)"]
    PW --> REP["My reports: GET /api/assessments,<br/>detail: GET /api/assessments/{id}"]
    DW --> EMPTY["Empty states: no API yet (Iteration 12)"]
    AW --> EMPTY
    PW -->|"opens a doctor or admin page"| NOT["RequireRole: not part of your workspace"]
```

## Model-to-code mapping

| Area                     | Current source                                                                                                 |
| ------------------------ | -------------------------------------------------------------------------------------------------------------- |
| Main implementation      | [Role workspaces](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/tree/develop/src/routing) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/tree/develop/src/routing)           |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/tree/develop/docs)      |

## Validation

Check role navigation, profile state, report history, and denied routes. Use the linked source and
current CI results for the latest test status. Model diagrams are not evidence that a deployment was
verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).
