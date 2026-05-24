# Security Policy

## Supported Versions

OSIRIS is currently developed from the active `main` branch. Security fixes should target `main` unless the maintainers document a release branch or long-term support policy.

Self-hosted users should run the latest trusted release, tag, or commit that has been reviewed for their deployment. Container users should prefer pinned image digests for production environments.

## Reporting a Vulnerability

Please report security issues in a way that gives maintainers enough detail to reproduce and triage the concern without exposing users to unnecessary risk.

Recommended report contents:

- Affected route, component, feature, or deployment mode.
- Steps to reproduce using a local or authorized test target.
- Expected impact and any known limitations.
- Relevant logs, screenshots, request examples, or proof of concept details.
- Whether the issue affects the public demo, self-hosted deployments, or both.

If GitHub private vulnerability reporting is enabled for this repository, use that channel for sensitive reports. If it is not available, open a minimal public issue that asks for a private maintainer contact path and avoid posting exploit details, secrets, or live target data.

## Security Scope

Security reports are in scope when they affect OSIRIS application code, deployment configuration, or documented operation. Examples include:

- Server-side request forgery (SSRF) or unsafe server-side fetching.
- Scanner or RECON functionality that can be abused against unauthorized targets.
- API route hardening issues such as missing validation, excessive response sizes, missing timeouts, or weak rate limits.
- Exposure of secrets, API keys, tokens, environment files, or scanner shared secrets.
- Dependency, build pipeline, Docker, or supply-chain concerns.
- Cross-site scripting, injection, authorization bypass, or unsafe rendering of external feed content.
- Security-sensitive behavior in the public OSINT feed ingestion and display paths.

## Out of Scope

The following are generally out of scope unless they demonstrate a concrete issue in OSIRIS:

- Attacks against third-party data providers, public feeds, or scanner backends not maintained here.
- Inaccurate, delayed, stale, or unavailable public OSINT data when no OSIRIS security impact is shown.
- Reports based only on automated scanner output without a reproducible finding.
- Denial-of-service testing against public deployments without prior maintainer approval.
- Social engineering, credential stuffing, spam, or attacks against project maintainers.
- Scanning or probing public targets without authorization.

## Responsible Use

OSIRIS is intended for situational awareness, research, education, and authorized security work. Users are responsible for complying with applicable laws, provider terms, and organizational policies.

Do not use OSIRIS to target systems you do not own or have explicit permission to test. Do not use the RECON or scanner-related features for unauthorized enumeration, vulnerability discovery, exploitation, harassment, or denial of service.

## Scanner and RECON Misuse Warning

Scanner and RECON features are security-sensitive because they can cause OSIRIS or an attached backend to make network requests based on user input. These features should be treated as potentially abusable even when they are intended for legitimate research.

Recommended operating expectations:

- Validate user-controlled targets before scanner requests are sent.
- Block localhost, private networks, link-local ranges, metadata services, multicast, and reserved addresses.
- Restrict accepted protocols to expected schemes such as `http` and `https` where URLs are supported.
- Apply request timeouts, response size limits, rate limits, and logging.
- Keep `SCANNER_KEY` secret and rotate it if exposed.
- Run scanner backends in isolated networks with least privilege.

## Maintainer Triage Notes

When handling a report, maintainers may want to confirm:

- Whether the issue is reachable in the current `main` branch.
- Whether it affects the hosted demo, self-hosted Docker deployments, or only custom scanner backends.
- Whether existing controls such as `src/lib/ssrf-guard.ts`, per-route validation, middleware rate limits, or Docker isolation already mitigate the issue.
- Whether the proposed fix can be split into a small documentation PR and a follow-up code PR.

