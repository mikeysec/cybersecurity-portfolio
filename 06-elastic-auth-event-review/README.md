# Lab 006 — Elastic Security Authentication Log Review: XFCE Screensaver Errors

**Date:** December 22, 2026  
**Environment:** Kali Linux VM in VMware Workstation Pro; Elastic Security Cloud; System integration (`system.auth`)  
**Scope:** Hands-on review of real logs from my own computer, not a production incident.

## Goal

Search Linux authentication records for potential failures, read the messages, and decide whether the results actually show suspicious login attempts.

## Search performed

In Elastic Discover I queried my collected `system.auth` logs for messages containing `fail` or `Failed`:

```esql
FROM logs-*
| WHERE data_stream.dataset == "system.auth"
| WHERE message LIKE "*fail*" OR message LIKE "*Failed*"
| KEEP @timestamp, host.name, message
| SORT @timestamp DESC
| LIMIT 20
```

The search returned **two matching records**, both involving `xfce4-screensaver`.

## Evidence

| Displayed local time | Log message |
|---|---|
| 19:25:35.016 | `pam_unix(xfce4-screensaver:account): setuid failed: Operation not permitted` |
| 18:48:54.415 | `pam_unix(xfce4-screensaver:account): setuid failed: Operation not permitted` |

Both events came from the Kali lab environment.

## Interpretation

My initial observation was that the records did not look particularly suspicious because both were associated with the XFCE screensaver. Reviewing the full messages changed what the results meant.

The logs mention `setuid failed`, a permission-related operation associated with the screensaver's PAM account handling. They do **not** show `Failed password`, identify an incorrect password, or demonstrate that anyone tried to log in without authorization.

These records came back because the query matched the word `failed`. That did not make them failed-login incidents.

## Disposition

**Likely benign / permissions-related screensaver events.** No confirmed unauthorized access or password attack was found in these two messages. If the screen lock were malfunctioning, more troubleshooting would be needed, but this evidence alone does not justify a security escalation.

## What I learned

- Read full log messages instead of judging by a keyword.
- Know the difference between an authentication failure and a permissions error from an authentication-related application.
- Use timestamps, process names, and context to support a conclusion.
- Avoid reporting an attack or a false positive detection when no detection alert was actually raised; this was a manual log search.

## Evidence and limitations

The investigation was performed on actual Kali Linux events collected by Elastic Security. Screenshots were reviewed during the lab but **are not yet attached** to this GitHub report. No real attacker, malicious script, or production incident was identified.

See [Lab 005](../05-elastic-security-siem/README.md) for the SIEM setup, data collection troubleshooting, and the separate cron job investigation.
