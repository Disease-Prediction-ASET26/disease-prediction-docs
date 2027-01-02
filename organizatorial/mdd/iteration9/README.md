# Iteration 9: trained classifier

Use interchangeable classifiers in a shared symptom feature space.

## Requirements

This slice relates to FR-P2, FR-P4, NFR-2. The identifiers are defined in the
[requirements](../../../project/requirements/). This record explains the lab slice; later iterations
can extend its model.

## Architecture

Strategy and Factory Method isolate model selection. Training compares supported strategies and can
calibrate the chosen model.

## Models

### Baseline vs refined

[Editable model](baseline_vs_refined.mmd)

```mermaid
flowchart TB
    subgraph BEFORE["Baseline (Iteration 0 skeleton)"]
        direction TB
        B1["Strategy and Factory are declarations"]:::missing
        B2["The pipeline returns a stub result"]:::problem
    end
    subgraph AFTER["Refined (Iteration 9)"]
        direction TB
        A1["Concrete strategies: RandomForest, KNN,<br/>DecisionTree, NaiveBayes"]
        A2["ModelFactory for each strategy"]
        A3["CalibratedStrategy for correct probabilities"]
        A4["ModelStore, joblib persistence, manifest"]
        A5["ExplanationGenerator, SpecialtyMapper, anonymize"]
        A1 --> A2 --> A3 --> A4 --> A5
    end
    BEFORE ==>|"fill the skeleton with trained, calibrated, explainable models"| AFTER
    classDef missing stroke-dasharray: 5 5,color:#999,stroke:#999;
    classDef problem fill:#ffe0e0,stroke:#c0392b,color:#7b1e14;
```

### Classifier class

[Editable model](classifier_class.mmd)

```mermaid
classDiagram
    class ClassifierStrategy {
        +classify(entries) DiseasePrediction[]
    }
    class SklearnStrategy {
        +fit(features, labels)
        +with_explanations(gen) SklearnStrategy
    }
    class RandomForestStrategy
    class KNNStrategy
    class DecisionTreeStrategy
    class NaiveBayesStrategy
    class CalibratedStrategy
    class DiseaseClassifier {
        +predict(entries) DiseasePrediction[]
    }
    class ModelFactory {
        +create_classifier() ClassifierStrategy
    }
    class ExplanationGenerator {
        +explain(vector, estimator, class) Explanation
    }
    class SpecialtyMapper {
        +specialty_for(disease) str
    }
    class ModelStore {
        +save(strategy, metadata) version
        +load_active() SklearnStrategy
    }

    SklearnStrategy ..|> ClassifierStrategy
    RandomForestStrategy --|> SklearnStrategy
    KNNStrategy --|> SklearnStrategy
    DecisionTreeStrategy --|> SklearnStrategy
    NaiveBayesStrategy --|> SklearnStrategy
    CalibratedStrategy --|> SklearnStrategy
    DiseaseClassifier --> ClassifierStrategy : wraps
    ModelFactory ..> ClassifierStrategy : creates
    SklearnStrategy --> ExplanationGenerator : optional
    ModelStore ..> SklearnStrategy : persists (joblib)
```

### Training flow

[Editable model](training_flow.mmd)

```mermaid
flowchart TD
    DS["dataset.csv (Kaggle)"] --> AN["anonymize: scrub ids and free text (NFR-2)"]
    AN --> FE["encode_entries: severity-weighted vectors"]
    FE --> TR["train.py: fit every strategy"]
    TR --> BEST["pick the best strategy"]
    BEST --> CAL["CalibratedStrategy: CalibratedClassifierCV"]
    CAL --> SAVE["save best.joblib and a manifest"]
    SAVE --> STORE["ModelStore: version, metadata, mark active"]
    STORE --> LOAD["API loads the active model"]
    LOAD --> CLF["DiseaseClassifier.predict(entries)"]
    CLF --> EXP["ExplanationGenerator: per-symptom weights"]
```

## Model-to-code mapping

| Area                     | Current source                                                                                                           |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| Main implementation      | [Trained classifier](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/prediction_service) |
| Verification             | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/tests)                           |
| Setup and exact commands | [Repository guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/docs)                |

## Validation

Check feature encoding, fitting, prediction, calibration, persistence, and artifact validation. Use
the linked source and current CI results for the latest test status. Model diagrams are not evidence
that a deployment was verified.

## Review

Keep this model consistent with its slice and update the [MDD index](../) when the scope changes.
Shared behavior is explained in the [application flows](../../../project/flows/).
