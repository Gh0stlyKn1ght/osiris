# Recommended Security Issue Drafts

These issue drafts are written as hardening opportunities. They should be adjusted by maintainers based on current code review and project priorities.

## 1. Add SSRF-safe target validation for scanner and RECON routes

Priority: High

Description:
Scanner and RECON workflows should validate user-controlled targets before making server-side requests or forwarding work to a scanner backend. The repository already includes SSRF guard logic for selected fetch paths; this issue tracks confirming complete coverage for scanner and RECON target dispatch.

Acceptance criteria:

- Identify every route that accepts a user-controlled URL, hostname, IP address, domain, or scanner target.
- Ensure scanner/recon targets reject localhost, private ranges, link-local ranges, cloud metadata, multicast, unspecified, and reserved ranges.
- Resolve hostnames server-side and reject unsafe DNS answers.
- Restrict accepted URL schemes to expected protocols.
- Add tests for accepted public targets and rejected unsafe targets.
- Return generic, user-safe error messages.

Suggested labels: `security`, `hardening`, `api`, `good first issue`

## 2. Add request timeouts and response size limits to API routes

Priority: Medium

Description:
Many API routes fetch public feeds or third-party lookup services. A consistent timeout and response size policy would reduce resource exhaustion risk and make route behavior easier to review.

Acceptance criteria:

- Inventory external fetches across `src/app/api/*`.
- Confirm each outbound request has an appropriate timeout.
- Add response size limits or streaming guards where practical.
- Standardize error responses for timeout and oversized-response cases.
- Avoid exposing internal provider details in user-facing errors.

Suggested labels: `security`, `reliability`, `api`

## 3. Add rate limiting to scanner and RECON endpoints

Priority: High

Description:
Scanner and RECON endpoints should have tighter limits than passive feed routes because they can trigger expensive work or network activity against user-selected targets.

Acceptance criteria:

- Identify scanner/recon endpoints and expensive OSINT routes.
- Add endpoint-specific per-client rate limits.
- Add lower limits or concurrency guards for deep scans and sweep workflows.
- Return `429` responses with safe retry guidance.
- Document the limits for self-hosted operators.

Suggested labels: `security`, `abuse-prevention`, `api`

## 4. Add source attribution and freshness timestamps to feed data

Priority: Medium

Description:
Public OSINT feeds can be stale, delayed, unavailable, or inaccurate. Responses should include source and freshness metadata where practical so users can assess reliability.

Acceptance criteria:

- Inventory feed-backed routes.
- Add consistent fields for source, fetched timestamp, provider timestamp when available, and stale/fallback status.
- Preserve existing response shape where possible.
- Update UI only where needed to expose freshness without clutter.
- Document source reliability expectations.

Suggested labels: `reliability`, `osint`, `data-quality`

## 5. Add GitHub Actions security checks

Priority: Medium

Description:
Automated checks can help contributors catch dependency, secret, lint, and build issues before review.

Acceptance criteria:

- Add CI for `npm run lint` and `npm run build`.
- Add dependency review or npm audit reporting suitable for the maintainer workflow.
- Add secret scanning guidance or an available secret scanning action.
- Keep checks lightweight enough for outside contributors.
- Document expected local verification commands.

Suggested labels: `ci`, `security`, `developer-experience`

## 6. Add Docker hardening recommendations

Priority: Medium

Description:
Self-hosted Docker deployments should document safer defaults and operator responsibilities, especially when scanner backends are configured.

Acceptance criteria:

- Document non-root runtime expectations.
- Recommend pinned image tags or digests for production.
- Document read-only filesystem, dropped capabilities, and restricted egress where compatible.
- Warn against exposing scanner backends directly to the public internet.
- Document secret handling and rotation for `SCANNER_KEY`.

Suggested labels: `security`, `docker`, `documentation`

## 7. Add external feed failure fallback behavior

Priority: Medium

Description:
External feeds may fail, rate limit, change format, or return stale data. Route behavior should make fallback and stale-data states explicit.

Acceptance criteria:

- Inventory feed-backed routes and their current fallback behavior.
- Standardize response metadata for provider failure, stale cache, or partial data.
- Avoid treating fallback data as fresh live intelligence.
- Add tests or fixtures for representative provider failures.
- Document expected behavior for unavailable feeds.

Suggested labels: `reliability`, `api`, `osint`

