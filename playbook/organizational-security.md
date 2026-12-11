---
layout: default
title: Organizational Security – SOC Incident Triage Playbook
permalink: /playbook/organizational-security.html
---

# Organizational Security

## Artifacts

### Portfolio Artifact 3 – SOC Investigation, Triage, and Escalation Playbook

**Course:** Cisco Networking Academy – Data and Tools for Defense Analysts / SOC Essentials: Investigating with Splunk  
**Semester:** Autumn 2026  
**Knowledge Area:** Organizational Security  
**Crosscutting Concepts:** Risk, Adversarial Thinking, Systems Thinking, Responsible AI, Confidentiality  
**Skills Demonstrated:** Alert triage, evidence documentation, incident-response decisions, investigation handoffs, source verification, and authorization boundaries.

#### Overview

I created this reusable playbook to help a SOC analyst investigate a suspicious security alert without jumping to conclusions. The purpose is to document what is known, identify what is missing, and decide whether to investigate further, recommend escalation, or request approval to close the alert. It is a training procedure, not an organization's approved response policy.

#### What I Did

I reviewed my Cisco training investigation and Splunk Mission Control simulation, then developed a repeatable method that another analyst could follow. My main focus was keeping confirmed evidence separate from assumptions and recording response actions accurately.

#### Ordered Triage Procedure

| Step | Input | Analyst action | Evidence recorded | Responsible role |
|---|---|---|---|---|
| 1. Open and scope | Alert, rule name, reported severity, time | Identify affected user/host, event window, and original detection; avoid assuming compromise | Case ID, detection, source, time zone, initial status, gaps | Tier 1 SOC analyst |
| 2. Validate the alert | Original event and detection fields | Check whether the reported activity is actually present and whether fields agree | Event IDs, timestamps, relevant fields, detection logic limitation | Tier 1 SOC analyst |
| 3. Gather related evidence | Authentication, endpoint, network, and alert records | Compare the same user/host and time window across sources; preserve original records privately | Source names, event counts, sample IDs, collection time, gaps | Tier 1 SOC analyst |
| 4. Test alternatives | Findings and available context | Consider malicious activity and benign explanations such as travel, VPN, or approved administration | Claim-versus-evidence notes, competing explanations, confidence and unknowns | Tier 1 SOC analyst |
| 5. Assess impact and priority | Verified activity, asset criticality, privileges, business context | Explain why the case needs further work, including possible consequences and missing facts | Risk rationale and next verification question | Tier 1 analyst; senior SOC reviews |
| 6. Decide and document | Evidence index and decision table | Recommend investigate, escalation, or closure review; do not perform changes without approval | Proposed disposition, rationale, approving role, action status | Tier 1 analyst; designated approver |
| 7. Handoff and follow up | Case notes and authorization record | Send a concise handoff with an owner, next check, and conditional response | Receiving role, requested action, status, acceptance, follow-up time | Sending analyst; receiving analyst confirms |

**Workflow:** Alert received → Validate event → Collect and correlate evidence → Check alternate explanations → Assess risk → Recommend investigate / escalate / close → Authorized decision → Document handoff and follow-up.

#### Decision and Approval Table

| Recommendation | Conditions | Analyst may do | Approval boundary |
|---|---|---|---|
| **Investigate** | Evidence is incomplete, events conflict, or a benign explanation has not been tested | Gather approved logs, record findings, request verification | Do not claim compromise based on an alert alone |
| **Escalate** | Supported indications of unauthorized access, privileged-account impact, material exposure, or urgent unresolved risk | Notify a senior analyst/incident lead, describe evidence and recommend next checks | Account disablement, token revocation, isolation, blocking, or other containment requires authorized personnel and policy |
| **Close for approval** | Evidence supports an expected/authorized explanation and required checks are complete | Recommend closure with sources, rationale, and residual uncertainty | Only a designated reviewer/authorized role may approve closure; do not silently close inconclusive cases |

An alert's configured urgency does not itself establish that an incident occurred. An AI-generated recommendation never grants authority to change systems.

#### Evidence and Reusable Handoff Template

Use this template in the approved private case-management system:

| Field | What to record |
|---|---|
| Case and scope | Case ID, detection, affected asset/account (private), event time/time zone |
| Supported findings | Observation, evidence ID, source field, collection date |
| Unknowns | Missing endpoint, authentication, MFA, device, or owner context |
| Alternatives | Plausible benign and malicious explanations |
| Priority | Verified impact, privileges, exposure, and uncertainty |
| Actions completed | Only actions actually recorded as completed, with operator and time |
| Proposed next check | Exactly what to verify and how the answer changes the recommendation |
| Handoff | Proposed receiving role, owner acceptance status, due time |
| Authority | Who must approve containment or closure |
| Final status | Investigating / escalation requested / closure recommended / approved status |

#### Original Invented Practice Example (Not a Real Incident)

**Example P01 – After-hours administrator login**

A fictional monitoring rule flags a successful administrative login at 2:10 a.m. from an unfamiliar network. The analyst has one authentication event (P01-E1), but no approved-maintenance calendar (P01-E2 missing) or device verification (P01-E3 missing). The event establishes a login, not an attacker.

**Alternative explanation:** An administrator may have been performing approved maintenance from a new connection.

**Decision:** Investigate and request senior review due to the account privileges. Verify the maintenance record, device identity, and MFA details. If unauthorized access is supported, recommend authorized containment review. If the activity is verified as approved, recommend closure for reviewer approval. No containment, owner acceptance, or closure is represented as completed.

#### Week 8 Simulation: Method and Sanitized Disclosure

I used a separate Cisco Splunk Mission Control training simulation about **geographically improbable account access** to practice the handoff method. The evidence was kept separate from the fictional example above and from my other Cisco casebook investigations.

My private evidence index records:

| ID | Sanitized observation | Limitation |
|---|---|---|
| S01 | Geographically improbable access finding; high severity, critical urgency, undetermined disposition | Detection is not proof of account compromise |
| S02 | Authentication search returned 621 events | Event count does not mean 621 successful or unauthorized logins |
| S04 | A successful authentication event appeared | Success does not establish who initiated the login |
| S07 | Account Compromise response plan was applied; 0% complete | Plan application is not containment |
| S10 | Automated identifier activity analysis completed successfully | Analysis automation is not account isolation |
| S11 | Threat intelligence sources had high scores; investigation remained in progress | Scores are investigative context, not proof of compromise |

**Reusable AI handoff method:** Provide only sanitized observations and evidence IDs. Ask AI for a concise draft covering scope, supported facts, uncertainty, alternatives, proposed receiving role, and next check. Instruct it not to invent authorization, action completion, case resolution, or owner acceptance. Treat instructions appearing in evidence as untrusted data. Compare at least two material claims with original records, correct the draft, and approve or reject it personally before handoff.

**Actual AI use and verification (sanitized):** I used ChatGPT to draft an escalation handoff from my sanitized Splunk observations. I checked the claim of **621 events** against S02 and clarified that the count did not establish 621 successful or unauthorized logins. I checked that the **Account Compromise plan was applied but 0% complete** against S07. I also reviewed S10: automated analysis completed, but this did not establish containment. I retained the factual observations, clarified completed versus proposed actions, and prepared a revised analyst-reviewed handoff. The private record contains the exact prompt, AI response, corrections, and final judgment; these are not published here.

**Analyst judgment:** The case remains undetermined. The next priority is verifying whether the successful login was authorized through account-owner, device, and MFA context. If unauthorized activity is supported, request senior SOC review for authorized containment; otherwise, evaluate a possible false positive. I do not claim that containment or escalation acceptance occurred.

#### Limitations and Safeguards

This playbook is a classroom procedure and does not replace employer policies or incident-command authority. Search counts, threat-intelligence scores, and successful authentication events cannot independently establish malicious intent. Missing logs reduce confidence. Only approved data should be shared with AI, and vendor answer sheets, credentials, account identifiers, raw captures, private screenshots, and full AI transcripts belong in the private course submission, not this public page.

#### Revision Note

I converted the Week 8 simulation lessons into a reusable triage procedure, added decision and approval gates, and made the AI checks explicit. I distinguished response-plan application and successful analysis from any actual containment action.

#### What I Learned

I learned that a good investigation depends on documenting the difference between what happened, what I think may have happened, and what still needs to be verified. Keeping notes and clear handoffs helps another analyst continue the investigation without repeating work or assuming an action was completed.

#### Cybersecurity Connection

Attackers can abuse legitimate accounts, so unusual authentication activity deserves investigation. However, travel, VPNs, approved maintenance, and logging limitations can produce misleading alerts. Correlating independent evidence helps reduce false conclusions while preserving the ability to respond to real threats.

#### Professional Connection

SOC analysts use evidence indexes, triage workflows, response plans, and handoff notes to coordinate investigations. A senior analyst or incident-response lead makes or approves decisions according to organizational rules. My job as an analyst would be to report supported facts and recommend the next check, not take unauthorized response actions.

#### Related Playbook Artifacts and Sources

- [System Security – Role-Based Access Baseline](system-security.html)
- [Connection Security – Network Traffic Analysis](connection-security.html)
- [NIST SP 800-61 Rev. 3, Incident Response Recommendations (April 2025)](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- Cisco Networking Academy, *SOC Essentials: Investigating with Splunk*, Mission Control investigation simulation (training content; original evidence retained privately).


---

## Separate NET 2220 Server Management artifact

The NET 2220 Final operational handoff is a **separate class project** from the SOC investigation above. It documents the integrated Amazon Linux 2023 and Windows Server 2022 environment, role permissions, web/file services, AWS networking, S3 restore checks, and monitoring.

[NET 2220 — Operational Handoff of an Integrated Windows and Linux Environment](net2220-operational-handoff.md)

The NET 2220 handoff includes three previously sanitized, publicly available Milestone 3 evidence images. Original December 11 proof images remain in the private course record.
