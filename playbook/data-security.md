---
layout: default
title: Hybrid Backup and Verified Recovery to Amazon S3
permalink: /playbook/data-security.html
---

# Hybrid Backup and Verified Recovery to Amazon S3

## Overview

For Milestone 3, I used my Linux EC2 server, Windows EC2 server, and a Linux virtual machine on my computer to back up files to Amazon S3. My goal was to make sure all three backups worked and that I could actually restore the files if something went wrong.

**Knowledge Area:** Data Security  
**Concepts:** Availability, Integrity, Risk, and Responsible AI.

## What I Did

I created a private S3 bucket and kept public access blocked. I backed up the course files from Amazon Linux 2023 into `linux/` and Windows Server 2022 into `windows/`. I also used my local Linux virtual machine in VirtualBox to create `record.txt` and upload it into `onprem/`.

The EC2 servers used an AWS IAM role instead of stored access keys. For my local VM, I used a temporary AWS CLI profile to access the same bucket. I kept all three sources in separate folders so I could tell which files came from each machine.

## Backup and Restore Verification

After uploading the files, I restored each source to a different location instead of copying over the originals.

- **Linux EC2:** I restored the files into `/srv/restore-test` and checked the original and restored `published/notice.txt` files using `sha256sum`. Both hashes matched.
- **Windows EC2:** I restored the backup into `C:\RestoreTest`. I checked `Published\notice.txt` and `Working\draft.txt` with `Get-FileHash`. Both restored files matched their originals.
- **Local Linux VM:** I saved the SHA-256 hash for `record.txt` before uploading it. I restored the S3 backup onto Linux EC2 under `/srv/restore-onprem` and confirmed that its hash matched the original VM file.

A successful copy message tells me the transfer completed, but matching SHA-256 hashes give me stronger evidence that the restored files have the same contents as the originals. Keeping `linux/`, `windows/`, and `onprem/` separate made it easier to find the right backup and check each one.

## Troubleshooting

I tested a failed restore on Linux by trying to download files into `/srv/restore-fail` as `ec2-user` without `sudo`. The command returned a `Permission denied` error because that account could not create the destination folder under `/srv`.

I did not need to change my S3 credentials or open up the bucket. I reran the restore with `sudo`, and all three Linux files downloaded. I then checked `published/notice.txt` again, and the original and restored SHA-256 hashes matched. This showed that the problem was local folder permissions, not an S3 authentication failure.

## Automation and Monitoring

I used ChatGPT to help extend my Milestone 2 health scripts into Milestone 3 backup and health-check scripts. The Linux script checked nginx, SSH, disk space, and the S3 backup. The Windows script checked W3SVC, LanmanServer, the C: and D: drives, and the S3 backup. Both uploaded files into dated backup folders.

I tested both scripts under normal conditions and when the web service was stopped:

| Server | Healthy test | Stopped-service test | Recovery |
| --- | --- | --- | --- |
| Linux | PASS, exit 0 | nginx stopped: FAIL, exit 1 | Started nginx again and confirmed `active` |
| Windows | PASS, exit 0 | W3SVC stopped: FAIL, exit 1 | Started W3SVC again and confirmed `Running` |

I confirmed that the backups still uploaded even during the stopped-service tests, but the scripts correctly reported FAIL because the web service was not running. That matters because a completed backup does not mean the rest of the server is healthy.

## Service Logs and Monitoring

I checked the actual Linux nginx status, journal entries, and configuration with `nginx -t`. Nginx was running, and the configuration test passed. I also checked Windows IIS and confirmed that W3SVC was running with an Automatic startup type. The instructor provided separate simulated troubleshooting logs with faults to diagnose; my live tests did not show those simulated faults, so I did not claim I fixed them on my servers.

I found a real Windows Security Event ID 4625 showing a failed network sign-in for Administrator with an incorrect-password reason. That event shows an unsuccessful login attempt, not proof of a successful login.

I checked CloudWatch monitoring on Linux. CPU usage was generally below 1%, with a brief increase, and the network-in graph showed a spike during the period I was working with backups and restores. The activity may explain the increase, but the graph alone does not prove its cause.

After restarting Linux, I also ran `findmnt /srv/data` to address the feedback from Milestone 2. It showed that `/dev/nvme1n1` was mounted at `/srv/data` using XFS.

## Evidence

These are actual lab screenshots from my tests. The images were cropped and identifying bucket information was covered before uploading to this public repository.

### Three separate S3 backup sources

The S3 listing shows files under `linux/`, `windows/`, and `onprem/`.

![S3 listing for all three backup sources](m3_s3_three_sources[1].png)

### Linux restore integrity check

The original and restored `notice.txt` files produced matching SHA-256 hashes.

![Linux original and restored files with matching SHA-256 hashes](m3_linux_matching_hashes[1].png)

### Windows restore integrity check

The original and restored Windows `notice.txt` files produced matching SHA-256 hashes.

![Windows original and restored files with matching SHA-256 hashes](m3_windows_matching_hashes[1].png)

### Linux automation — healthy and failed service

The script reported PASS with exit 0 while nginx was active, and FAIL with exit 1 after nginx was stopped. I restarted the service afterward.

![Linux automation PASS and exit 0](m3_linux_pass[1].png)

![Linux automation FAIL and exit 1](m3_linux_fail[1].png)

### Windows automation — healthy and failed service

The script reported PASS with exit 0 while W3SVC was running, and FAIL with exit 1 after W3SVC was stopped. I restarted the service afterward.

![Windows automation PASS and exit 0](m3_windows_pass[1].png)

![Windows automation FAIL and exit 1](m3_windows_fail[1].png)
## AI Use and Verification

I used ChatGPT to help turn my Milestone 2 scripts into backup and health-check scripts. I asked it to add dated S3 backups, service and storage checks, and PASS or FAIL results with the correct exit statuses. I reviewed the commands I kept and checked that the scripts did not include stored AWS credentials, file-deletion commands, or unnecessary changes to the servers.

I had trouble getting the Windows PowerShell script saved to the correct location, so I used Notepad to create the `.ps1` file and tested it again. Both scripts passed the healthy and stopped-service tests. One limitation is that they check whether the files were uploaded but do not automatically restore the backups and compare hashes.

## What I Learned

This project showed me that a successful backup is only part of protecting data. I also need to restore the files and make sure their hashes match before I can say the recovery worked. I learned to check the exact error message before changing settings, because my failed restore was caused by local permissions instead of an AWS problem.

## Professional Connection

In an IT or cybersecurity job, backups need to be available when something goes wrong, and they also need to be tested. Using separate backups, checking file integrity, and running health checks can help catch problems before they become bigger issues. This is the type of work I would need to understand when maintaining servers and protecting company data.
