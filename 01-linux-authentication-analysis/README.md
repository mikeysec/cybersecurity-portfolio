# Linux authentication log analysis

**Status:** 2026-12-19 | Completed guided home lab

## Objective
Practice defensive investigation and evidence-based security analysis.

## Environment
Kali Linux VM; journalctl; sudo.

## Investigation and findings
I deliberately entered an incorrect sudo password, then successfully ran `sudo whoami`. I reviewed authentication records with:

```bash
sudo journalctl --since '5 minutes ago' --no-pager | grep -Ei 'sudo|authentication failure|incorrect password' | tail -n 20
```

The logs recorded a `pam_unix(sudo:auth)` failure at 13:20:27 and a root session associated with `/usr/bin/whoami` at 13:20:39. The terminal was `/dev/pts/0` and `rhost` was empty. I correlated the events with my controlled actions and assessed them as expected local activity.

## Skills demonstrated and lessons learned
Authentication failure versus successful privilege use; timestamp correlation; contextual validation before escalation.

## Evidence status
Narrative reconstructed from training records. Original screenshots and raw artifacts have not yet been attached or independently reviewed for publication.
