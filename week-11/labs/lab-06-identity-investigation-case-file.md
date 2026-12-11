# Lab 06 — Identity Investigation + Case File (Deliverable 4)

**Learner:** Siri Keyaka  
**Attempt:** attempt 84CAB0 · seed chic-w11-v1 · state revision 29 · text revision 80

> Training simulation — fictional Cloud Heights accounts and resources. Your actions change only your Week 11 learning attempt. This is not a live AD domain, Microsoft Entra tenant or Azure subscription.

## Objective

Correlate historical logs and assemble the Cloud Heights IAM Investigation Case File — Portfolio Deliverable 4.

## My answers

### Starting hypothesis before filtering

**Optional practice**

_Optional practice not completed._

## IAM Investigation Case File (Portfolio Deliverable 4)

_This is a technical case file. Week 12 uses it as source material to produce the professional Technical Incident Report and Executive Summary and to finalize and present the portfolio._

### 1. Scope and environment

This investigation examined identity and access management within the simulated Cloud Heights environment, including Active Directory Domain Services (AD DS) and cloud identity services. The scope included authentication, authorization, group memberships, access testing, identity lifecycle management, and historical sign-in and audit log analysis. All activities were conducted using simulated accounts, resources, and records.

### 2. Identity/directory trace and AD DS–Entra–Azure comparison

In this environment, Alex's HR identity connects to AD DS and Entra ID accounts. Group memberships determine effective access through AD permissions and cloud role assignments. AD DS manages domain identities and on-premises access, Entra ID manages cloud identities and authentication, and Azure RBAC controls permissions to Azure resources.

### 3. Blair authentication-versus-authorization investigation

The sign-in and access records show that Blair successfully authenticated (LS-84CAB0-1-1) but lacked authorization to read Case Summaries (AT-84CAB0-3-1). After I added Blair to Case-Readers under ticket T201, read access was allowed (AT-84CAB0-5-1), while update access remained denied (AT-84CAB0-6-1), confirming least privilege.

### 4. Directory administration and sensitive-action verification

During directory administration, I reviewed account identities, group memberships, and approved ticket scopes before making changes. Under T201, I added Blair to Case-Readers (LA-84CAB0-4-1). Under T502, I updated Alex's department and group memberships across both directories. Audit records and subsequent access tests verified the changes against the approved permissions.

### 5. Three job-role configurations, scopes and business rationales

The role configurations were scoped to business responsibilities. Junior-Analysts provides read access to Analyst Landing, Case-Readers permits read-only access to Case Summaries, and Audit-Reviewers permits reading and exporting Audit Evidence. These configurations support least privilege by limiting permissions to job-related tasks. I reviewed existing role configurations and modified approved group memberships rather than creating new roles.

### 6. Access test matrix and temporary grant/revoke evidence

I tested access before and after approved membership changes. Blair gained read-only access to Case Summaries, while Alex gained Audit access and lost former Response access. Results are documented in E03, E04, and E13. Temporary grant and revoke testing was not performed.

### 7. ABAC current-policy and what-if findings

The current access test showed that Alex was denied access to Internal Response Note after removal from Response-Operators (AT-84CAB0-20-1). Dedicated ABAC current-policy and what-if testing was not performed.

### 8. Joiner/mover/leaver and unverified-reset decisions

For the lifecycle requests, I checked HR approvals and authorized access changes. I completed Alex's department transfer under T502 and disabled Finley's cloud account and revoked sessions under T503. Finley's AD account remains enabled. Joiner and unverified password-reset exercises were not performed.

### 9. Historical identity findings (see findings below)

My historical findings are supported by S004–S009 and A002 for suspected account compromise and privilege escalation, and S010–S011 for potential session hijacking. Both findings warrant investigation, but neither confirms malicious activity.

#### Finding 1: Suspected Brute-Force Attack and Potential Privilege Escalation

- **Events:** S004, S005, S006, S007, S008, S009, A002
- **Observation:** The records show  (S004–S008) five failed sign-in attempts for Casey due to incorrect passwords, followed by a successful sign-in at 14:03 UTC (S009). At 14:04 UTC, audit record A002 shows Casey's account added itself to the Privileged-Operators group. No approval ticket was recorded. Both the successful sign-in and group membership change share correlation ID C009.
- **Hypothesis:** One possible explanation is that an attacker gained access to Casey's account through repeated password attempts and then escalated privileges by adding the account to the Privileged-Operators group. However, the records alone do not confirm that an attacker was responsible.
- **Supported conclusion:** The evidence confirms five failed sign-in attempts followed by a successful sign-in and a privileged group membership change with no recorded approval ticket. This pattern is consistent with possible account compromise and privilege escalation, but it does not confirm malicious activity.
- **Uncertainty / missing information:** The records do not establish who was operating Casey's account, whether the password was compromised, whether MFA was bypassed, or whether the privileged group membership change was authorized through another process.
- **Next action:** Review authentication logs, MFA records, and approval documentation. Verify the activity with Casey, revoke active sessions, reset the account password, and remove the privileged group membership if unauthorized. Escalate the suspected compromise to the incident response team for further investigation.
- **Priority:** high — High priority is appropriate because the confirmed privileged group membership change following repeated failed sign-in attempts and a successful authentication presents a significant security risk. Unauthorized privileged access could lead to sensitive data exposure, account modifications, and further privilege escalation. Immediate investigation and containment are warranted, even though account compromise has not been confirmed.

#### Finding 2: Suspicious Session Activity and Potential Session Hijacking

- **Events:** S011, S010
- **Observation:** The records show that Alex successfully accessed an application from Office-A at 14:10 UTC and Remote-C at 14:12 UTC. Both events (S010 and S011) used the same device, managed-alex, but different source IP addresses. Both recorded existing-session authentication with MFA satisfied earlier.
- **Hypothesis:** One possible explanation is that an existing session token was compromised or reused from a different location without requiring fresh authentication. However, a legitimate network change or VPN connection could also explain the activity.
- **Supported conclusion:** The evidence confirms successful existing-session authentication from two different source IP addresses and locations within two minutes. This activity warrants further investigation, but the records do not confirm session hijacking or unauthorized access.
- **Uncertainty / missing information:** The records do not establish who was using the session, whether a session token was compromised, or whether the location change resulted from legitimate VPN or network activity.
- **Next action:** Review session logs, device activity, and VPN records to determine whether the location change was legitimate. Verify the activity with Alex and revoke active sessions if unauthorized access is suspected.
- **Priority:** medium — Medium priority is appropriate because potential session misuse could expose sensitive resources to unauthorized access. However, the evidence does not confirm compromise, and legitimate network activity remains a possible explanation.

### 10. Sign-in/audit correlation and one benign/ambiguous comparison

The selected records S009 and A002 are linked by correlation ID C009, connecting Casey's successful sign-in and privileged group membership change without proving causation. In comparison, Blair's failed and successful sign-ins (S002–S003) could reflect a corrected password entry rather than malicious activity.

**Benign/ambiguous comparison** (S002, S003): Records S002 and S003 show a failed sign-in attempt for Blair due to an incorrect password, followed by a successful sign-in. Although this pattern may initially suggest an unauthorized authentication attempt, a legitimate explanation is that Blair mistyped the password and corrected it. These records alone do not establish account compromise or malicious activity. Additional evidence would be needed before classifying this activity as a security incident.

**Live simulator chain (current attempt, not historical):** During my Week 11 work, I removed Alex from Response-Operators (LA-84CAB0-15-1) and added Alex to Audit-Reviewers (LA-84CAB0-16-1). Access tests confirmed that Response Queue access was denied (AT-84CAB0-19-1) and Audit Evidence export was allowed (AT-84CAB0-25-1), validating the approved access changes.

### 11. Preliminary response/remediation recommendations, priority and uncertainty

The next action I recommend is investigating Casey's privileged access change as high priority and Alex's unusual session activity as medium priority. Review authentication logs, approval records, and session activity, and contain suspected unauthorized access as appropriate. Neither account compromise nor session hijacking is confirmed.

### 12. Evidence index notes

This Case File references E03 and E04 for Blair's authentication and authorization tests, E13 for Alex's department transfer, and E14 for Finley's cloud offboarding. Historical records S004–S009 and A002 support Finding 1, S010–S011 support Finding 2, and S002–S003 support the benign comparison.

### Explicit simulation/environment limitations

This investigation is limited by simulated data, incomplete authentication and audit records, and unperformed optional tests. The available evidence cannot confirm attacker identity, credential compromise, session hijacking, or the full impact of potentially unauthorized activity.

### Earlier labs

- [Lab 01](lab-01-identity-directory.md)
- [Lab 02](lab-02-authentication-vs-authorization.md)
- [Lab 03](lab-03-build-and-manage-directory.md)
- [Lab 04](lab-04-least-privilege-challenge.md)
- [Lab 05](lab-05-joiner-mover-leaver.md)

## Evidence

- **E19 · EV-84CAB0-005** — Completed case file / versioned export (captured at revision 29)  
  _What this proves:_ My downloaded Case File references these records to support the historical identity findings, sign-in and audit correlation, and benign comparison.  
  See [evidence index](evidence/week11-evidence-index.md#ev-84cab0-005)
- **E17 · EV-84CAB0-006** — Two distinct findings with raw-event references and correlation (captured at revision 29)  
  _What this proves:_ The records support suspected account compromise and privilege escalation for Casey and potential session hijacking for Alex. S009 and A002 share correlation ID C009, linking the successful sign-in and privileged group addition without proving causation.  
  See [evidence index](evidence/week11-evidence-index.md#ev-84cab0-006)
- **E18 · EV-84CAB0-007** — Benign/ambiguous comparison (captured at revision 29)  
  _What this proves:_ These records show a failed sign-in followed by a successful sign-in, which may indicate a corrected password entry. The information is limited because the records alone cannot establish account compromise or malicious activity.  
  See [evidence index](evidence/week11-evidence-index.md#ev-84cab0-007)
