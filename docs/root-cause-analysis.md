# Root Cause Analysis: Zscaler DNS Misconfiguration Service Disruption

**Incident Reference:** INC0573342 (Possible Major Incident)
**Vendor Case Reference:** Zscaler Case #06178637
**Classification:** DNS / Proxy Configuration — Production Impact
**Status:** Resolved

---

## 1. Executive Summary

A scheduled Zscaler SIPA (Secure Internet and Private Access) testing session resulted in an unintended production DNS misconfiguration that disrupted client connectivity for approximately 4,000 users for roughly three and a half hours. The issue was traced to an AWS domain and wildcard entry added to the live ZT2 DNS Domain Inclusion profile during vendor testing, which had not been isolated from production. Security Engineering identified the root cause, executed a rollback, and confirmed full restoration. This document captures the timeline, root cause, remediation, and preventive controls implemented as a result.

## 2. Background

Zscaler support was engaged to assist with SIPA testing. During the session, configuration changes were applied directly within the production ZT2 application profile rather than an isolated test profile, including a new AWS domain inclusion entry and disabling of the Hide Logging Control setting on the Zscaler Client Connector.

## 3. Incident Timeline

See the [README timeline table](../README.md#timeline) for the full chronological breakdown from initial testing through org-wide all-clear.

## 4. Root Cause

The AWS domain entry, applied with a wildcard, caused partial domain inclusion behavior under the ZT2 DNS profile. This produced split-DNS resolution: traffic for the newly included domain was routed through Zscaler, while resolution for internal corporate domains broke for affected clients, surfacing as "client unable to find policy" errors. The absence of a dedicated, isolated test profile meant the vendor's testing activity directly impacted the production user base.

## 5. Detection

The issue was detected operationally — via a spike in service desk tickets reporting client connectivity errors — rather than through proactive monitoring. This gap is addressed in the preventive actions below.

## 6. Remediation

1. Removed the AWS domain and wildcard entry from the ZT2 DNS Domain Inclusion list.
2. Re-enabled Hide Logging Control on the Zscaler Client Connector.
3. Triggered and confirmed ZIA policy propagation to all affected endpoints (propagation window: 30 minutes to 2 hours per Zscaler guidance).
4. Validated restoration through service desk callback confirmation and direct on-site checks.

## 7. Preventive Actions

| Action | Owner | Outcome |
|---|---|---|
| Require isolated test app profile for all future vendor-guided testing | Security Engineering | Implemented |
| Update Change-Control SOP to mandate manager review/approval for DNS or app profile changes | Security Engineering | Implemented |
| Full configuration health check of ZT2 DNS Domain Inclusion / app profiles | Security Engineering | Completed, no residual entries found |
| Escalate vendor testing process gap to Zscaler account management | Security Engineering | Escalated to support rep's manager |

## 8. Lessons Learned

- Vendor-guided changes must always be executed in an environment isolated from production, regardless of the vendor's assurances.
- Logging controls (e.g., Hide Logging Control) should be treated as production-sensitive settings requiring the same change discipline as routing/policy changes.
- Faster detection requires proactive DNS resolution monitoring rather than relying solely on inbound ticket volume as a signal.
