# Windows event log analysis

**Status:** 2026-12-19 | Completed guided home lab

## Objective
Practice defensive investigation and evidence-based security analysis.

## Environment
Windows VM; Event Viewer; PowerShell.

## Investigation and findings
I examined Windows Security event 4624 and distinguished service logon (type 5, SYSTEM, services.exe) from workstation unlock (type 7). The unlock event at 10:29:34 used Negotiate and referenced `C:\Windows\System32\lsass.exe`; I confirmed that I had unlocked the workstation. I also studied event 4732 and local security group membership changes during training.

## Skills demonstrated and lessons learned
Logon types, authentication context, privilege changes and distinguishing expected activity from suspicious activity.

## Evidence status
Narrative reconstructed from training records. Original screenshots and raw artifacts have not yet been attached or independently reviewed for publication.
