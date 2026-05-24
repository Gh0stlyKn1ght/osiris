# OSIRIS Threat Model

## System Overview

OSIRIS is a Next.js and TypeScript situational awareness dashboard. It renders public OSINT and telemetry-style data in a browser UI, backed by server-side API routes that retrieve, transform, cache, or proxy data from external sources.

The application includes public intelligence feeds such as aviation, maritime, CCTV, earthquakes, fires, weather, news, space weather, CVE and threat data, conflict zones, and OSINT lookup features. Documentation and UI references also describe optional RECON or scanner-backed workflows that may use `SCANNER_URL` and `SCANNER_KEY`.

This document is a documentation-only model. Items that are not confirmed by code are marked as requiring code review.

## Assets

Primary assets:

- User browser sessions and rendered dashboard data.
- Server-side API route execution environment.
- Environment variables, especially `SCANNER_URL`, `SCANNER_KEY`, and optional third-party API keys.
- Public demo availability and reputation.
- Self-hosted deployment networks.
- Scanner backend credentials and network access, when configured.
- Aggregated OSINT feed data, freshness metadata, and source attribution.

Secondary assets:

- Build pipeline and dependency lockfile.
- Docker image, runtime user, and container network configuration.
- Logs that may contain target names, IP addresses, route parameters, or operational metadata.

## Trust Boundaries

| Boundary | Description | Security concern |
| --- | --- | --- |
| Browser to Next.js API | Client-side UI requests internal API routes. | User-controlled query parameters require validation and rate limiting. |
| API routes to public feeds | Server-side routes fetch remote data from public providers. | Feed poisoning, malformed payloads, stale data, provider outages, excessive response sizes. |
| API routes to scanner backend | Optional scanner bridge forwards user-selected targets to another service. | SSRF, private network targeting, abuse of scanner capability, secret handling. Requires code review for current route coverage. |
| API routes to external lookup services | OSINT lookups call services such as DNS, RDAP, CVE, geolocation, and threat intelligence providers. | Input validation, request timeouts, provider limits, log sensitivity. |
| Container to host/network | Docker runtime exposes the web app and may reach internal networks. | Overbroad network access, secret exposure, metadata endpoints, weak isolation. |
| Maintainer workflow to users | Releases, images, and dependencies reach downstream deployments. | Supply-chain integrity, vulnerable dependencies, unreviewed generated artifacts. |

## Entry Points

Observed entry points include:

- Public pages under `src/app`.
- API routes under `src/app/api/*`.
- OSINT routes under `src/app/api/osint/*`.
- CCTV stream status route using user-supplied URLs.
- Environment variables from `.env`, `.env.local`, Docker Compose, or hosting provider configuration.
- Docker image and `docker-compose.yml`.
- External public feeds and static data modules.

Requires code review:

- The exact scanner backend route implementation if it exists outside the currently inspected tree.
- Whether every user-controlled target path uses the shared SSRF guard or equivalent validation.
- Whether all API routes have bounded request timeouts and response sizes.

## Data Flows

1. Browser UI loads OSIRIS pages and requests API route data.
2. API routes fetch public feeds, static datasets, or third-party lookup APIs.
3. OSINT routes accept user input such as domains, IPs, CVEs, or URLs and call external services.
4. Optional scanner workflows may forward user-provided targets to a scanner backend using `SCANNER_URL` and `SCANNER_KEY`.
5. API routes return normalized JSON to the browser for map layers, panels, and detail views.
6. Self-hosted deployments inject environment variables through local files, Docker Compose, or hosting provider secrets.

## STRIDE Analysis

| Category | Example scenario | Existing or likely control | Recommended mitigation |
| --- | --- | --- | --- |
| Spoofing | A caller sends forged forwarding headers to bypass per-IP limits. | Middleware reads platform IP when present and falls back to forwarded headers. | Document trusted proxy assumptions and prefer platform-provided client IPs in production. |
| Tampering | External feeds return malformed or misleading records. | Routes normalize selected feed fields. | Validate feed schemas, record source names, and preserve freshness timestamps. |
| Repudiation | Scanner requests cannot be attributed during abuse triage. | Requires code review. Some routes use in-memory rate limits. | Add privacy-conscious request logging for scanner/recon actions. |
| Information disclosure | Secrets are committed or returned in API errors. | `.env` is ignored and templates are used. | Keep error messages generic, scan for secrets in CI, and document rotation steps. |
| Denial of service | Expensive route calls or scanner requests are repeated rapidly. | API middleware and some route-level rate limits exist. | Add endpoint-specific limits for scanner/recon routes and response size caps. |
| Elevation of privilege | Server-side fetch reaches localhost, cloud metadata, or private networks. | `src/lib/ssrf-guard.ts` exists for selected server-side fetches. | Ensure every user-controlled network target path uses SSRF-safe validation before use. |

## Scanner and RECON Abuse Scenarios

Scanner and RECON workflows can become abuse paths if user-controlled targets are not constrained:

- A user attempts to scan systems they do not own.
- A user targets `localhost`, `127.0.0.1`, `::1`, private RFC1918 ranges, link-local ranges, or Docker hostnames.
- A user targets cloud metadata services such as `169.254.169.254`.
- A hostname initially resolves to a public IP but later resolves to a private IP through DNS rebinding.
- A scanner backend has broader network access than the web app container.
- A public demo is used as a shared scanner endpoint.

Recommended mitigations:

- Validate targets server-side before scanner dispatch.
- Resolve hostnames server-side and reject unsafe answers.
- Revalidate redirects and avoid following redirects to private networks.
- Apply narrow rate limits to scanner endpoints.
- Log accepted and rejected scanner requests without recording secrets.
- Disable scanner features when `SCANNER_URL` or `SCANNER_KEY` is not configured.
- Prefer allowlisted internal scanner backends and isolated network policies.

## External Feed Poisoning Scenarios

OSIRIS relies on public feeds and third-party services. Possible data integrity risks include:

- Feed provider returns invalid JSON, CSV, XML, RSS, or unexpected shapes.
- Feed item text contains HTML or script-like content that could be rendered unsafely.
- Source timestamps are stale, missing, or in a different timezone.
- A provider outage causes stale cached data to appear current.
- A feed includes incorrect coordinates or duplicate identifiers.
- A third-party lookup API changes response format or rate-limit behavior.

Recommended mitigations:

- Treat external feed content as untrusted.
- Normalize and escape text before rendering.
- Include source attribution and freshness timestamps where practical.
- Add schema checks around critical feed fields.
- Make fallback behavior explicit when feeds fail.

## Deployment Risks

Self-hosted deployments should account for:

- Exposed public ports and weak reverse-proxy configuration.
- Overbroad container network access to internal services.
- Unpinned container image tags in production.
- Secrets provided through local `.env` files with weak file permissions.
- Scanner backends deployed with access to internal networks.
- Missing egress controls for environments that include sensitive networks.
- Stale dependencies or images.

## Recommended Mitigations

Near-term hardening opportunities:

- Ensure all scanner/recon and URL-inspection paths use shared target validation.
- Add request timeout and response size limits consistently across API routes.
- Add scanner-specific rate limits and abuse logging.
- Add source attribution and freshness metadata to feed responses.
- Add GitHub Actions checks for lint, build, dependency review, and secret scanning.
- Expand Docker documentation with non-root runtime, read-only filesystem, dropped capabilities, and network isolation guidance.
- Add tests for SSRF guard behavior and rejected target classes.

