# CI & Quality

The project uses **GitHub Actions** to automatically verify the quality and integrity of the application on every Pull Request.

The CI pipeline is designed to detect errors as early as possible and prevent invalid code from being merged into a protected branch.

## CI Pipeline

Every Pull Request triggers the following checks:

1. **Install dependencies**
   Install the project dependencies using the lockfile to ensure a reproducible environment.

2. **Type checking**
   Run the TypeScript compiler to detect type errors before merging.

3. **Formatting**
   Run Prettier in check mode to verify the code matches the agreed style.

4. **Linting**
   Run ESLint to detect code-quality and consistency issues.

5. **Unit tests**
   Execute the automated unit tests covering the application's business logic.

6. **Code coverage**
   Measure test coverage and verify that the project reaches the defined coverage threshold.

7. **Application build**
   Build the application to ensure that the source code can be successfully compiled and packaged.

8. **Docker image build**
   Build the Docker image to verify that the application can be containerized successfully.

If one of these steps fails, the CI pipeline is considered failed and the Pull Request must be fixed before it can be merged.

## Quality Gate

The project uses a quality gate to ensure that code meets the team's minimum quality requirements before integration.

A Pull Request must:

- pass TypeScript type checking
- pass the formatting check (Prettier)
- pass linting without errors (ESLint)
- pass all unit tests
- meet the defined code coverage threshold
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

```mermaid
flowchart TD
    A[Feature branch] --> B[Commit & push]
    B --> C[Pull Request into dev]
    C --> D[Automated CI]
    D --> E[Code Review]
    E --> F[Two approvals]
    F --> G[Merge into dev]
    G --> H[Release Pull Request from dev into main]
```

This workflow ensures that code is tested and reviewed before being integrated into a protected branch.

## Definition of Done

The Definition of Done that gates every code change is defined in [[Development Conventions]].
