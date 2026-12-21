# Lab 003 - PowerShell Base64 encoding and safe decoding

**Date:** December 20, 2026  
**Type:** Hands-on, guided exercise using a harmless command  
**Environment:** Windows PowerShell 5.1

## Goal
Learn how a PowerShell command is Base64-encoded for `-EncodedCommand`, and how to recover the original text **without executing the decoded command**.

## What I did
I chose the benign command `Get-Date`. Windows PowerShell's `-EncodedCommand` expects Base64 of UTF-16LE text, so I encoded the command as follows:

```powershell
$command = "Get-Date"
$encoded = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($command))
$encoded
```

**Base64 output:**

```text
RwBlAHQALQBEAGEAdABlAA==
```

I then decoded the string **as text**, not as a command to execute:

```powershell
[Text.Encoding]::Unicode.GetString([Convert]::FromBase64String($encoded))
```

**Decoded output:** `Get-Date`.

I also pasted the known Base64 string into a fresh `$encoded` assignment and decoded it again. I initially made bracket/typing errors, corrected them, and verified the expected result.

## What I learned
- Base64 encoding can obscure the readable command line, but it is **not encryption**.
- Decoding a command as text is different from running it.
- The presence of `-EncodedCommand` is worth investigating, but is not proof of malware.
- In a SOC investigation I would correlate the decoded instructions with the parent process, user, timestamps, and any actual process/network events.

## Scope and evidence
This was a controlled exercise **with my own `Get-Date` command**. I did not run, download, or investigate real malware, and I did not inspect an actual EDR alert. Separate fictional SOC case studies cover possible download-and-execute behavior.

The terminal screenshots were captured during the exercise and redacted locally; they have not yet been uploaded to this GitHub repository.
