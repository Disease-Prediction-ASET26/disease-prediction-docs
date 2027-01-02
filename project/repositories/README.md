# Repository map

Use the owning repository for commands and detailed implementation guidance. Application links use
`develop`; platform and documentation links use `main`.

| Repository                                                                                   | Owns                                                                       | Practical guides                                                                                |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| [Frontend](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe)               | Patient, doctor, and administrator web views.                              | [Guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-fe/tree/develop/docs)  |
| [Backend](https://github.com/Disease-Prediction-ASET26/disease-prediction-be)                | Application API, access rules, database changes, and local identity setup. | [Guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/docs)  |
| [Prediction service](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai)     | Symptom parsing, prediction, training, and model runtime images.           | [Guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ai/tree/develop/docs)  |
| [Local containers](https://github.com/Disease-Prediction-ASET26/disease-prediction-docker)   | Shared local Compose profiles and optional SonarQube.                      | [Guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-docker/tree/main/docs) |
| [Continuous integration](https://github.com/Disease-Prediction-ASET26/disease-prediction-ci) | Shared workflows, scan policies, release versions, and tool pins.          | [Guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ci/tree/main/docs)     |
| [Infrastructure](https://github.com/Disease-Prediction-ASET26/disease-prediction-infra)      | Oracle resources, Terraform, email resources, and resource limits.         | [Guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-infra/tree/main/docs)  |
| [GitOps](https://github.com/Disease-Prediction-ASET26/disease-prediction-gitops)             | Cluster bootstrap, workloads, routes, secrets, monitoring, and recovery.   | [Guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-gitops/tree/main/docs) |
| [Documentation](https://github.com/Disease-Prediction-ASET26/disease-prediction-docs)        | Project explanations, lab work, and writing rules.                         | [Project](../) and [labs](../../organizatorial/)                                                |

## Choose a starting point

- Run all application containers:
  [Docker](https://github.com/Disease-Prediction-ASET26/disease-prediction-docker).
- Work on one service: its README, then its `docs/` folder.
- Operate a deployed environment:
  [GitOps operations](https://github.com/Disease-Prediction-ASET26/disease-prediction-gitops/tree/main/docs/operations).
- Change Oracle resources:
  [infrastructure guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-infra/tree/main/docs).
- Review the university work: [lab index](../../organizatorial/).
