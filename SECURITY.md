# Security Disclosures

We welcome responsible disclosure of real-world vulnerabilities affecting
StrayHound-operated systems.

## Reporting

Please email **security@strayhound.team**, encrypting your message with our
PGP key below. We will acknowledge receipt within 24 hours.

## PGP Key

- **Key file:** [`pgp-key.asc`](./pgp-key.asc)
- **Fingerprint:** `5C95 6E81 FB58 3EE2 0809  105E D129 2996 2C36 71AC`
- **UID:** `StrayHound Security Team <security@strayhound.team>`
- **Expires:** 2028-08-11

Always verify the fingerprint matches before encrypting sensitive reports.

## Scope

The following are in scope for vulnerability reports:

- `strayhound.team` and all subdomains
- The StrayHound platform (member dashboard, admin dashboard, public site)

Out of scope: third-party services we merely use (Discord, GitHub, Backblaze,
Resend, Cloudflare) — report those directly to the respective provider.

## Disclosure Policy

- **Acknowledgement:** we will confirm receipt of your report within 24 hours.
- **Response:** we aim to provide an initial assessment (valid / not valid,
  severity, rough timeline) within 5 business days.
- **Fix timeline:** we aim to resolve confirmed critical/high-severity issues
  within 30 days, and will keep you updated if that takes longer.
- **Coordinated disclosure:** please give us the chance to fix an issue before
  disclosing it publicly. We ask for 90 days from acknowledgement before
  public disclosure, and are happy to discuss timing case by case.
- **Safe harbor:** if you make a good-faith effort to follow this policy —
  avoid privacy violations, service disruption, and data destruction, and
  give us a reasonable window to fix the issue before disclosing — we will
  not pursue legal action against you for your research.
- **Recognition:** we don't currently run a paid bounty program, but are
  happy to credit reporters (with permission) once an issue is resolved.