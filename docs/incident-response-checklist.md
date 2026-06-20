# DNS / Proxy Change Incident Response Checklist

A generalized checklist derived from handling the Zscaler DNS misconfiguration incident — intended for triaging connectivity-impacting DNS or proxy policy changes.

## Immediate Triage (0–15 min)

- [ ] Confirm scope: how many users/sites affected, is it growing?
- [ ] Check for any change activity in the last 60 minutes (vendor sessions, scheduled changes, recent tickets)
- [ ] Identify the specific error signature reported by users (e.g., "client unable to find policy")
- [ ] Open/confirm a Major Incident ticket if scope and growth rate warrant it

## Diagnosis (15–40 min)

- [ ] Pull current DNS/domain inclusion configuration for the affected app profile
- [ ] Compare against last known-good configuration / change log
- [ ] Check for partial or wildcard domain entries that could cause split routing behavior
- [ ] Confirm whether any vendor support session is active or recently concluded

## Containment & Rollback

- [ ] Remove or revert the suspect configuration entry
- [ ] Re-confirm any dependent settings (e.g., logging controls) are restored to baseline
- [ ] Trigger policy propagation / push to affected endpoints
- [ ] Track propagation against vendor-stated SLA window

## Validation

- [ ] Confirm resolution via service desk ticket volume trend
- [ ] Spot-check directly with a sample of affected endpoints/sites
- [ ] Hold for a stabilization window before declaring all-clear

## Communication

- [ ] Initial notification once Major Incident is confirmed
- [ ] Status update at meaningful milestones (root cause identified, rollback in progress, restored)
- [ ] Org-wide all-clear once validation is complete

## Post-Incident

- [ ] Draft formal RCA within agreed SLA
- [ ] Identify whether a dedicated test/isolation environment would have prevented the impact
- [ ] Review change-control process for the affected change type
- [ ] Escalate any vendor process gaps to account management
