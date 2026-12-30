# Lab 008 — Custom SIEM Detection Engineering and Alert Triage

**Date:** December 30, 2026  
**Environment:** Kali Linux VM, VMware Workstation Pro, Elastic Security Cloud, Elastic Agent, Linux System integration  
**Scope:** Guided detection configuration and a controlled hands-on home-lab test, followed by a simulated Tier 1 analyst investigation.  
**Status:** Detection created, enabled and validated; alert suppression and tuning are pending.

## Objective

Create a custom detection that automatically alerts on Linux authentication failure messages, validate it against real lab telemetry, and investigate the resulting alerts rather than relying on the rule name alone.

## Detection configuration

| Setting | Value |
|---|---|
| Rule name | Linux Authentication Failure Detection |
| Rule type | Custom query |
| Index pattern | `logs-system.auth-*` |
| Query language | KQL |
| Default severity | Low |
| Default risk score | 21 |
| MITRE ATT&CK | Credential Access (TA0006), tactic-level context only |
| Alert suppression | Not configured for initial test |
| Automated response | None configured |

The following KQL was used in the guided rule configuration:

```kql
host.name: "kali" AND (message: "authentication failure" OR message: "incorrect password attempts" OR message: "Failed password")
```

The intended lab schedule was one minute between executions with one minute of additional look-back. The final saved schedule was not independently verified. This rule is intentionally scoped to the lab host. It is a message-based detector, not a validated brute-force detector; one failure alone does not establish credential abuse. The tactic mapping identifies a possible investigative context rather than proving an ATT&CK technique.

### Analyst guidance

I configured a setup guide and investigation guide covering:
- Healthy Elastic Agent and Linux authentication log collection.
- Identification of affected host, account, process and source IP when available.
- Review of original events, frequency, related authentication outcomes and normal activity.
- Evidence-based classification, documentation and escalation under the relevant playbook.

Expected benign triggers include legitimate password mistakes, authorized tests and applications using outdated credentials.

## Controlled validation

I enabled the custom rule and generated a controlled sudo authentication test in my own Kali VM. The final test used:

```bash
sudo -k whoami
```

The test procedure deliberately includes an incorrect password entry, then allows the authorized user to complete authentication. The command itself is harmless.

During initial testing, I did not immediately see the expected alerts. I checked the authentication data in Discover, refreshed the search, and verified that sudo events were being ingested. Some earlier records were successful sudo sessions or unrelated desktop authentication activity, not matching failures. I repeated the controlled test and checked the Alerts view.

**Observed result:** Two alerts appeared under the custom rule with Low severity and risk score 21. This validates alert generation in the lab; it does not establish production detection coverage or precision.

## Alert investigation

I reviewed the two alerts independently and recorded the following findings:

| Field | Finding |
|---|---|
| Host | `kali` |
| Account | `kali` |
| Process | `sudo` |
| Alert timestamps (as displayed) | 12:08:24.162 and 12:08:24.168 |
| Alert categories reported in review | One process-related event and one authentication event |
| Initial severity | Low |
| Initial classification | Undetermined |
| Initial disposition | Continue investigating |

The matching host, user and process, together with the six-millisecond difference in displayed alert timestamps, suggested the alerts might correspond to one authentication attempt. I proposed comparing process IDs or network endpoints. No process IDs were available in my review, and source/destination IP addresses may not be applicable to local sudo authentication. Without original event identifiers or independently confirmed source-event timestamps, the relationship remains an inference.

### Pivot from alerts to raw logs

I queried the underlying authentication telemetry rather than assuming that the detection's Alerts view contained successful activity:

```esql
FROM logs-system.auth-*
| WHERE host.name == "kali"
| WHERE message LIKE "*sudo*"
| KEEP @timestamp, user.name, event.outcome, message
| SORT @timestamp DESC
| LIMIT 50
```

| Displayed local time | Observation |
|---|---|
| 12:08:02.243 | Root session opened |
| 12:08:02.246 | Root session closed |
| 12:08:24.162 | First alert |
| 12:08:24.168 | Second alert |

The reviewed root session preceded the displayed alert times. I did not identify a later successful authentication in the queried logs. Alert timestamps may reflect rule execution rather than the original activity, so this timeline does not conclusively establish the sequence of the underlying source events. The test operator knew the activity was controlled, but the simulated analyst assessment did not assume that knowledge.

## Disposition

- **Severity:** Low.
- **Classification:** Likely benign, with authorization and exact event correlation not independently established.
- **Recommended action:** Document and close if permitted by the applicable low-risk triage playbook; otherwise perform the required additional verification.
- **Reasoning:** The available indicators were consistent with a local authentication failure, potentially represented by two related records. No additional suspicious activity or subsequent successful unauthorized authentication was established in the reviewed telemetry. Alert volume alone is not a sufficient reason for closure.
- **Reassessment criteria:** Abnormal failure frequency, unexplained successful authentication, unfamiliar remote sources, or other suspicious activity.

## Next iteration — pending validation

Evaluate whether the two alerts are redundant at the source-event level, then test alert suppression or alternative query logic. Compare alert counts before and after tuning and ensure that distinct authentication attempts remain visible. No suppression configuration or improved detection performance is claimed yet.

## Skills demonstrated

- Custom KQL detection rule configuration in Elastic Security.
- Severity, risk scoring, tactic-level mapping and investigation guidance.
- Controlled detection testing and ingestion troubleshooting.
- Alert review, ES|QL queries, event correlation and triage decisions.
- Evidence-based documentation of uncertainty and limitations.

## Evidence and limitations

The lab used genuine telemetry and alerts from a personally controlled environment. The two alert results were visible in the Elastic Alerts page and the additional findings were reported during the investigation. Original screenshots and exported rule definitions have not yet been attached to this public report. Exact original event messages, process IDs, and source event identifiers were not retained in the written report. The exercise was guided, and no production SOC experience, real compromise, or complete brute-force detection capability is claimed.
