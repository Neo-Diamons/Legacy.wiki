# CI & Quality

The project uses **GitHub Actions** to automatically verify the quality and integrity of the application on every Pull Request.

The CI pipeline is designed to detect errors as early as possible and prevent invalid code from being merged into a protected branch.

## CI Pipeline

Every Pull Request triggers the following checks:

1. **Install dependencies**
   Install the project dependencies using the lockfile to ensure a reproducible environment.

2. **Type checking**
   Run the TypeScript compiler to detect type errors before merging.

3. **Linting**
   Run the configured linter to detect code-quality and consistency issues.

4. **Unit tests**
   Execute the automated unit tests covering the application's business logic.

5. **Code coverage**
   Measure test coverage and verify that the project reaches the defined coverage threshold.

6. **Application build**
   Build the application to ensure that the source code can be successfully compiled and packaged.

7. **Docker image build**
   Build the Docker image to verify that the application can be containerized successfully.

If one of these steps fails, the CI pipeline is considered failed and the Pull Request must be fixed before it can be merged.

## Quality Gate

The project uses a quality gate to ensure that code meets the team's minimum quality requirements before integration.

A Pull Request must:

- pass the complete CI pipeline
- pass all unit tests
- meet the defined code coverage threshold
- pass linting without errors
- pass TypeScript type checking
- build the application successfully
- build the Docker image successfully
- receive at least two code review approvals

The exact coverage threshold and quality rules are defined as part of the project's development conventions.

## Pull Request Rules

To maintain a controlled integration process:

- Direct pushes to `dev` and `main` are prohibited
- Every change is submitted as a Pull Request to `dev`
- `main` is updated only through a Pull Request from `dev`
- Pull Requests must be reviewed and approved by at least two other developers
- The CI pipeline must pass before merging
- Review comments must be resolved before merging
- Small and focused Pull Requests are preferred over large changes

## Development Workflow

The standard development workflow is:

```
Feature branch
      ↓
Development
      ↓
Push
      ↓
Pull Request
      ↓
Automated CI
      ↓
Code Review
      ↓
Approval
      ↓
Merge into dev
      ↓
Release Pull Request into main
```

This workflow ensures that code is tested and reviewed before being integrated into a protected branch.

## Definition of Done

A User Story involving code is considered technically complete only when:

- the implementation is completed
- appropriate unit tests have been added
- the required coverage level is reached
- the CI pipeline passes
- the code has been reviewed through a Pull Request
- at least two developers have approved the Pull Request
- the application and Docker image build successfully
- relevant documentation has been updated

## Sprint 1 Objective

The objective of Sprint 1 is to establish the foundation of the project's quality process.

At the end of the sprint, the team should have a working CI pipeline, defined quality rules, a Pull Request workflow, and a clear Definition of Done that will be used throughout the remaining sprints.
