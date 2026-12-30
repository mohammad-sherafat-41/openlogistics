# Security and Compliance Baseline

## Identity
OIDC/OAuth2-compatible authentication, MFA support, short-lived access tokens, secure refresh rotation, session revocation and account recovery controls.

## Authorization
RBAC for coarse permissions and ABAC/policies for tenant, organization, resource ownership, country and workflow state. Deny by default. Server derives tenant and actor from verified identity context.

## Data
TLS in transit; encryption at rest through managed keys; secrets in secret manager; sensitive fields minimized and redacted. Monetary values use decimal types. No secrets or personal data in logs, events or analytics exports without explicit need and controls.

## Tenant isolation
Tenant-scoped repository methods, authorization checks on every resource lookup, unique constraints scoped correctly and automated cross-tenant negative tests. Consider PostgreSQL RLS as defense in depth.

## Application security
Input validation, output encoding, CSRF protection where applicable, secure headers, rate limiting, upload MIME/signature/size scanning, SSRF protections, dependency pinning and security updates.

## Audit
Record actor, tenant, action, resource, timestamp, result and correlation ID for sensitive changes. Audit records are append-only to application roles; access is restricted and monitored.

## Supply chain
Secret scanning, SAST, dependency and container scanning, SBOM, signed release artifacts where practical and protected default branch.

## Compliance
Perform jurisdictional legal review before enabling payments, customs, insurance, sanctions screening, data transfers or country-specific personal-data processing. This document is a technical baseline, not legal advice.

## Incident readiness
Incident severity definitions, escalation contacts, evidence preservation, credential rotation, backup restore drills and post-incident reviews.
