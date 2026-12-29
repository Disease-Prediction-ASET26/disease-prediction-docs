# Disease Prediction documentation

This repository contains project overviews, diagrams, and modeling artifacts.
Use the code repositories for setup steps and operational procedures.

| Topic | Start here |
| --- | --- |
| System and DevOps overview | [DevOps overview](devops/README.md) |
| Design diagrams and patterns | [Design index](design/README.md) |
| Refactoring assignments | [Team refactoring](refactoring/README.md) and [Use of AI](refactoring/README.md#use-of-ai) |
| MDD iterations | [MDD documents and diagrams](mdd/README.md) |
| Runtime monitoring (MOP) | [Report and follow-up monitors](mop/README.md) |
| Bonus AOP component (method cache) | [Bonus AOP](bonus-aop/README.md) |
| Functional test results | [Functional tests](testing/functional-tests.md) |
| Non-functional test results | [Non-functional tests](testing/non-functional-tests.md) |
| BPMN and EMF models | [Model artifacts](models/README.md) |
| Requirements | [Requirements](requirments.md) |
| Research | [State of the art](state-of-the-art.md) |

## Documentation ownership

- This repository keeps project, architecture, and model overviews.
- `disease-prediction-infra` keeps Terraform setup and change procedures.
- `disease-prediction-gitops` keeps cluster bootstrap and operations runbooks.
- `disease-prediction-ci` keeps shared workflow use and tool versions.
- Application repositories keep service setup and application-specific CI.

Start with the [cross-repository DevOps overview](devops/README.md) to see
how these parts connect.
