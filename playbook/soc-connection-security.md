---
layout: default
title: SOC Connection Security – Telnet and SSH
permalink: /playbook/soc-connection-security.html
---Portfolio Artifact 2 – Network Traffic Analysis: Telnet and SSH
Course: Cisco CCNA Security
Semester: Autumn 2026
Knowledge Area: Connection Security
Crosscutting Concepts: Confidentiality, Risk, Systems Thinking, Responsible AI
Skills Demonstrated: Packet capture, protocol analysis, network troubleshooting, and evidence verification.

Overview
During Week 5, I used Wireshark to investigate the differences between encrypted and unencrypted network traffic.

My investigation question was: What information can an analyst see when capturing Telnet and SSH traffic, and what information remains protected?

What I Did
I used Wireshark inside the approved Cisco CSE-LABVM environment. I captured browser, Telnet, and SSH traffic separately and examined individual packets.

Capture and Diagnostic Workflow

Step	Action
1	Open Wireshark and select the any capture interface.
2	Start a capture and visit the approved Cisco website.
3	Stop the capture and inspect TLS handshake information.
4	Start a new capture and run telnet localhost.
5	Stop the capture and apply the telnet display filter.
6	Start another capture and connect using SSH to localhost with the approved lab account.
7	Apply ssh && tcp.port == 22.
8	Inspect packet details, compare results, and document findings.
Evidence
Telnet and SSH Comparison

Feature	Telnet	SSH
Default TCP port	23	22
Encryption	None	Encrypted session content
Login information	Can be exposed	Protected by encryption
Packet metadata	Visible	Visible
Security	Insecure	More secure when properly configured
Sanitized Evidence Excerpts

Evidence	Observation
Telnet frame 73	TCP port 23 and a readable plaintext login prompt.
SSH frame 11	SSHv2 protocol identification banner.
SSH frame 21	TCP destination port 22 and encrypted SSH traffic.
SSH filter results	42 of 198 packets matched the display filter.
These observations came from captures I personally performed in the approved training environment. Credentials, usernames, and raw packet captures have been excluded.

Limitation: Encrypted SSH packets do not prove successful authentication or reveal what commands were executed.

Next Check: Compare connection information with authentication and endpoint logs to determine whether the activity was authorized.

AI Use & Verification
I used ChatGPT during my Week 5 lab to help identify an appropriate SSH display filter.

The recommended filter was:

ssh && tcp.port == 22

I tested the filter in my approved Wireshark capture, and it displayed 42 of 198 packets.

I verified the recommendation using two evidence checks:

Frame 11 displayed the SSHv2 identification banner.
Frame 21 displayed encrypted SSH traffic using destination port 22.
I accepted the recommended filter but clarified that matching packets do not represent successful logins. The filter also may not identify SSH traffic using nonstandard ports.

The complete AI prompt, response, and original capture evidence are retained privately in Blackboard and my lab records.

Revision and Feedback
I revised my original work by explaining the limitations of the SSH filter and separating visible network information from encrypted application content.

I also replaced sensitive capture details with sanitized evidence excerpts to make the artifact appropriate for public publication.

What I Learned
I learned that encryption protects sensitive information, but analysts can still examine connection details such as ports, packet sizes, and protocol information.

I also learned that identifying network traffic does not automatically prove that suspicious or unauthorized activity occurred.

Cybersecurity Connection
Attackers may capture sensitive information transmitted through unencrypted protocols such as Telnet. Using SSH instead helps protect confidentiality and reduces the risk of credential exposure.

Professional Connection
SOC analysts and network administrators use packet captures to investigate suspicious connections, troubleshoot network problems, and identify insecure protocols.

This activity helped me understand the importance of verifying evidence and recognizing the limitations of network analysis.

Sources: Cisco Networking Academy, Activity 2.4.8; Wireshark.

Professional Connection
In a real cybersecurity or IT job, I would need to make sure services are available to authorized users without leaving unnecessary access open. This project helped me understand network security, troubleshooting, and why testing changes is important.
