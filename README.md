# Cybersecurity Portfolio

**Mikey | Entry-level security operations | Defensive cybersecurity**

I am learning security operations through a VMware home lab using Windows and Kali Linux, plus clearly labeled, fictional SOC case studies. This portfolio documents what I actually tested, the evidence I found, how I interpreted it, and what I would investigate next.

## Completed hands-on labs

| Lab | What I worked on |
|---|---|
| [001 - Linux authentication analysis](01-linux-authentication-analysis/README.md) | Generated and correlated a failed sudo authentication attempt and subsequent successful privilege use. |
| [002 - Windows event log analysis](02-windows-event-log-analysis/README.md) | Reviewed successful Windows logon events and compared service logon versus workstation unlock. |
| [003 - PowerShell Base64 encoding and safe decoding](03-powershell-investigation/README.md) | Encoded and decoded my own harmless `Get-Date` command without executing the decoded text. |
| [004 - Wireshark DNS packet capture](04-wireshark-dns-analysis/README.md) | Captured live DNS A/AAAA queries and responses, inspected the returned addresses, TTL and response timing. |
| [005 - Elastic Security SIEM and cron analysis](05-elastic-security-siem/README.md) | Connected Kali to Elastic, fixed Journald collection, and investigated a normal hourly cron job. |
| [006 - Linux PAM authentication log review](06-elastic-auth-event-review/README.md) | Investigated two XFCE screensaver `setuid failed` errors in Elastic; confirmed they did not prove failed logins. |
| [007 - Authentication event correlation and triage](07-authentication-event-correlation/README.md) | Correlated keyring and screensaver records, evaluated escalation criteria, and documented a likely benign disposition with evidence limitations. |
| [008 - Custom SIEM detection engineering and alert triage](08-custom-siem-detection/README.md) | Built a KQL rule, validated automated alerts, investigated sudo events, and tested alert suppression; live grouping remains unverified. |

## Real-world incident response

| Incident | What I worked on | Status |
|---|---|---|
| [IR-001 - Personal workstation compromise](incident-response/001-personal-workstation-compromise/README.md) | Network isolation, endpoint malware detection, account containment and Windows recovery. | Post-reset full scan: no threats found |

## Separate practice and simulated investigations

These are **not real customer security incidents** and were not performed in a professional SOC.

| Exercise | Type |
|---|---|
| [Suspicious PowerShell activity](soc-simulations/suspicious-powershell/README.md) | Fictional SOC training scenario; ongoing |
| [Account compromise and incident response](soc-simulations/account-compromise/README.md) | Fictional SOC training scenario |
| [Network diagnostics and packet inspection](network-diagnostics/README.md) | Guided exercises |

## Tools and environments

- **Hands-on:** VMware Workstation Pro, Windows PowerShell, Windows Event Viewer, Kali Linux, Linux `journalctl`, Elastic Security Cloud SIEM, Elastic Agent/Fleet, ES|QL, KQL, custom Elastic detection rules and alert triage, Wireshark, `nslookup`, basic network diagnostics.
- **Additional learning/practice:** Nmap, TCP/UDP, DNS, DHCP, IP addressing, logon events and process relationships.
- **Not yet claimed as hands-on:** Production SOC or EDR work. My Elastic SIEM work was performed in my own lab.

## Transferable experience

I have helped administer online communities, review moderation and command logs, investigate user reports, manage roles and permissions, and coordinate staff. This is community operations experience, **not professional IT or SOC employment**.

## Evidence and scope

Eight guided hands-on lab reports and one separate personal incident response report are included. The lab work was performed in my own environment; the lab reports do not claim a breach, detected malware, or production security experience. The real-world report documents observed endpoint detections separately from unverified claims of remote access. Screenshots from the exercises exist in my learning records but **have not yet been attached to these GitHub reports**. The summaries distinguish observed results from training discussion and simulation.

## Next steps

Add redacted original screenshots and, where available, packet captures; then validate live alert grouping with multiple matching source events, expand SIEM investigations, and practice case documentation.
