---
layout: default
title: NET 2220 – Integrated Windows and Linux Operational Handoff
permalink: /playbook/net2220-operational-handoff.html
---

# Operational Handoff of an Integrated Windows and Linux Environment

**Course:** NET 2220 – Server Management  
**Knowledge area:** Organizational Security  
**Project:** Windows Server 2022 and Amazon Linux 2023 on AWS EC2  
**Evidence:** Milestones 1–3 and fresh retests completed December 11, 2026

## Overview

This handoff covers the two servers I used throughout the project. It explains who can access the files, which services should be running, how the network access is controlled, and how to restore a backup if something goes wrong. My complete command output and fresh dated screenshots are in the private cumulative evidence record.

## 1. Environment summary

| Item | Linux | Windows |
|---|---|---|
| Server label | \`horner-linux\` | \`horner-windows\` |
| Operating system | Amazon Linux 2023 | Windows Server 2022 |
| EC2 instance type | \`t3.micro\` | \`t3.medium\` |
| AWS region | \`us-east-1\` | \`us-east-1\` |
| Availability Zone | \`us-east-1d\` | \`us-east-1d\` |
| Purpose | nginx website, local user roles, XFS storage and S3 backups | IIS website, Windows user roles, read-only Published share, NTFS storage and S3 backups |

Both EC2 instances were Running and passing their status checks at the December 11 inspection. The backups are stored privately in Amazon S3 under \`linux/\`, \`windows/\`, and \`onprem/\`. The S3 bucket is in \`us-east-1\`; its exact name is in the private course record, not this public page.

For a new lab session, I would start Learner Lab, confirm the instance names, status checks and current IP addresses, and then reconnect. The public IP addresses can change when an EC2 instance is restarted. I would not terminate the instances until the work has been graded.

## 2. Access matrix

| Account | Allowed access | Restricted access |
|---|---|---|
| Linux \`m1reader\` | Read \`/srv/courselab/published/notice.txt\` | Cannot create files in Published or list Working |
| Linux \`m1operator\` | Read Published and create or modify files in Working | Does not have administrator privileges |
| Linux \`m1retired\` | No normal account sign-in | Locked password and \`/sbin/nologin\` |
| Windows \`m1reader\` | Read Published locally and through the Published network share | Cannot write to Published or access Working |
| Windows \`m1operator\` | Read Published and change files in \`C:\CourseLab\Working\` | Cannot write through the Published share |
| Windows \`m1retired\` | Account is disabled | Fresh disabled-state check showed \`Enabled=False\` |

On Linux, \`m1readers\` has read access to Published and \`m1operators\` can write to Working. Published has mode \`2750\` and Working \`2770\`. On Windows, the \`M1-Readers\` group has read/execute access to Published, while \`M1-Operators\` has Modify on Working. The built-in Windows Administrator and Linux \`ec2-user\` with permitted \`sudo\` are used for authorized recovery.

The December 11 tests confirmed Linux reader and operator access, a blocked Linux retired-account shell, and Windows reader and operator permissions. The Windows retired account was verified disabled, but **a new rejected Windows sign-in was not captured**. I am not claiming that missing test happened.

## 3. Services and ports

| Service | Port | Normal check | Access control |
|---|---|---|---|
| Linux nginx website | TCP 80 | \`systemctl is-active nginx\`, \`curl http://localhost\` | AWS HTTP security-group source and Linux \`firewalld\` |
| Linux SSH | TCP 22 | \`systemctl is-active sshd\` | Approved SSH recovery access; do not remove during HTTP tests |
| Windows IIS / W3SVC | TCP 80 | \`Get-Service W3SVC\`, \`Invoke-WebRequest http://localhost\` | AWS HTTP security-group source and \`IIS-WebServerRole-HTTP-In-TCP\` Windows firewall rule |
| Windows RDP | TCP 3389 | Approved remote administration connection | Keep the RDP recovery rule in place during HTTP tests |
| Windows Published share / SMB | TCP 445 | Test read/write using \`m1reader\` and \`m1operator\` | Share and NTFS permissions; do not expose SMB publicly |

On December 11, both websites loaded from my computer when HTTP access was allowed. I then tested a controlled block and restored the access afterward. On Windows, the temporary \`NET2220-HTTP-Block-Test\` rule caused an HTTP timeout; I removed the temporary block, confirmed the IIS allow rule was enabled, and checked that W3SVC was Running and the website loaded again. On Linux, I temporarily removed \`http\` from the firewalld public zone. The site timed out, and it loaded again after \`http\` was restored. The final Linux check listed \`http\` and \`ssh\` and showed nginx and sshd active.

My earlier Milestone 2 network troubleshooting also showed why checking a server's **current** EC2 public address matters.

## 4. Backup and restore

The Linux EC2 server, Windows EC2 server, and local Linux VM all have separate S3 backup prefixes. The EC2 servers use their instance role rather than AWS keys stored in the scripts.

The full **Linux recovery runbook** and **Windows recovery runbook** are in the private Milestone 3 section of my cumulative Word record.

**Linux recovery procedure:**

1. Confirm the instance and identity with \`id; hostname; date -u\`.
2. Check the objects in the private bucket's \`linux/\` prefix with \`aws s3 ls\`.
3. Restore to a **new directory**, not over \`/srv/courselab\`. The December 11 destination was \`/srv/final-restore-20261211\`.
4. Run \`sha256sum\` on the original and restored \`published/notice.txt\` files and compare the full values.
5. Check nginx and the local HTTP response. If a restore fails, inspect local destination permissions before changing IAM or S3 settings.

**Windows recovery procedure:**

1. Confirm the server with \`whoami; hostname; Get-Date\`.
2. List objects from the private bucket's \`windows/\` prefix using the AWS Tools for PowerShell.
3. Restore into a separate folder. The December 11 destination was \`C:\FinalRestore20261211\`.
4. Compare \`Get-FileHash\` results for original and restored \`Published\notice.txt\`.
5. Verify the recovered paths and check the W3SVC service and website.

Both December 11 restores produced matching SHA-256 hashes. This is better proof than an upload/download message alone because it checks whether the contents match. In Milestone 3, one Linux restore failed when the account lacked permission to create a directory under \`/srv\`. The corrected command used authorized \`sudo\`, and the downloaded files were verified again. I did not have to widen the S3 permissions.

## 5. Monitoring and automation

| Script | Healthy result | Failure test | Recovery |
|---|---|---|---|
| \`~/m3_backup_and_check.sh\` | nginx and sshd active, storage checked, dated S3 backup, \`PASS\`, exit \`0\` | nginx stopped; script reported \`FAIL\`, exit \`1\` | nginx restarted and confirmed active |
| \`C:\Users\Administrator\m3_backup_and_check.ps1\` | W3SVC and LanmanServer running, C: and D: checked, dated S3 backup, \`PASS\`, exit \`0\` | W3SVC stopped; script reported \`FAIL\`, exit \`1\` | W3SVC restarted and confirmed Running |

The December 11 screenshots show both paths on both servers. The backup step still completed during the controlled stopped-service tests, but the script correctly marked the overall check as a failure.

For troubleshooting, I would check Linux \`systemctl\`, \`journalctl -u nginx\`, \`df\` and \`findmnt\`, or Windows \`Get-Service\`, Event Viewer and the disk volumes. CloudWatch CPU and network metrics can show unusual activity, but a graph alone does not prove what caused it. A prior Windows Event 4625 also showed a failed network login; it was not proof of a successful intrusion.

## 6. Limitations and next steps

| Limitation | Next step |
|---|---|
| Scripts verify backups and service checks, but do not automatically restore and compare file hashes | Run periodic restore/hash tests and save dated evidence |
| Training lab instances and public IP addresses can change | Check EC2 identity, status, current IPs and security-group sources each session |
| The Windows retired-account final evidence confirms \`Enabled=False\`, but not a new rejected login | Capture a fresh denied-login test if the instructor requires direct proof of that tenth retest |
| Lab recovery still depends on the administrator following the runbooks | Keep the scripts and recovery steps in the private handoff, and retest after configuration changes |

## 7. Non-technical manager summary

This project uses two training servers, one running Windows and one running Linux. They provide basic websites and a file-sharing area. The file permissions keep read-only users from changing information, while the network controls limit which connections can reach the websites. Files from both servers and a local computer are backed up to private cloud storage. I tested restoring files and checked that the recovered copies matched the originals. I also tested scripts that report when services are healthy or when something has stopped working. Backups still need an actual restore test from time to time, and an administrator needs to check the environment after any major change.

## AI use and verification

I used ChatGPT as a helper during the project, but I checked the results against the commands I ran.

- **Milestone 1:** I used it to understand Windows access-control entries such as \`RX\` and compared that explanation with actual reader allowed/denied tests. I did not use AI to make permission changes.
- **Milestone 2:** I used it to help with health-check scripts, then confirmed the real service, storage and port results. A Windows PowerShell script did not save correctly at first, so I used Notepad to create it.
- **Milestone 3:** I used it to extend those scripts with dated S3 backups and PASS/FAIL results. I verified both the healthy and stopped-service cases. The scripts do not store AWS credentials or automatically prove restore integrity.

An administrator is still responsible for approving changes, checking the original evidence, keeping credentials private, and verifying recovery instead of relying on an AI explanation alone.

## Peer review and handoff

I asked a classmate for feedback on the handoff, but **I did not receive peer feedback in time**. Because there was no response before the deadline, I did not make or claim any changes based on classmate feedback. The commands and outcomes described here were compared with the actual lab results. I cannot claim that another person completed a review.

## Evidence

These are selected earlier Milestone 3 screenshots already published in the Playbook. The full **fresh December 11** retest screenshots are kept in the private cumulative Word evidence record.

### Linux healthy automation check
![Linux automation PASS test](m3_linux_pass[1].png)

### Windows healthy automation check
![Windows automation PASS test](m3_windows_pass[1].png)

### Linux restored file hash verification
![Linux original and restored SHA-256 values](m3_linux_matching_hashes[1].png)

## Related NET 2220 artifacts

- [Milestone 1 – System Security](system-security.md)
- [Milestone 2 – Connection Security](connection-security.md)
- [Milestone 3 – Data Security](data-security.md)

The existing [Organizational Security SOC playbook](organizational-security.md) covers separate Cisco coursework and is not replaced by this server-administration handoff.
