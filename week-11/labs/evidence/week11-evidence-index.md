# Week 11 evidence index

Simulator captures from attempt 84CAB0. Hash detects content changes; it is not proof of live AD administration.

## EV-84CAB0-001

- Slot E03 · M02 · revision 3
- Successful sign-in + the access result before your change
- SHA-256 720d65a96e25ecf304cfcb7dac0b5e8fd74dc99b3722137388933da7aeabfcfb
- Caption: The sign-in record shows that Blair successfully authenticated using a managed device. The before-change access test records a DENY decision for Case Summaries read access because no matching permission grant existed.

## EV-84CAB0-002

- Slot E04 · M02 · revision 6
- Membership/access change audit + read result + update result
- SHA-256 d6af2bc54b72b0449ccd14b9ca8bfef874bd02998c62a62be2cbe7c637384e53
- Caption: The audit records the addition of Blair to Case-Readers under ticket T201. The retests show that read access to Case Summaries is allowed while update access remains denied, confirming that the change complies with the approved scope and least privilege.

## EV-84CAB0-003

- Slot E13 · M05 · revision 25
- Alex before/after access and changes
- SHA-256 84d83857f16ae8dbb60678b62138371daf10ab337a09f8d353005013d835e23a
- Caption: At this point in Alex's move, the account snapshots and after-change tests show that both accounts remain enabled, Audit access is allowed, former Response access is denied, and Staff Handbook access is retained. The audit records document the department transfer, group membership changes and AD organizational placement under ticket T502.

## EV-84CAB0-004

- Slot E14 · M05 · revision 29
- Finley session/status/revocation evidence
- SHA-256 1762ffcb1a66d7c2a52e3713b6219ef3b9387061e43b031f392170893fcd685b
- Caption: The snapshots and audits show that Finley's cloud account was disabled and session revocation was performed under T503, while the AD account remains enabled. The new cloud sign-in failed because the account was disabled; no old-session retest was available.

## EV-84CAB0-005

- Slot E19 · M06 · revision 29
- Completed case file / versioned export
- SHA-256 11603818992cfef34f3ee5b369fa2c21d2b845c0caa5094979f748c6e00836b8
- Caption: My downloaded Case File references these records to support the historical identity findings, sign-in and audit correlation, and benign comparison.

## EV-84CAB0-006

- Slot E17 · M06 · revision 29
- Two distinct findings with raw-event references and correlation
- SHA-256 87c4ad5d63ea893bdb275a6fae2d16bf8bd844f2e1c898b1ca86a093c0656d8b
- Caption: The records support suspected account compromise and privilege escalation for Casey and potential session hijacking for Alex. S009 and A002 share correlation ID C009, linking the successful sign-in and privileged group addition without proving causation.

## EV-84CAB0-007

- Slot E18 · M06 · revision 29
- Benign/ambiguous comparison
- SHA-256 5e1f318942c95010f0c1f4abf7191dec1996621f6b24670ecf04056d6f6449ee
- Caption: These records show a failed sign-in followed by a successful sign-in, which may indicate a corrected password entry. The information is limited because the records alone cannot establish account compromise or malicious activity.
