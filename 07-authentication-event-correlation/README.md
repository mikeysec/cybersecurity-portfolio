# Lab 007 — Linux Authentication Event Correlation and Triage

**Date:** December 30, 2026  
**Environment:** Kali Linux VM, VMware Workstation Pro, Elastic Security Cloud / Discover  
**Scope:** Guided analysis of genuine home-lab telemetry, with a simulated Tier 1 analyst role. Not a production SOC incident.  
**Assessment:** Low severity; likely benign; proposed closure subject to an applicable playbook and remaining evidence limitations.

## Objective

Investigate authentication-related messages, distinguish raw logs from detection alerts, correlate nearby events, and decide whether the available evidence warrants escalation.

## Search performed

With the Elastic Agent healthy, I searched the authentication dataset in Discover using ES|QL, with the time range set to the last 24 hours:

```esql
FROM logs-system.auth-*
| WHERE host.name == "kali"
| KEEP @timestamp, host.name, user.name, event.outcome, message
| SORT @timestamp DESC
| LIMIT 100
```

The displayed query returned six records. The `KEEP` clause restricted the displayed fields; a broader query without that clause was proposed to inspect additional metadata. The initial results contained no populated `user.name` or `event.outcome` values.

## Evidence and timeline

Times are as displayed in Discover on December 30, 2026. The following are the visible messages or abbreviated excerpts.

| Time | Observed message or activity |
|---|---|
| 11:29:18.039 | System monitoring a VMware virtual USB keyboard input device |
| 11:31:13.976 | `couldn't initialize slot with master password: The password or PIN is incorrect` |
| 11:31:13.977 | Same incorrect password or PIN message |
| 11:31:13.977 | `gkr-pam: unlocked login keyring` |
| 11:31:13.978 | `gkr-pam: unlocked login keyring` |
| 11:31:13.979 | `pam_unix(xfce4-screensaver:account): setuid failed` (abbreviated) |

Five closely related records appeared within three milliseconds on the same host. I reported that the records were associated with the same user during follow-up review; the initial screenshot does not independently establish the account identity. No source IP was identified during the review.

## Triage and reasoning

I initially interpreted the first two records as failed login attempts and recommended escalation. After reading the adjacent keyring and screensaver messages, I reconsidered that interpretation. A keyring unlock is not necessarily a successful workstation login, and an error initializing a credential slot does not establish a failed interactive login.

I proposed comparing the source IP against known legitimate activity and correlating the records with the user, process and session. An IP comparison would be useful for a remote authentication event, but local desktop authentication may not supply a source IP, and a matching IP alone would not prove authorization.

The timing and message context were more consistent with related local authentication or keyring activity than with two distinct manual password guesses. No unauthorized access was established. The precise responsible process and session were not conclusively correlated.

## Disposition and follow-up

- **Severity:** Low.
- **Classification:** Likely benign authentication-related activity; not confirmed malicious.
- **Proposed disposition:** Document and close as low-risk under an appropriate triage playbook; if the playbook requires stronger validation, retain the case for further investigation.
- **Follow-up:** Reassess if subsequent evidence shows abnormal frequency, unfamiliar remote access, unexplained successful authentication or other indicators of compromise.

The lab operator confirmed being active around the observed time, but the simulated corporate SOC assessment did not assume that personal knowledge was available to an analyst. The conclusion remains qualified because the underlying session was not independently established.

## Skills demonstrated

- ES|QL filtering, field selection, and chronological event review.
- Authentication and keyring message interpretation.
- Correlation of tightly clustered events.
- Distinguishing events from rule-generated alerts.
- Evidence-based severity and disposition decisions.
- Documenting missing telemetry and avoiding unsupported conclusions.

## Evidence limitations

This report summarizes real home-lab records reviewed in Discover. The original screenshots have not been attached to the public repository. No detection rule, source-IP attribution, process/session correlation, or confirmed security incident is claimed. The report is a lab exercise, not professional SOC employment.
