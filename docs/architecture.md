# Piracema — High-Level Architecture

This document describes the product's high-level component boundaries and data flows for public case-study purposes. It intentionally excludes implementation details from the private production codebase.

## System overview

```mermaid
flowchart LR
    User[Hatchery team]
    PWA[Next.js PWA<br/>TypeScript · Tailwind CSS]
    API[NestJS API<br/>TypeScript]
    Supabase[Supabase platform]
    DB[(PostgreSQL)]
    Auth[Supabase Auth]
    Storage[Supabase Storage]
    Realtime[Supabase Realtime]
    TempAPI[External weather / temperature API]

    User -->|uses on mobile or desktop| PWA
    PWA -->|application requests| API
    API -->|reads and writes application data| DB
    API -->|identity integration| Auth
    API -->|file operations| Storage
    API -->|requests environmental data| TempAPI
    Supabase --- DB
    Supabase --- Auth
    Supabase --- Storage
    Supabase --- Realtime
    PWA -->|subscribes to relevant changes| Realtime
    Realtime -->|change notifications| PWA
```

## Operational data and real-time updates

The following illustrates the conceptual path for an operational update, such as a change associated with a batch or broodstock record. It is not a schema or endpoint specification.

```mermaid
sequenceDiagram
    actor Operator
    participant PWA as Next.js PWA
    participant API as NestJS API
    participant DB as Supabase PostgreSQL
    participant RT as Realtime updates
    participant Temp as External temperature API

    Operator->>PWA: Review or update hatchery workflow
    PWA->>API: Send application request
    API->>DB: Validate and persist data
    DB-->>API: Return operation result
    API-->>PWA: Return response
    DB-->>RT: Publish relevant change
    RT-->>PWA: Notify connected clients
    PWA-->>Operator: Refresh relevant view
    PWA->>API: Request environmental context
    API->>Temp: Fetch weather / temperature data
    Temp-->>API: Return environmental data
    API-->>PWA: Provide data for the interface
```

## Key technical decisions

- **Separate user interface and service responsibilities.** Next.js supports the web and installable PWA experience; NestJS provides a distinct backend API boundary.
- **Use TypeScript across the application layers.** A shared language supports consistent development across frontend and backend while keeping their runtime responsibilities separate.
- **Use Supabase for managed data capabilities.** PostgreSQL, Auth, Storage, and Row Level Security (RLS) provide the data and identity building blocks described by the product stack.
- **Integrate environmental context through an external API.** Weather and temperature information complements operational records without treating an external source as the system of record for hatchery data.
- **Design for field use.** A mobile-first, installable PWA supports access from devices used during day-to-day hatchery work.
- **Automate quality checks and delivery.** Jest, Cypress, and GitHub Actions support verification in the development pipeline; Vercel is the deployment platform.

## Scope and limitations

This is a conceptual view of the system, not a deployment topology, security threat model, or detailed API/data contract. It does not expose private implementation details, production identifiers, or proprietary operational formulas.
