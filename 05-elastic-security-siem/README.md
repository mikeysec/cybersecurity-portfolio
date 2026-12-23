# Lab 005 — Elastic Security SIEM: Kali Linux Log Collection and Triage

**Date:** December 22, 2026  
**Environment:** Kali Linux 2026.3 (VMware Workstation Pro), Elastic Security Cloud (trial), Elastic Agent 9.6.0  
**Type:** Hands-on home lab using logs from my own VM, not a production SOC

## Goal

Get real Linux logs into a SIEM and use the evidence to investigate routine scheduled activity and possible authentication failures.

## Setup and collection

I created an Elastic Security cloud project and enrolled an Elastic Agent on my Kali Linux VM. Fleet showed the agent as **Healthy**.

At first, Discover only returned Elastic Agent telemetry. I checked the System integration policy and found that the default Journald input condition did not appear to match my Kali setup. I changed the Journald condition to `${host.platform} == "linux"`, with the Linux authentication and syslog streams enabled.

After saving the policy, Discover showed both `system.auth` and `system.syslog` events. I verified this rather than assuming that a Healthy agent meant the security logs were collecting.

## Searches used

**Check which datasets are arriving:**

```esql
FROM logs-*
| STATS event_count = COUNT(*) BY data_stream.dataset
| SORT event_count DESC
```

**Review authentication messages:**

```esql
FROM logs-*
| WHERE data_stream.dataset == "system.auth"
| KEEP @timestamp, message, event.action
| SORT @timestamp DESC
| LIMIT 20
```

**Find cron-related log messages:**

```esql
FROM logs-*
| WHERE data_stream.dataset IN ("system.auth", "system.syslog")
| WHERE message LIKE "*cron*" OR message LIKE "*CRON*"
| KEEP @timestamp, host.name, message
| SORT @timestamp DESC
| LIMIT 30
```

**Look for possible failed authentication messages:**

```esql
FROM logs-*
| WHERE data_stream.dataset == "system.auth"
| WHERE message LIKE "*fail*" OR message LIKE "*Failed*"
| KEEP @timestamp, host.name, message
| SORT @timestamp DESC
| LIMIT 20
```

## Investigation A — Hourly cron activity

In the collected logs, I identified this scheduled command running as root:

```text
(root) CMD (cd / && run-parts --report /etc/cron.hourly)
```

My first assessment was that it looked like a normal automated maintenance task. I checked what scripts the job would execute rather than assuming root activity meant malicious activity.

On Kali, I ran:

```bash
sudo run-parts --test /etc/cron.hourly
ls -la /etc/cron.hourly
```

The test command returned no eligible scripts. The directory listing showed a non-executable `.placeholder` file and no executable hourly scripts.

**Disposition:** Likely benign scheduled maintenance. I did not find evidence of a malicious command in this specific job. I did not need to escalate based on what I observed.

## Investigation B — Authentication search results

I searched the `system.auth` dataset for messages containing `fail` or `Failed`. The search returned two events from host `kali` on December 22, 2026:

| Local log time | Message |
|---|---|
| 19:25:35.016 | `pam_unix(xfce4-screensaver:account): setuid failed: Operation not permitted` |
| 18:48:54.415 | `pam_unix(xfce4-screensaver:account): setuid failed: Operation not permitted` |

Both events involved the XFCE screensaver's PAM account check. The word `failed` appeared in the message, but it referred to a `setuid` permission-related operation. The messages did **not** state that a password was incorrect or prove an unauthorized login attempt.

**Disposition:** Likely benign screensaver/PAM permission-related errors. Not confirmed failed logins or a security incident. Additional troubleshooting would be needed if the screen lock were not working correctly.

## What I learned

- A Healthy endpoint agent doesn't automatically prove the right logs are being collected.
- I can use ES|QL to search, filter, sort, and group real SIEM events.
- Repeated privileged activity can be normal, but I should check the actual command before deciding.
- A text search for `fail` can return application or permission errors that aren't failed logins.
- My conclusions need to match the evidence, including when the correct result is **no confirmed threat**.

## Evidence and limits

These were real results from my own Kali VM and Elastic Security trial. The screenshots were reviewed during the lab but are **not uploaded to this repository yet**. Any future screenshots or command lines must be checked for enrollment tokens, cloud URLs, and other credentials before publishing.

I did not find evidence of a compromised machine, execute malware, or investigate a production environment. Separate hypothetical SOC scenarios are documented elsewhere in this portfolio.
