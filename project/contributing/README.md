# Contribute across repositories

Choose the [owning repository](../repositories/) before changing code or configuration. Its README
lists the local setup and common checks.

## Branches and review

1. Update the repository's base branch. Use `develop` for frontend, backend, and prediction service
   work. Use `main` for the other repositories.
2. Create a task branch, preferably in a separate Git worktree. Keep the primary checkout on its
   base branch and preserve existing changes.
3. Change the implementation and its authoritative documentation together.
4. Run the relevant repository checks and review the diff.
5. Open a pull request to the base branch. Application promotion uses a separate pull request from
   `develop` to `main` after the checks pass.

Use short, factual titles and Conventional Commit subjects. Release behavior is defined in the
[CI guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-ci/tree/main/docs). Link
an existing task when relevant and keep its status aligned with the actual work.

## Shared project tracking

Use the
[Disease Prediction project board](https://github.com/orgs/Disease-Prediction-ASET26/projects/3).
Create tasks for real work, avoid duplicates, and assign project tasks to `picalexs`. Close them
when their work is complete.

## Documentation changes

Follow the [documentation standard](documentation.md). Keep a single owner for each procedure.
Shared explanations belong in this documentation repository. Commands and implementation details
belong beside the code that uses them.
