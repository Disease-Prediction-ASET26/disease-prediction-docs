# Functional test coverage

The application repositories maintain the automated suites. Fixed counts from older local runs have
been removed because they do not describe the current suite. Use the repository's current CI results
for measured status.

| Component          | Framework and coverage                                                                                                             | Source and commands                                                                                                                                                                                                 |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Backend            | JUnit and Testcontainers cover services, contracts, database changes, access rules, appointments, and runtime monitors.            | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/test) and [backend guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/docs)        |
| Prediction service | pytest covers parsing, classifiers, calibration, enrichment, follow-up, red flags, persistence, API behavior, and release scripts. | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/tests) and [prediction guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/docs)        |
| Frontend           | Vitest and React Testing Library cover components; integration projects use mocked HTTP for routes and feature flows.              | [Source and tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/tree/develop/src) and [frontend guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/tree/develop/docs) |
| Shared CI tools    | Python unit tests cover workflow helper behavior and publication policy.                                                           | [Tests](https://github.com/Disease-Prediction-ASET26/disease-prediction-ci/tree/main/tests) and [CI guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ci/tree/main/docs)                      |

## Verification limits

Backend database tests need Docker. Parser fakes do not validate real language model accuracy.
Frontend HTTP mocks do not validate a deployed backend or real Hanko sign-in. Shell-script tests
need Bash. A passing isolated suite does not prove the whole deployed user journey.
