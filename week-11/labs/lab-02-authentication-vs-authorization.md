# Lab 02 — Authentication vs. Authorization: A Valid Badge Doesn't Open Every Door

**Learner:** Siri Keyaka  
**Attempt:** attempt 84CAB0 · seed chic-w11-v1 · state revision 29 · text revision 80

> Training simulation — fictional Cloud Heights accounts and resources. Your actions change only your Week 11 learning attempt. This is not a live AD domain, Microsoft Entra tenant or Azure subscription.

## Objective

Diagnose and repair Blair's missing case access without granting update rights.

## My answers

### Prediction before testing: will Blair be able to read cases? Why?

**Required answer**

I think Blair cannot read case summaries because his Junior-Analysts (GC-JUN) group only grants read access to Analyst Landing. His account is enabled and MFA is enrolled, but no permission to read Case Summaries is listed in his effective access.

### Identification — using the actual account

**Optional practice**

_Optional practice not completed._

### Authentication — using your sign-in event

**Optional practice**

_Optional practice not completed._

### Authorization — using your access tests

**Required answer**

Blair could sign in but not read Case Summaries because his Junior-Analysts group only grants read access to Analyst Landing. No matching permission grant authorized him to read Case Summaries.

### Accountability — using the audit record

**Required answer**

I changed Blair's group membership by adding her to Case-Readers because ticket T201 approved read-only access to Case Summaries. The audit record LA-84CAB0-4-1 shows that the membership change was accepted and linked to T201.

## Evidence

- **E03 · EV-84CAB0-001** — Successful sign-in + the access result before your change (captured at revision 3)  
  _What this proves:_ The sign-in record shows that Blair successfully authenticated using a managed device. The before-change access test records a DENY decision for Case Summaries read access because no matching permission grant existed.  
  See [evidence index](evidence/week11-evidence-index.md#ev-84cab0-001)
- **E04 · EV-84CAB0-002** — Membership/access change audit + read result + update result (captured at revision 6)  
  _What this proves:_ The audit records the addition of Blair to Case-Readers under ticket T201. The retests show that read access to Case Summaries is allowed while update access remains denied, confirming that the change complies with the approved scope and least privilege.  
  See [evidence index](evidence/week11-evidence-index.md#ev-84cab0-002)
