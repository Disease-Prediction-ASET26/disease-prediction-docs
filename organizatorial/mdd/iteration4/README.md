# Iteration 4: client routing

Give application views stable paths and enforce navigation prerequisites.

## Requirements

This slice relates to UC1. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

React Router applies session, profile, consent, and role guards. The backend remains responsible for
authorization.

## Models

### Baseline vs refined

[Editable model](baseline_vs_refined.mmd)

```mermaid
%% MDD Iteration 4 - Baseline vs refined
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
flowchart TB
    subgraph BEFORE["Baseline (Iteration 3)"]
        direction TB
        B1["App renders AssessmentPage directly"]
        B2["result + emergency shown inline on the page"]
        B3["(no URLs, no back/forward, no deep links)"]:::missing
    end

    subgraph AFTER["Refined (Iteration 4)"]
        direction TB
        A1["App → RouterProvider(createBrowserRouter)"]
        A2["RootLayout: header, nav, Outlet, focus management"]
        A3["Routes: /, /assessment, /assessment/result,<br/>/assessment/emergency, *"]
        A4["AssessmentLocationState in router state<br/>+ no-state guards → /assessment"]
        A1 --> A2 --> A3
        A3 -.carries.-> A4
    end

    BEFORE ==>|"add a routing layer above the<br/>unchanged Iteration 3 components"| AFTER

    classDef missing stroke-dasharray: 5 5,color:#999,stroke:#999;
```

### Routing class

[Editable model](routing_class.mmd)

```mermaid
%% MDD Iteration 4 - Structural model: client-side routing layer
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
classDiagram
    class AppRouter {
        <<router config>>
        +appRoutes RouteObject[]
        +createAppRouter() createBrowserRouter
    }
    class RootLayout {
        +header / nav aria-label=Main
        +Outlet
        +focus h1 on navigate
    }
    class HomePage
    class AssessmentRoute {
        +handleComplete(response) navigate
    }
    class ResultRoute {
        +assessment (from location.state)
    }
    class EmergencyRoute {
        +assessment (from location.state)
    }
    class NotFoundPage
    class AssessmentLocationState {
        +assessment AssessmentResponse
    }
    class AssessmentPage {
        <<Iteration 3 — reused>>
        +onAssessmentComplete(response)
    }
    class PredictionResultView {
        <<Iteration 3 — reused>>
    }
    class EmergencyBanner {
        <<Iteration 3 — reused>>
    }

    AppRouter --> RootLayout : mounts
    RootLayout --> HomePage : outlet /
    RootLayout --> AssessmentRoute : outlet /assessment
    RootLayout --> ResultRoute : outlet /assessment/result
    RootLayout --> EmergencyRoute : outlet /assessment/emergency
    RootLayout --> NotFoundPage : outlet *
    AssessmentRoute --> AssessmentPage : renders
    AssessmentRoute ..> ResultRoute : navigate on 200
    AssessmentRoute ..> EmergencyRoute : navigate on emergency
    AssessmentRoute ..> AssessmentLocationState : carries
    ResultRoute --> PredictionResultView : renders
    EmergencyRoute --> EmergencyBanner : renders
    ResultRoute ..> EmergencyRoute : redirect if emergency
```

### Routing flow

[Editable model](routing_flow.mmd)

```mermaid
%% MDD Iteration 4 - Behavioural model: navigation flow
%% Render: VS Code Mermaid preview, IntelliJ, or https://mermaid.live
flowchart TD
    H["/ HomePage"] -->|Start an assessment| A["/assessment AssessmentRoute"]
    A --> S{submit result}
    S -->|200, emergencyDetected=false| R["/assessment/result ResultRoute"]
    S -->|200, emergencyDetected=true| E["/assessment/emergency EmergencyRoute"]
    S -->|400 / network error| A2[stay on /assessment, show message]
    R -->|emergency state| E
    E -->|Start a new assessment| A
    R -->|browser back| A
    R -->|deep link without state| A
    E -->|deep link without state| A
    X[unknown path] --> NF["* NotFoundPage"]
```

## Model-to-code mapping

| Area                     | Current source                                                                                                |
| ------------------------ | ------------------------------------------------------------------------------------------------------------- |
| Main implementation      | [Client routing](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/tree/develop/src/routing) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/tree/develop/src/routing)          |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/tree/develop/docs)     |

## Validation

Check redirects, direct visits, result state, and role workspaces. Use the linked source and current
CI results for the latest test status. Model diagrams are not evidence that a deployment was
verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).
