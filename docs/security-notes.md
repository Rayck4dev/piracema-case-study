# Piracema — Security Notes

This public case study summarizes security practices at a high level. It does not contain production configuration, credentials, private endpoints, or a full security assessment.

## Data access and Supabase RLS

Supabase PostgreSQL Row Level Security (RLS) is part of the platform's data-access security model. Policies should be configured and tested so that users can access only the records permitted by the product's authorization rules. Authentication establishes identity; authorization should be enforced at the relevant data and service boundaries rather than relying only on interface visibility.

## Environment variable management

Environment-specific configuration should be supplied through the deployment platform's environment-variable management facilities and local development configuration kept out of version control. Secrets must not be embedded in client-side code, committed to the repository, or exposed in logs and screenshots. Any value delivered to a browser should be treated as public.

## Zero-secrets public repository policy

This repository is a public showcase for a private production codebase:

- No application source code, `.env` files, credentials, access tokens, or private production data are included.
- Documentation and screenshots, if added, must be reviewed to ensure they do not disclose secrets or sensitive operational details.
- Example values should be clearly non-functional and must never resemble active credentials.
- If a secret is exposed, removing it from the visible files is not sufficient; revoke or rotate it and follow the relevant provider's incident process.

## Security scope

These notes describe principles, not a certification or guarantee of security. They do not publish RLS policy definitions, environment-variable names, infrastructure settings, or sensitive implementation details.
