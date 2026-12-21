# Lab 001 - Linux sudo authentication log analysis

**Date:** December 19, 2026  
**Type:** Hands-on, guided home lab  
**Environment:** Kali Linux VM, `sudo`, `journalctl`

## Goal
Generate a known unsuccessful authentication followed by successful privileged activity, then correlate the relevant journal events.

## Method
I intentionally entered an incorrect password for `sudo`, then authenticated successfully and ran `sudo whoami`.

I reviewed authentication-related records using:

```bash
sudo journalctl --since '5 minutes ago' --no-pager | grep -Ei 'sudo|authentication failure|incorrect password' | tail -n 20
```

## Observed evidence
- **13:20:27** - `pam_unix(sudo:auth)` reported a failed authentication.
- **13:20:39** - A subsequent sudo invocation of `/usr/bin/whoami` ran with root privileges, with a root session opening and closing.
- The records showed a local terminal `/dev/pts/0`; `rhost` was blank.

I linked these events to **my own controlled actions**, so I classified the sequence as expected local activity, not an intrusion. A blank `rhost` alone would not prove which human initiated the commands.

## Skills practiced
Linux authentication logging; sudo privilege use; timestamp correlation; reviewing evidence in context before escalating.

## Evidence scope
This was a benign test on my own Kali VM. Original terminal screenshots were captured during the exercise, but they are not yet uploaded to this GitHub report. No real account compromise is claimed.
