# Zscaler DNS Incident — Root Cause Analysis

Incident response and formal RCA for a DNS misconfiguration that caused a major service disruption during scheduled Zscaler SIPA testing, escalated to the CISO and affecting approximately 4,000 users.

## Summary

During a vendor-guided Zscaler SIPA testing session, an AWS domain (with wildcard) was added under DNS Domain Inclusion in the production ZT2 app profile, and Hide Logging Control was disabled on the Zscaler Client Connector. The change was not isolated from production, causing split-DNS behavior that broke client connectivity for a large portion of the user base within roughly 20 minutes. I helped identify the root cause, drove the rollback, and authored the post-incident RCA.

## Impact

- **~4,000 users** affected
- **Possible Major Incident** declared (INC0573342)
- **CISO-level escalation**
- Full resolution communicated org-wide within ~3.5 hours of initial report

## Timeline

| Time | Event |
|---|---|
| ~12:00 PM | SIPA testing session conducted with Zscaler support. AWS domain + wildcard added under ZT2 DNS Domain Inclusion; Hide Logging Control disabled on ZCC. |
| ~12:22 PM | Possible Major Incident raised — multiple users reporting client unable to find policy errors. |
| ~12:40 PM | Security Engineering identifies domain inclusion change as root cause; entries removed, rollback initiated. |
| 12:40 PM – 2:00 PM | Zscaler policy propagation across endpoints in progress. |
| ~1:52 PM | Zscaler support issues written confirmation that the domain/wildcard had not been removed post-testing. |
| 2:00 PM – 3:00 PM | Inbound call volume to service desk declining; recovery confirmed in progress. |
| ~3:30 PM | Organization-wide all-clear communication sent. |

## Root Cause

Partial domain inclusion under the ZT2 DNS profile caused split-DNS behavior — only specific domains were routed through Zscaler, while internal corporate domains failed to resolve correctly. No isolated test profile existed to separate the vendor's testing activity from the live production environment.

## Remedial Actions

- Removed the AWS domain and wildcard entry from ZT2 DNS Domain Inclusion
- Re-enabled Hide Logging Control on the Zscaler Client Connector
- Confirmed ZIA policy propagation to all affected endpoints
- Verified service restoration via service desk callbacks and on-site confirmation

## Follow-Up / Preventive Actions

- Established requirement for a dedicated, isolated test app profile for any future vendor-guided testing
- Updated the Change-Control SOP for Zscaler policy changes to require mandatory manager review/approval before any DNS or app profile change reaches production
- Conducted a full health check of all ZT2 DNS Domain Inclusion and app profile configurations to rule out residual misconfigurations
- Escalated the vendor testing procedure gap to the Zscaler support rep's manager for review on their end

## Repo Contents

- [`docs/root-cause-analysis.md`](./docs/root-cause-analysis.md) — full formal RCA write-up
- [`docs/incident-response-checklist.md`](./docs/incident-response-checklist.md) — generalized DNS/proxy incident response checklist derived from this incident

## Tools & References

Zscaler ZIA / ZCC, ServiceNow (incident tracking), Fujitsu Service Desk
Internal references: Zscaler Case #06178637, Incident #INC0573342
