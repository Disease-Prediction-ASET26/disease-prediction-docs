# Iteration 8: prediction HTTP API

Expose prediction and supporting operations to the Java backend.

## Requirements

This slice relates to FR-P1, FR-P2. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

FastAPI validates requests and delegates to the prediction pipeline. Readiness loads the classifier
and parser assets.

## Models

### Baseline vs refined

[Editable model](baseline_vs_refined.mmd)

```mermaid
flowchart TB
    subgraph BEFORE["Baseline (after Iteration 1)"]
        direction TB
        B1["SymptomParser and pipeline are Python classes"]
        B2["No HTTP surface. The backend uses a stub"]:::problem
    end
    subgraph AFTER["Refined (Iteration 8)"]
        direction TB
        A1["FastAPI app wraps the pipeline"]
        A2["POST /predict, /map-symptoms,<br/>/red-flags/check, GET /diseases/{name}"]
        A3["pydantic validation, 422 on bad input"]
        A4["Dependencies injected with Depends,<br/>cached with lru_cache"]
        A1 --> A2 --> A3 --> A4
    end
    BEFORE ==>|"show the pipeline on HTTP so the backend calls a real service"| AFTER
    classDef problem fill:#ffe0e0,stroke:#c0392b,color:#7b1e14;
```

### Web layer class

[Editable model](web_layer_class.mmd)

```mermaid
classDiagram
    class FastAPIApp {
        +POST /predict
        +POST /predict/followup
        +POST /map-symptoms
        +POST /red-flags/check
        +GET /diseases/{name}
        +GET /health
        +GET /ready
    }
    class PredictRequest {
        +str text
    }
    class PredictResponse {
        +PredictionItem[] predictions
        +RedFlag[] redFlags
        +Urgency urgency
        +bool needs_follow_up
        +FollowUp follow_up
    }
    class PredictionPipeline {
        +predict(text) PredictionResult
        +classifier
    }
    class RedFlagEngine {
        +evaluate(active) RedFlag[]
    }
    class DiseaseKnowledgeBase {
        +describe(disease)
        +precautions(disease)
    }
    class SpecialtyMapper {
        +specialty_for(disease)
    }

    FastAPIApp --> PredictRequest : validates
    FastAPIApp --> PredictResponse : returns
    FastAPIApp --> PredictionPipeline : get_pipeline (Depends)
    FastAPIApp --> RedFlagEngine : get_red_flag_engine (Depends)
    FastAPIApp --> DiseaseKnowledgeBase : get_knowledge (Depends)
    FastAPIApp --> SpecialtyMapper : get_specialty_mapper (Depends)
```

## Model-to-code mapping

| Area                     | Current source                                                                                                            |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| Main implementation      | [Prediction HTTP API](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/prediction_service) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/tests)                            |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/docs)                 |

## Validation

Check API validation, missing assets, readiness, prediction, and error responses. Use the linked
source and current CI results for the latest test status. Model diagrams are not evidence that a
deployment was verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).
