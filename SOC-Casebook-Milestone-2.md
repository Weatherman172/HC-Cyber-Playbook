# SOC Analyst Casebook – Milestone 2

**Course:** Cisco CCNA Security  
**Semester:** Autumn 2026  
**Knowledge Area:** System Security  
**Crosscutting Concepts:** Risk, Systems Thinking, Responsible AI  
**Skills Demonstrated:** Threat intelligence, network traffic analysis, vulnerability prioritization, and evidence verification.

## Overview

The purpose of my casebook is to help beginner SOC analysts investigate suspicious activity, verify evidence, and determine whether additional investigation is necessary.

I continued my original Milestone 1 investigation while incorporating skills from my Week 5 and Week 6 activities. I did not receive any feedback on Milestone 1.

## What I Did

I completed Cisco Networking Academy activities involving Wireshark, cybersecurity reports, threat intelligence, and vulnerability assessments.

I focused on three separate training scenarios:

- Identifying suspicious files without assuming malware execution.
- Comparing encrypted and unencrypted network traffic.
- Prioritizing vulnerability findings for additional investigation.

## Evidence

| Evidence | Finding | Limitation |
|---|---|---|
| E01–E02: Threat intelligence | A file hash was associated with known malware. | Does not prove execution. |
| E03–E05: Wireshark | Telnet transmitted readable information while SSH protected application content. | Does not prove unauthorized access. |
| E06–E08: Vulnerability assessment | Historical findings were prioritized using severity and affected hosts. | Does not establish current vulnerability status. |

The Wireshark evidence came from captures I personally performed. The vulnerability evidence came from a supplied historical assessment report. These scenarios are separate and do not represent the same incident.

## Investigation Procedure

1. Identify the investigation question.
2. Collect relevant security evidence.
3. Verify findings using original sources.
4. Separate observations from assumptions.
5. Identify missing information.
6. Recommend additional investigation or escalation.

## AI Use and Verification

I used ChatGPT to help develop a Wireshark display filter and prioritize vulnerability findings.

I verified the Wireshark recommendation by inspecting two packets in my capture. I also checked the vulnerability recommendations against the original CISA assessment report.

I learned that AI recommendations must be verified and cannot be treated as evidence.

Complete AI records and original evidence are retained privately in Blackboard.

## Milestone 3 Revision Plan

- Review additional evidence if available.
- Verify investigation procedures and conclusions.
- Review current vulnerability mitigation recommendations.
- Improve documentation and address any instructor feedback.

## What I Learned

The biggest thing I learned is that suspicious activity does not automatically prove that an attack occurred. Analysts need to understand what their evidence shows and identify what still needs to be investigated.

## Professional Connection

SOC analysts use these skills to investigate security alerts, prioritize vulnerabilities, and communicate findings to other cybersecurity professionals.

## Evidence Handling

Full vendor answers, original screenshots, packet captures, and private AI records are not published in this repository.

## Sources

- Cisco Networking Academy, Activities 2.2, 2.4.8, and 4.2.7.
- [CyberChef](https://gchq.github.io/CyberChef/)
- [MalwareBazaar](https://bazaar.abuse.ch/)
- [Wireshark](https://www.wireshark.org/)
- [CISA Cyber Hygiene Services](https://www.cisa.gov/cyber-hygiene-services)
