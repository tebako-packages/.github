# Security Policy

This policy applies to every public repository in the **tebako-packages** organization: the payload feedstocks (`metanorma`, `xml2rfc`, `inkscape`, `pydata`, `fontist`, …), the toolkit lane, the `index` and `registry` repositories, and this community-health repo.

## Supported versions

Security fixes are issued for the **current release line** of each product and runtime factory (the latest `vX.Y.*` release on the repository's Releases page) and, where the tooling ABI allows, the immediately previous line. Older lines are supported on a best-effort basis; a fix is announced in the affected project's release notes and as an OSV advisory where applicable.

## Reporting a vulnerability

**Please do not open a public issue for an undisclosed vulnerability.**

Use GitHub's private vulnerability reporting on the affected repository:

1. Open the repository's **Security** tab → **Report a vulnerability**.
2. Include: affected repository and version (release tag and, where available, the artifact's `sha256` from its `.sha256` sidecar), a description, reproduction steps or proof-of-concept, impact assessment, and whether you are aware of active exploitation.

Private vulnerability reporting is enabled on every public repository in this organization. If you cannot use GitHub, open a minimal public issue asking the maintainers for a private channel, without disclosing any vulnerability details.

## What happens next

- **Acknowledgement** within 2 business days.
- **Triage** within 5 business days: severity (CVSS), affected artifacts and versions, and a remediation plan; we keep you informed through the private report.
- **Remediation**: fixes land in the affected repository's normal release chain; the advisory names the fixed versions and, where a workaround exists, the workaround.
- **Disclosure**: on agreement — or after 90 days, whichever comes first — we publish a coordinated advisory (GitHub Security Advisory and OSV where the ecosystem is public) and credit the reporter unless you prefer otherwise.
- **Actively exploited vulnerabilities**: we treat these as emergencies and follow the EU Cyber Resilience Act's 24-hour early-warning and 72-hour notification timeline in addition to our own disclosure process.

## Supply-chain evidence

Every release ships verifiable evidence that complements this process:

- per-artifact `sha256` sidecars and OpenPGP `.asc` signatures (plus the `.pqc.asc` post-quantum arm where enabled);
- CycloneDX 1.6 SBOMs for payloads and runtime artifacts, scanned against OSV;
- SLSA build provenance attestations and the reproducibility workflows;
- the vulnerability-handling process: `tamatebako/tebako` `docs/vulnerability-process.md` (scheduled SBOM → CVE scanning, rolling findings issues, advisories).

## Scope and safe harbour

Reports about vulnerabilities in this organization's code, build pipelines, release artifacts, or packaging metadata are in scope. Social engineering, denial-of-service against shared infrastructure, and physical attacks are out of scope. We will not pursue legal action against good-faith research that follows this policy and avoids privacy violations, data destruction, and service disruption.
