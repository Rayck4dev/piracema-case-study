# Piracema

### Aquaculture and hatchery management, built for the field

Piracema is an installable Progressive Web App (PWA) for helping fish hatcheries and fingerling farms coordinate spawning workflows, broodstock, and production batches.

[**Open the live demo**](https://piracema-one.vercel.app/)

> **Case study notice:** This is a public showcase for a private production codebase. It documents the product and its architecture at a high level. No proprietary source code, production data, credentials, or business formulas are included.

## The problem

Hatchery teams may need to coordinate induced spawning, hormonal dosing, degree-hours (hora-grau), water temperature, broodstock, and batches under time-sensitive conditions. When this information is tracked manually across notes and spreadsheets, it is harder to keep records consistent and timing errors can be costly.

## The solution

Piracema brings those operational workflows into a mobile-first PWA designed for use in the field. It combines guided hormonal calculation workflows with batch and broodstock monitoring, and uses weather/temperature API integration to make relevant conditions easier to track.

## Key features

- **Hormonal calculation workflows** to support time-sensitive spawning processes.
- **Batch and broodstock monitoring** to make ongoing production records easier to follow.
- **Temperature and weather integration** to bring environmental context into hatchery operations.
- **Installable, mobile-first PWA** designed for practical use on field devices.

## Technology

| Area | Technologies |
| --- | --- |
| Frontend | Next.js, TypeScript, Tailwind CSS, PWA |
| Backend | NestJS, TypeScript |
| Data and identity | Supabase: PostgreSQL, Auth, Storage, Row Level Security (RLS) |
| Quality | Jest, Cypress |
| Delivery | GitHub Actions, Vercel |

## Testing and CI/CD

The quality approach combines Jest unit/component coverage with Cypress end-to-end checks for critical user flows. API validation checks service behavior at the backend boundary. GitHub Actions provides the CI/CD pipeline for automated validation and delivery workflows, with Vercel as the deployment platform.

See [Testing and QA](docs/testing-and-qa.md) for the documented strategy.

## High-level architecture

The client communicates with the NestJS API for application workflows. Supabase provides PostgreSQL-backed persistence and supporting Auth and Storage services. Temperature data comes from an external API; relevant application changes can be reflected in the client through real-time updates.

See [Architecture](docs/architecture.md) for the component and data-flow diagrams, and [Security Notes](docs/security-notes.md) for the security overview.

## Screenshots

![Piracema dashboard](docs/images/home_piracema.png)
![Piracema calculator](docs/images/cal_piracema.png)
![Piracema ](docs/images/des_piracema.png)

## Role

**Creator & Full-Stack Developer** — WWW Studio
