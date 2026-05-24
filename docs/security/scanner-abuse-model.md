# Scanner Abuse Model

## Why Scanner and RECON Features Are Sensitive

Scanner and RECON features can cause OSIRIS or an attached backend to make network requests based on user input. Even when intended for legitimate research, these workflows can be abused to probe third-party systems, internal networks, or cloud metadata services.

This guidance applies to scanner-style routes, URL inspection, domain reconnaissance, IP lookups, sweep workflows, and any future endpoint that accepts a user-controlled network target.

## Abuse Cases

Potential abuse cases include:

- Scanning systems without authorization.
- Using a public OSIRIS deployment as an anonymous scanner.
- Targeting localhost or internal services from the server-side network.
- Enumerating private networks reachable from a self-hosted container.
- Triggering excessive requests to third-party lookup services.
- Sending malformed targets to bypass validation.
- Using redirects or DNS rebinding to reach private addresses after an initial public-looking request.
- Causing high memory usage through large upstream responses.

## SSRF Risks

SSRF can occur when server-side code fetches a URL, hostname, or IP address controlled by the user. Scanner and URL-inspection routes are high-risk because outbound requests are part of the expected feature behavior.

Recommended controls:

- Parse and normalize input server-side.
- Accept only expected schemes, usually `http` and `https` for URL fetches.
- Resolve hostnames before use.
- Reject unsafe literal IPs and unsafe DNS answers.
- Revalidate every redirect target.
- Use request timeouts and response size limits.
- Return generic rejection messages.

## Private Network Targeting Risks

Scanner features should reject targets in private or special-use ranges unless maintainers intentionally support a local-only deployment mode.

Recommended default rejections:

- `localhost`, `*.localhost`, and loopback hostnames.
- IPv4 loopback: `127.0.0.0/8`.
- IPv4 private ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- IPv4 link-local: `169.254.0.0/16`.
- Carrier-grade NAT: `100.64.0.0/10`.
- IPv4 multicast and reserved ranges.
- IPv6 loopback: `::1`.
- IPv6 unspecified: `::`.
- IPv6 unique-local: `fc00::/7`.
- IPv6 link-local: `fe80::/10`.
- IPv6 multicast: `ff00::/8`.
- Docker and internal hostnames such as `host.docker.internal`, `.local`, and `.internal`.

## Cloud Metadata Risks

Cloud metadata endpoints can expose credentials or instance details when reached from a cloud-hosted server. Scanner and URL-inspection routes should explicitly block:

- `169.254.169.254`.
- Hostnames documented by cloud providers for metadata access.
- Link-local ranges that include metadata services.
- Redirects or DNS answers that resolve to metadata ranges.

## DNS Rebinding Risks

DNS rebinding can make a hostname resolve to a safe public address during validation and then to a private address during use.

Recommended defenses:

- Resolve hostnames server-side immediately before use.
- Reject targets when any A or AAAA answer is unsafe.
- Revalidate redirect targets.
- Prefer IP pinning at the socket or connector layer for scanner backends that support it.
- Keep scanner backends isolated from sensitive networks.
- Avoid long-lived trust decisions based only on cached DNS answers.

## Recommended Target Validation Rules

Target validation should:

- Trim and normalize the raw input.
- Reject empty input and oversized input.
- Distinguish URL, hostname, domain, IPv4, and IPv6 input.
- Reject non-canonical IPv4 forms such as decimal, octal, hex, and shortened notation.
- Reject credentials in URLs.
- Restrict URL protocols to `http` and `https` unless a feature explicitly requires another scheme.
- Normalize hostnames to lower case and reject invalid hostname syntax.
- Resolve hostnames server-side and inspect every returned address.
- Reject localhost, private, link-local, multicast, unspecified, documentation, benchmarking, and reserved ranges.
- Return safe user-facing errors such as `Target is not allowed`.
- Log enough rejection context for maintainers without logging secrets.

## Recommended Rate Limiting and Logging

Scanner and RECON endpoints should have stricter controls than passive feed routes.

Recommended limits:

- Per-client request limit for scanner endpoints.
- Separate lower limits for expensive scan types.
- Short request timeouts.
- Maximum upstream response size.
- Concurrency limits for sweep-style operations.
- Audit logs for accepted and rejected scanner requests.

Recommended log fields:

- Timestamp.
- Route or scan type.
- Client identifier after trusted proxy normalization.
- Normalized target or target hash.
- Decision: accepted, rejected, timed out, or rate limited.
- Generic rejection reason category.

Do not log secrets, scanner shared keys, raw authorization headers, or full upstream response bodies.

## Safe Self-Hosting Guidance

Self-hosted users should:

- Keep `SCANNER_KEY` private and rotate it if exposed.
- Avoid exposing scanner endpoints directly to the public internet unless target validation and rate limits are enforced.
- Run scanner backends in a separate container or network segment.
- Limit scanner backend egress where possible.
- Prevent scanner backends from reaching cloud metadata endpoints and sensitive internal networks.
- Use pinned container images or reviewed source builds.
- Keep dependencies and base images updated.
- Place OSIRIS behind a trusted reverse proxy when exposing it publicly.
- Monitor scanner route usage for unexpected spikes or denied targets.

