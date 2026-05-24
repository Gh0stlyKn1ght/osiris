# OSIRIS Security Audit Notes

## Scope

This is a documentation-only audit intended to support a small, reviewable security contribution. It is based on repository inspection and does not include dynamic testing, scanner execution, penetration testing, or validation against a deployed environment.

Uncertain items are listed as requiring code review rather than confirmed vulnerabilities.

## Architecture Summary

OSIRIS is a Next.js and TypeScript dashboard with:

- A browser UI for map-based situational awareness and OSINT workflows.
- API routes under `src/app/api/*` for public feeds and lookup features.
- OSINT routes under `src/app/api/osint/*` for domain, IP, DNS, BGP, CVE, threat, WHOIS, and sweep-style lookups.
- A shared SSRF/rate-limit helper in `src/lib/ssrf-guard.ts`.
- API-wide middleware rate limiting in `src/middleware.ts`.
- Docker and Compose files for self-hosting.
- Optional scanner backend configuration through `SCANNER_URL` and `SCANNER_KEY`.

## Attack Surface Map

| Surface | Examples | Notes |
| --- | --- | --- |
| Public web UI | `src/app/page.tsx`, panels, map rendering | Receives and renders API data. External text should remain escaped or sanitized. |
| API routes | `src/app/api/*` | Fetch public feeds and normalize data. Timeouts are present in many routes but should be reviewed consistently. |
| OSINT user input | `domain`, `ip`, `query`, `url`, `target` parameters | Requires strict validation, safe outbound requests, and rate limits. |
| Scanner bridge | `SCANNER_URL`, `SCANNER_KEY`, UI references to `/api/scanner` | Security-sensitive. Exact current route behavior requires code review. |
| External feeds | RSS, CSV, JSON, WebSocket, public APIs | Treat all data as untrusted and potentially stale. |
| Docker/self-hosting | `Dockerfile`, `docker-compose.yml`, `.env.template` | Deployment network access determines SSRF and scanner blast radius. |
| Supply chain | `package-lock.json`, Next.js, React, MapLibre, feed parsers | Requires dependency review and CI checks. |

## Risk Register

| ID | Risk | Status | Priority | Notes |
| --- | --- | --- | --- | --- |
| R1 | Scanner/recon target abuse | Requires code review | High | Scanner-capable features can be misused if target validation is incomplete. |
| R2 | SSRF through user-controlled URLs or hostnames | Partially mitigated | High | `src/lib/ssrf-guard.ts` exists and is used by selected routes. Confirm full coverage. |
| R3 | API route resource exhaustion | Requires code review | Medium | Middleware and route limits exist; review per-endpoint timeout and response size coverage. |
| R4 | External feed poisoning or malformed feed data | Requires code review | Medium | Public feeds should be treated as untrusted. |
| R5 | Stale or unattributed intelligence data | Requires code review | Medium | Some routes return timestamps or cache headers. Standardization would help users assess reliability. |
| R6 | Secret or environment leakage | Mitigated by templates | Medium | `.env` is ignored and templates document secrets. CI secret scanning would add coverage. |
| R7 | Docker deployment overexposure | Requires operator review | Medium | Runtime uses Docker. Self-hosted network access and scanner backend placement are operator-controlled. |
| R8 | Dependency and supply-chain drift | Requires code review | Medium | Lockfile exists. Automated security checks would improve contributor workflow. |

## Prioritized Findings

### 1. Scanner and RECON features need explicit misuse-resistance guidance

Priority: High

The UI and documentation describe scanner and RECON workflows. These features are useful for authorized security work but require clear boundaries around acceptable use, target validation, rate limiting, logging, and self-hosting isolation.

Recommendation: Add documentation first, then follow with small code PRs that enforce server-side target validation and scanner-specific controls.

### 2. SSRF controls should be reviewed for complete route coverage

Priority: High

The repository includes `src/lib/ssrf-guard.ts`, which validates hostnames/IPs and wraps selected fetches. This is a strong foundation. The remaining question is coverage: every user-controlled URL, host, or scanner target should pass through an equivalent control.

Recommendation: Add tests around the shared SSRF guard and review all routes that accept URL, host, domain, IP, or target parameters.

### 3. API route hardening should be standardized

Priority: Medium

Many external fetches use `AbortSignal.timeout`, and API-wide middleware rate limiting exists. A consistent route-level pattern for timeouts, response size limits, cache behavior, and safe errors would reduce regression risk.

Recommendation: Add a small API fetch helper or route checklist after maintainers agree on desired behavior.

### 4. Feed data reliability should be explicit

Priority: Medium

Public feeds can be stale, malformed, unavailable, duplicated, or inaccurate. Users benefit from source attribution, freshness timestamps, and clear fallback behavior.

Recommendation: Standardize response metadata for feed source, fetched time, provider timestamp, cache policy, and fallback status.

### 5. Self-hosting hardening should be documented

Priority: Medium

Docker users control the network environment and any scanner backend. Documentation should warn against exposing scanner features publicly without validation and rate limits.

Recommendation: Add Docker hardening recommendations such as read-only filesystem, dropped capabilities, limited egress, private scanner network, and pinned image digests.

## Items Requiring Code Review

- Confirm whether an `/api/scanner` route exists in the current upstream branch, generated files, or a separate scanner backend repository.
- Confirm which routes accept user-controlled network targets and whether each uses `safeFetch`, `validateHost`, or equivalent validation.
- Confirm whether scanner target validation rejects localhost, private ranges, link-local ranges, cloud metadata, multicast, reserved ranges, and DNS rebinding attempts.
- Confirm whether route errors avoid leaking internal URLs, keys, stack traces, provider tokens, or backend details.
- Confirm whether response body sizes are bounded for external fetches.
- Confirm whether external feed text is always rendered as text or otherwise sanitized before display.
- Confirm whether self-hosted Docker deployment guidance matches the maintainers' supported operating model.

## Recommended Security Controls

- Shared target validation for all user-controlled network targets.
- SSRF-safe fetch wrapper for URL inspection and redirect-following behavior.
- Per-endpoint rate limits for scanner and expensive OSINT routes.
- Request timeouts and response size limits for outbound fetches.
- Safe error messages that do not expose internal hosts or secrets.
- Source attribution, fetched-at timestamps, and stale-data indicators for feeds.
- Dependency review, secret scanning, and lint/build CI.
- Docker hardening notes for self-hosted deployments.
- Tests for SSRF guard edge cases and unsafe target rejection.

## Suggested Follow-up PRs

1. Add unit tests for `src/lib/ssrf-guard.ts`.
2. Add or standardize scanner/recon target validation for every scanner dispatch path.
3. Add request size limits and timeouts to any API route missing them.
4. Add scanner-specific rate limiting and structured abuse logging.
5. Add source freshness metadata to feed responses.
6. Add GitHub Actions security checks.
7. Add Docker hardening guidance to `DOCKER.md`.

