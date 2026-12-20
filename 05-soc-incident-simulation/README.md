# SOC incident simulation: suspicious PowerShell execution

**Status:** 2026-12-20 | In progress; simulated evidence

## Objective
Practice defensive investigation and evidence-based security analysis.

## Environment
Scenario-based training; no real organization or endpoint was affected.

## Investigation and findings
Initial alert: FINANCE-PC-07, user j.smith, WINWORD.EXE launching powershell.exe, outbound HTTPS, detection without prevention. I proposed reviewing the command line, timestamps, surrounding activity, destination IP and other affected endpoints. I recommended escalation and wrote an incident report.

Additional simulated evidence: Event 4104 at 12:42:18 PM, download and confirmed execution of report.exe, destination 203.0.113.45 (reserved example address). I raised the proposed severity to High and recognized that execution alone does not prove malware infection. I recommended containment and preservation of evidence. After feedback, I identified approved IT tickets as useful authorization context and learned to distinguish network isolation from shutdown, and observable indicators from suspicious behavior.

Further simulated evidence included a Run-key entry and recurring 60-second connections. Registry persistence and possible C2 beaconing were introduced; independent analysis of this stage is pending.

## Skills demonstrated and lessons learned
Alert triage, process relationships, evidence-based reporting, escalation, authorization verification and containment reasoning.

## Evidence status
Narrative reconstructed from training records. Original screenshots and raw artifacts have not yet been attached or independently reviewed for publication.
