# Week 10: Risk and Threat Investigation

**Governance, Risk & Compliance (GRC) | Risk Assessment | Security Controls**

## Overview

This week focused on identifying cybersecurity risks, evaluating threats and vulnerabilities, assessing potential business impacts, and recommending appropriate security controls.

Through a simulated healthcare case study involving Cloud Heights Family Clinic, I applied evidence-based risk assessment techniques to evaluate security weaknesses affecting patient information, clinical operations, and business continuity.

## Learning Objectives

- Identify critical assets, threats, and vulnerabilities.
- Evaluate security risks using supporting evidence.
- Apply the Confidentiality, Integrity, and Availability (CIA) triad.
- Assess risk likelihood, impact, and severity.
- Prioritize risks based on business and operational impact.
- Recommend security controls and evaluate residual risk.
- Communicate technical findings to non-technical stakeholders.

## Lab 1: Investigate What Needs Protection

Conducted a security investigation using 15 evidence cards across five areas of the clinic's environment.

The investigation included:

- Phishing email analysis and credential compromise risks.
- Shared account usage and access accountability.
- Endpoint vulnerabilities and patch management deficiencies.
- TLS certificate expiration and renewal management.
- Backup integrity, ransomware exposure, and disaster recovery.

Documented threats, vulnerabilities, potential consequences, affected CIA principles, and outstanding investigative questions for each scenario.

[View Lab 1 Report](labs/week10-lab-1.md)

## Lab 2: Prioritize Risks and Recommend Controls

Developed a risk register using a likelihood and impact scoring methodology to evaluate and prioritize the five identified security risks.

### Risk Assessment Summary

| Asset | Likelihood | Impact | Score | Severity |
| --- | --- | --- | --- | --- |
| Appointment scheduling account | 3 | 3 | 9 | High |
| Patient records application | 3 | 3 | 9 | High |
| Staff laptops | 3 | 3 | 9 | High |
| Public information website | 3 | 2 | 6 | High |
| Backup archive | 3 | 3 | 9 | High |

### Priority Risks and Recommended Controls

| Priority Risk | Recommended Controls |
| --- | --- |
| Patient records application | Individual user accounts, role-based access control, least privilege, and timely access revocation. |
| Backup archive | 3-2-1 backup strategy, daily encrypted backups, offline and offsite storage, backup verification, and restoration testing. |

Evaluated residual risks following control implementation and prepared a management briefing communicating key findings, recommended actions, and business implications.

[View Lab 2 Report](labs/week10-lab-2.md)

## Skills Demonstrated

- Cybersecurity risk assessment
- Threat and vulnerability identification
- Evidence-based security investigations
- Phishing and social engineering analysis
- Risk scoring and prioritization
- Identity and access management (IAM)
- Security control recommendations
- Residual risk assessment
- Business continuity and disaster recovery
- Security documentation and stakeholder communication

## Key Takeaways

Effective cybersecurity risk management requires more than identifying technical vulnerabilities. It involves understanding how security weaknesses affect sensitive information, operational continuity, and organizational objectives.

This exercise reinforced the importance of distinguishing suspected threats from confirmed incidents, prioritizing risks based on evidence and business impact, and recommending practical controls that reduce exposure while supporting organizational resilience.

## Deliverables

- [Lab 1: Risk and Threat Investigation](labs/week10-lab-1.md)
- [Lab 2: Risk Prioritization and Security Controls](labs/week10-lab-2.md)

**Status:** Completed

---

*CVI | CyberFoundations | Week 10*
