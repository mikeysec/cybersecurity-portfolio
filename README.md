# Cybersecurity Portfolio

**Michael ("Mikey") Hamilton | Entry-level security operations | Defensive cybersecurity**

I am learning security operations through a VMware home lab using Windows and Kali Linux, plus clearly labeled, fictional SOC case studies. This portfolio documents what I actually tested, the evidence I found, how I interpreted it, and what I would investigate next.

## Completed hands-on labs

| Lab | What I worked on |
|---|---|
| [001 - Linux authentication analysis](01-linux-authentication-analysis/README.md) | Generated and correlated a failed sudo authentication attempt and subsequent successful privilege use. |
| [002 - Windows event log analysis](02-windows-event-log-analysis/README.md) | Reviewed successful Windows logon events and compared service logon versus workstation unlock. |
| [003 - PowerShell Base64 encoding and safe decoding](03-powershell-investigation/README.md) | Encoded and decoded my own harmless `Get-Date` command without executing the decoded text. |
| [004 - Wireshark DNS packet capture](04-wireshark-dns-analysis/README.md) | Captured live DNS A/AAAA queries and responses, inspected the returned addresses, TTL and response timing. |

## Separate practice and simulated investigations

These are **not real customer security incidents** and were not performed in a professional SOC.

| Exercise | Type |
|---|---|
| [Suspicious PowerShell activity](05-soc-incident-simulation/README.md) | Fictional SOC training scenario; ongoing |
| [Account compromise and incident response](case-001-incident-response/README.md) | Fictional SOC training scenario |
| [Network diagnostics and packet inspection](network-diagnostics/README.md) | Guided exercises |

## Tools and environments

- **Hands-on:** VMware Workstation Pro, Windows PowerShell, Windows Event Viewer, Kali Linux, Linux `journalctl`, Wireshark, `nslookup`, basic network diagnostics.
- **Additional learning/practice:** Nmap, TCP/UDP, DNS, DHCP, IP addressing, logon events and process relationships.
- **Not yet claimed as hands-on:** SIEM deployment or production EDR work. These are next areas of study.

## Transferable experience

I have helped administer online communities, review moderation and command logs, investigate user reports, manage roles and permissions, and coordinate staff. This is community operations experience, **not professional IT or SOC employment**.

## Evidence and scope

Four guided hands-on lab reports are included. The lab work was performed in my own environment; the reports do not claim a breach, detected malware, or production security experience. Screenshots from the exercises exist in my learning records but **have not yet been attached to these GitHub reports**. The summaries distinguish observed results from training discussion and simulation.

## Next steps

Add redacted original screenshots and, where available, packet captures; then continue with SIEM log collection and independent alert investigations.
