# Week 10 — Lab 2: Prioritize Risks and Recommend Controls

Learner: Siri Keyaka
Case: Cloud Heights Family Clinic — Risk & Threat Investigation
Scenario date: Friday 13 March 2026, 09:00 (clinic local time)
Report generated: 2026-12-10T21:17:35.553Z
Study mode: Guided (hints available)

Completion checklist: all required work for Lab 2 is present.

## Risk ratings

| ID | Asset | Likelihood | Why | Impact | Why | Score (L x I) | Classroom band |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SC-01 | Appointment scheduling account | 3 | Evidence EV\-REC\-01, EV\-REC\-02, and EV\-REC\-03 indicates recurring suspected phishing attempts, password\-only authentication, and no documented reporting process. These weaknesses increase the likelihood of credential compromise, with no reliable protection against stolen credentials identified. | 3 | Unauthorized access could expose confidential patient appointment information, allow appointment modifications or cancellations, and prevent staff from accessing the scheduling system. This could disrupt clinic operations, delay patient care, and require significant recovery efforts. | 9 | High (6–9) |
| SC-02 | Patient records application | 3 | Evidence EV\-REC\-OFF\-01, EV\-REC\-OFF\-02, and EV\-REC\-OFF\-03 indicates routine use of shared credentials, insecure password storage, and unchanged passwords after employee departures. Existing access logs cannot identify individual users, increasing the risk of unauthorized access and credential misuse. | 3 | Unauthorized access or modification of sensitive patient records could compromise patient privacy, clinical accuracy, and patient safety. The lack of individual accountability could complicate investigations and recovery, create regulatory compliance concerns, and damage patient trust. | 9 | High (6–9) |
| SC-03 | Staff laptops | 3 | Evidence EV\-WKS\-01 and EV\-WKS\-02 confirms that two laptops used daily for email and patient records have not received security updates in 90 days. Repeatedly postponed restarts and the lack of designated patching responsibility create ongoing exposure, with no reliable compensating protection identified. | 3 | Successful exploitation could expose or compromise sensitive patient information, disrupt access to essential applications, and delay patient care. Malware infections could also require significant investigation, containment, and recovery efforts. | 9 | High (6–9) |
| SC-04 | Public information website | 3 | Evidence EV\-WEB\-01 and EV\-WEB\-02 indicates that the TLS certificate expires in seven days, with no designated renewal owner or calendar reminder. The previous two renewals occurred only after browser warnings appeared, making another missed renewal highly likely. | 2 | Certificate expiration could discourage visitors from accessing clinic information, increase administrative workload, and damage public trust. However, EV\-WEB\-03 confirms that the website is separate from the patient records application, limiting the impact on clinical operations and sensitive data. | 6 | High (6–9) |
| SC-05 | Backup archive | 3 | Evidence EV\-BAK\-01 and EV\-BAK\-03 indicates continuous exposure through a permanently connected backup drive. No reliable protection against ransomware reaching the connected drive has been identified, leaving the backup vulnerable if the workstation becomes infected. | 3 | Ransomware could compromise clinic data and the backup archive, causing permanent data loss and prolonged operational disruption. EV\-BAK\-01 and EV\-BAK\-02 confirm that the last successful backup occurred 14 days ago, no alternative copies exist, and recovery has never been tested. | 9 | High (6–9) |

Bands (1–2 low, 3–4 medium, 6–9 high) are a classroom teaching aid, not a compliance standard.

## Priority risks
- SC-02 — Patient records application
- SC-05 — Backup archive

**Why these:** SC-02 and SC-05 are priorities because they directly affect patient privacy, safety, and business continuity. Shared credentials increase the risk of unauthorized access and prevent individual accountability. The lack of alternative backups and restoration testing increases the risk of permanent data loss. Although other risks share the same score, these two are prioritized because they protect sensitive patient information and support the clinic's ability to recover from security incidents.

## Recommended controls
### SC-02
- **Control:** Replace the shared front desk account with individual, role-based user accounts for each reception employee. Disable the shared account and revoke individual access immediately when employees leave the clinic.
- **How it helps:** Individual accounts reduce the likelihood of credential misuse, support least privilege, and allow access logs to identify who accessed or modified patient records. Individual access revocation also reduces the risk of unauthorized access by former employees.
- **Risk remaining afterwards:** Individual credentials could still be stolen through phishing or misused by authorized employees. Delayed access revocation or improperly assigned permissions could also allow unauthorized access. Regular access reviews and log monitoring would remain necessary.

### SC-05
- **Control:** Implement a 3-2-1 backup strategy with daily encrypted backups, multiple storage media, and at least one offline, offsite copy. Assign responsibility for daily backup verification and monthly restoration testing, with backup frequency aligned to the clinic's recovery objectives.
- **How it helps:** Maintaining an offline backup reduces the likelihood of ransomware compromising all backup copies. Daily backups minimize potential data loss, while regular restoration testing verifies recoverability and reduces potential operational downtime.
- **Risk remaining afterwards:** Ransomware could still compromise clinic systems and the connected backup drive. Recent data created between backup cycles could be lost, and human error, hardware failure, or undetected corruption could still affect recovery.

## Owner briefing
Word count: 133 (guide: 100–150)

Our security assessment identified five high-risk areas affecting the clinic's systems and information. The two immediate priorities are protecting patient records and improving data recovery.
Reception employees currently share login credentials, making it difficult to prevent unauthorized access or identify who accessed patient information. Providing individual accounts with appropriate permissions will improve patient privacy and employee accountability.
The clinic also relies on a single connected backup drive, with no successful backup in the past 14 days and no restoration testing. Implementing daily encrypted backups, maintaining an offline copy at a separate location, and regularly testing recovery will reduce potential data loss and operational disruption.
These measures will significantly reduce risk, although ongoing monitoring and maintenance remain necessary. The remaining risks involving phishing, outdated laptops, and website certificate renewal should also be addressed promptly.
