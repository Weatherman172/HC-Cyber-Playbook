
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

---

## Artifacts

### Portfolio Artifact 2 – Network Traffic Analysis: Telnet and SSH

**Course:** Cisco CCNA Security  
**Semester:** Autumn 2026  
**Knowledge Area:** Connection Security  
**Crosscutting Concepts:** Confidentiality, Risk, Systems Thinking, Responsible AI  
**Skills Demonstrated:** Packet capture, protocol analysis, network troubleshooting, and evidence verification.

#### Overview

During Week 5, I used Wireshark to investigate the differences between encrypted and unencrypted network traffic.

My investigation question was: What information can an analyst see when capturing Telnet and SSH traffic, and what information remains protected?

#### What I Did

I used Wireshark inside the approved Cisco CSE-LABVM environment. I captured browser, Telnet, and SSH traffic separately and examined individual packets.

**Capture and Diagnostic Workflow**

| Step | Action |
|---|---|
| 1 | Open Wireshark and select the `any` capture interface. |
| 2 | Start a capture and visit the approved Cisco website. |
| 3 | Stop the capture and inspect TLS handshake information. |
| 4 | Start a new capture and run `telnet localhost`. |
| 5 | Stop the capture and apply the `telnet` display filter. |
| 6 | Start another capture and connect using SSH to localhost with the approved lab account. |
| 7 | Apply `ssh && tcp.port == 22`. |
| 8 | Inspect packet details, compare results, and document findings. |

#### Evidence

**Telnet and SSH Comparison**

| Feature | Telnet | SSH |
|---|---|---|
| Default TCP port | 23 | 22 |
| Encryption | None | Encrypted session content |
| Login information | Can be exposed | Protected by encryption |
| Packet metadata | Visible | Visible |
| Security | Insecure | More secure when properly configured |

**Sanitized Evidence Excerpts**

| Evidence | Observation |
|---|---|
| Telnet frame 73 | TCP port 23 and a readable plaintext login prompt. |
| SSH frame 11 | SSHv2 protocol identification banner. |
| SSH frame 21 | TCP destination port 22 and encrypted SSH traffic. |
| SSH filter results | 42 of 198 packets matched the display filter. |

These observations came from captures I personally performed in the approved training environment. Credentials, usernames, and raw packet captures have been excluded.

**Limitation:** Encrypted SSH packets do not prove successful authentication or reveal what commands were executed.

**Next Check:** Compare connection information with authentication and endpoint logs to determine whether the activity was authorized.

#### AI Use & Verification

I used ChatGPT during my Week 5 lab to help identify an appropriate SSH display filter.

The recommended filter was:

`ssh && tcp.port == 22`

I tested the filter in my approved Wireshark capture, and it displayed 42 of 198 packets.

I verified the recommendation using two evidence checks:

- Frame 11 displayed the SSHv2 identification banner.
- Frame 21 displayed encrypted SSH traffic using destination port 22.

I accepted the recommended filter but clarified that matching packets do not represent successful logins. The filter also may not identify SSH traffic using nonstandard ports.

The complete AI prompt, response, and original capture evidence are retained privately in Blackboard and my lab records.

#### Revision and Feedback

I revised my original work by explaining the limitations of the SSH filter and separating visible network information from encrypted application content.

I also replaced sensitive capture details with sanitized evidence excerpts to make the artifact appropriate for public publication.

#### What I Learned

I learned that encryption protects sensitive information, but analysts can still examine connection details such as ports, packet sizes, and protocol information.

I also learned that identifying network traffic does not automatically prove that suspicious or unauthorized activity occurred.

#### Cybersecurity Connection

Attackers may capture sensitive information transmitted through unencrypted protocols such as Telnet. Using SSH instead helps protect confidentiality and reduces the risk of credential exposure.

#### Professional Connection

SOC analysts and network administrators use packet captures to investigate suspicious connections, troubleshoot network problems, and identify insecure protocols.

This activity helped me understand the importance of verifying evidence and recognizing the limitations of network analysis.

**Sources:** Cisco Networking Academy, Activity 2.4.8; [Wireshark](https://www.wireshark.org/).

## Professional Connection

In a real cybersecurity or IT job, I would need to make sure services are available to authorized users without leaving unnecessary access open. This project helped me understand network security, troubleshooting, and why testing changes is important.
