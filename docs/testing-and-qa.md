# Piracema — Testing and QA

Piracema's quality strategy combines focused automated tests with pipeline validation. The tests described here are a public, high-level overview and do not include private production implementation details.

## Testing layers

### Unit and component tests — Jest

Use Jest for isolated behavior and component-level verification. Tests should focus on user-visible behavior and important workflow logic, including validation and expected boundary cases. Keep tests independent of production credentials and live external services.

### Critical user flows — Cypress

Cypress end-to-end tests exercise the highest-value journeys through the application in a browser. Representative flows include:

- Accessing the application and navigating its main views.
- Reviewing or updating batch and broodstock information.
- Completing the relevant hormonal calculation workflow.
- Viewing temperature or weather context when available.

Use controlled test data and non-production environments for end-to-end runs.

### API validation

Validate the NestJS API at its service boundary. Cover successful requests, invalid input, expected authorization behavior, and error responses for important application workflows. Keep external temperature API behavior isolated or controlled in automated tests so that network availability does not determine test results.

## CI/CD overview

GitHub Actions is the CI/CD automation platform. A typical pipeline validates proposed changes with automated checks before delivery; Vercel is the deployment platform.

```mermaid
flowchart LR
    Change[Code change] --> CI[GitHub Actions]
    CI --> Tests[Jest tests]
    CI --> E2E[Cypress critical flows]
    CI --> API[API validation]
    Tests --> Result{Checks pass?}
    E2E --> Result
    API --> Result
    Result -->|Yes| Deploy[Vercel delivery]
    Result -->|No| Feedback[Report failure for review]
```

The diagram is a high-level pipeline overview, not a claim about exact workflow triggers, job names, or deployment gates.

## Quality principles

- Prioritize stable coverage of business-critical and user-facing behavior.
- Keep unit, browser, and API checks focused on their respective boundaries.
- Avoid placing secrets or production data in test fixtures, logs, or artifacts.
- Treat automated checks as feedback; review changes and test evidence before release.
