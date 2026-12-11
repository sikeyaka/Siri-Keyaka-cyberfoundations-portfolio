# Lab 05 — Joiner, Mover, Leaver

**Learner:** Siri Keyaka  
**Attempt:** attempt 84CAB0 · seed chic-w11-v1 · state revision 29 · text revision 80

> Training simulation — fictional Cloud Heights accounts and resources. Your actions change only your Week 11 learning attempt. This is not a live AD domain, Microsoft Entra tenant or Azure subscription.

## Objective

Complete four lifecycle tickets across the two directory surfaces, plus a short Azure scope comparison.

## My answers

### T501 decision table — Add / Retain / Remove / Deny / Escalate (write 'not applicable — reason' where needed)

**Optional practice**

_Optional practice not completed._

### T502 decision table — Add / Retain / Remove / Deny / Escalate

**Required answer**

I removed Alex's Response-Team and Response-Operators memberships and added Audit-Team and Audit-Reviewers because Alex moved to Audit. I retained Staff Handbook access, and the retests showed that Audit access was allowed while former Response access was denied. No escalation was necessary because the verified access matched the approved scope of T502.

### T503 decision table — Add / Retain / Remove / Deny / Escalate

**Required answer**

Remove: I disabled Finley's cloud account and revoked sessions because Finley left. Deny: The new sign-in failed because the account was disabled. Escalate: Finley's AD account remains enabled and requires further off-boarding.

### T504 decision table — Add / Retain / Remove / Deny / Escalate

**Optional practice**

_Optional practice not completed._

### Why is an Azure resource role/scope different from a cloud directory role?

**Optional practice**

_Optional practice not completed._

## Evidence

- **E13 · EV-84CAB0-003** — Alex before/after access and changes (captured at revision 25)  
  _What this proves:_ At this point in Alex's move, the account snapshots and after-change tests show that both accounts remain enabled, Audit access is allowed, former Response access is denied, and Staff Handbook access is retained. The audit records document the department transfer, group membership changes and AD organizational placement under ticket T502.  
  See [evidence index](evidence/week11-evidence-index.md#ev-84cab0-003)
- **E14 · EV-84CAB0-004** — Finley session/status/revocation evidence (captured at revision 29)  
  _What this proves:_ The snapshots and audits show that Finley's cloud account was disabled and session revocation was performed under T503, while the AD account remains enabled. The new cloud sign-in failed because the account was disabled; no old-session retest was available.  
  See [evidence index](evidence/week11-evidence-index.md#ev-84cab0-004)
