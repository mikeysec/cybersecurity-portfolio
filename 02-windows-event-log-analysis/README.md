# Lab 002 - Windows event log analysis

**Date:** December 19, 2026  
**Type:** Hands-on, guided practice  
**Environment:** Windows Event Viewer, Security log

## Goal
Learn to interpret successful Windows logon events using the event type, account, process and personal activity context instead of treating all successful logons as suspicious.

## What I investigated
I opened Windows Event Viewer and reviewed **Security Event ID 4624**.

**Service logon:** A logon with **Type 5** for `SYSTEM`, associated with `C:\Windows\System32\services.exe`. This matched typical service-related Windows activity.

**Workstation unlock:** A logon with **Type 7** around **10:29:34**, associated with my account, the `Negotiate` authentication package, and `C:\Windows\System32\lsass.exe`. I verified that I had unlocked the computer at about that time. The account address and other personal details have been omitted from this report.

I also studied the meaning of **Event ID 4732** during separate training exercises about membership in local security groups; I did **not** perform that privileged group change as part of this Windows logon lab.

## What I learned
- Event 4624 records a successful logon, but **does not by itself prove an attack**.
- Logon Type 5 is a service logon; Type 7 is an unlock.
- Account identity, process information and expected user activity are needed to interpret these events.
- A process name or logon event should not be treated as malicious in isolation.

## Evidence and limitations
I captured screenshots and recorded the visible log fields during the exercise. Original screenshots are **not yet uploaded to this repository**. Only a process-path crop was available as direct screenshot evidence in the training record; the rest of the listed event fields were recorded during the exercise. This report does not claim unauthorized access or an actual security incident.
