# Encoded PowerShell investigation

**Status:** December 2026 | Completed guided training lab

## Objective
Practice defensive investigation and evidence-based security analysis.

## Environment
Windows; PowerShell; Base64 decoding.

## Investigation and findings
I decoded a suspicious encoded command without executing its payload. The decoded behavior indicated downloading a file and launching it. I identified the command line, IP addresses, surrounding commands and timestamps as evidence to collect. I wrote a short incident report recommending immediate escalation to Tier 2 for containment. The original payload and exact destination are not reproduced because they have not been verified for this write-up.

## Skills demonstrated and lessons learned
Safe static command analysis, download-and-execute behavior, evidence collection, and escalation.

## Evidence status
Narrative reconstructed from training records. Original screenshots and raw artifacts have not yet been attached or independently reviewed for publication.
