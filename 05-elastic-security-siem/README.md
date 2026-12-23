# Lab 005 — Elastic Security SIEM Setup and Cron Investigation

**Date:** December 22, 2026  
**Environment:** Kali Linux 2026.3 in VMware Workstation Pro; Elastic Security Cloud trial; Elastic Agent 9.6.0  
**Scope:** Home lab using my own VM. Not a production SOC incident.

## Goal

Connect Kali to a working SIEM, verify Linux logs are being collected, and investigate a scheduled command found in those logs.

## Setting up Elastic Security

I created an Elastic Security cloud project, configured the System integration, and installed Elastic Agent on my Kali VM. Fleet reported the agent as **Healthy**.

When I first opened Discover, the results were mostly Elastic Agent health and status logs. I used an ES|QL query to group the available events by dataset and confirmed that I was not yet seeing Linux authentication and syslog events.

I checked the System integration's Journald settings. For this Kali-only policy, changing the input condition to `${host.platform} == "linux"` allowed the Linux auth and syslog inputs to run. After saving the policy, Discover began showing both `system.auth` and `system.syslog` records.

**What I learned:** A Healthy agent means it is reporting to Fleet, but it does not guarantee that the security datasets I want are arriving.

## ES|QL used

Count records by dataset:

```esql
FROM logs-*
| STATS event_count = COUNT(*) BY data_stream.dataset
| SORT event_count DESC
```

Find cron-related events:

```esql
FROM logs-*
| WHERE data_stream.dataset IN ("system.auth", "system.syslog")
| WHERE message LIKE "*cron*" OR message LIKE "*CRON*"
| KEEP @timestamp, host.name, message
| SORT @timestamp DESC
| LIMIT 30
```

## Investigation — Hourly cron activity

The logs included this root-level scheduled command:

```text
(root) CMD (cd / && run-parts --report /etc/cron.hourly)
```

I interpreted it as an automated command and checked what would actually run from the hourly cron directory instead of treating the root account as proof of a compromise.

In Kali I ran:

```bash
sudo run-parts --test /etc/cron.hourly
ls -la /etc/cron.hourly
```

The test returned no eligible scripts. The directory listing showed only a non-executable `.placeholder` file and the normal directory entries.

**Finding:** The command is consistent with routine hourly cron maintenance, and there were no eligible executable scripts in `/etc/cron.hourly` when I checked.

**Disposition:** Likely benign. I did not see evidence that this particular scheduled command executed malicious code. No escalation was indicated by these results alone.

## What I learned

- Identify the dataset before interpreting the logs.
- Use ES|QL to filter and sort actual collected events.
- A scheduled root session is not automatically suspicious.
- Check which command ran and what files it could execute.
- Support the final classification with evidence rather than assumptions.

## Evidence and limitations

I reviewed the real SIEM results and Kali terminal output during this session. Screenshots have **not yet been added to this repository**. I did not find malware, compromise a system, or examine a corporate environment.

A separate investigation of XFCE screensaver/PAM messages from the same session is documented in [Lab 006](../06-elastic-auth-event-review/README.md).
