
---
layout: default
title: Secured Web and File Services
permalink: /playbook/connection-security.html
---

# Secured Web and File Services on Windows Server and Linux

## Overview

For Milestone 2, I used my Windows Server 2022 and Amazon Linux 2023 EC2 servers to set up web services, file sharing, and additional storage. The goal was to make the services available while controlling who could access them.

**Knowledge Area:** Connection Security

**Concepts:** Availability, Confidentiality, Least Privilege, and Responsible AI.

## What I Did

I installed nginx on Linux and IIS on Windows. I created a basic team webpage on both servers and tested that they were working.

I also added a 1 GiB storage volume to each server. Linux used XFS mounted at `/srv/data`, while Windows used NTFS on the D: drive.

On Windows, I configured the Published network share and tested it using the m1reader and m1operator accounts. Both accounts could read the Published file, but neither could write to it. The operator could still modify files in the separate Working folder.

I configured the AWS security groups and checked the firewalls to control HTTP access.

## Testing and Results

I tested both websites from my computer to make sure HTTP connections were working.

On Linux, I temporarily removed HTTP access through firewalld. The webpage timed out as expected. After restoring the firewall settings, the webpage loaded again.

On Windows, I removed HTTP access from the EC2 security group. The connection timed out. After adding the HTTP rule back for my IP address, the webpage worked again.

These tests showed that a web service can be running but still be unreachable because of firewall or security-group settings.

## Troubleshooting

One problem I ran into was trying to access the Windows webpage using an old public IP address. I checked the EC2 instance details and found that the IP address had changed. After using the current address, the webpage loaded correctly.

## Evidence

### AWS Security Group Rules

![AWS security group configuration](m2_security_group_rules.png)

### HTTP Allowed

![Windows webpage successfully loading](m2_http_allowed.png)

### HTTP Denied

![Linux HTTP connection blocked](m2_http_denied.png)

## AI Use and Verification

I used ChatGPT to help create read-only health scripts for Windows and Linux. I kept commands that checked services, storage, and network ports without changing any settings.

The Linux script worked the first time, but the Windows script didn't save correctly when I pasted it into PowerShell. I fixed that by using Notepad and running it again. Both scripts worked, and I compared the results with my previous tests.

## What I Learned

I learned that just because a service is running doesn't mean it can be accessed from outside the server. The AWS security groups and server firewalls also have to allow the connection.

I also learned how to test allowed and denied connections and how important it is to verify that everything works again after making changes.

## Professional Connection

In a real cybersecurity or IT job, I would need to make sure services are available to authorized users without leaving unnecessary access open. This project helped me understand network security, troubleshooting, and why testing changes is important.
