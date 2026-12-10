# Week 10 Notes — Security Fundamentals and Risk

**Student Name:** Siri Keyaka

**Date:**

Use your own words and everyday examples. These notes support your thinking; they are not your lab answers. Do not copy clinic scenario answers here — those belong in the Demo Lab.

## 1. Assets and Business Purpose

An asset is something a business depends on. Pick an everyday example (a bakery, a gym, a school).

```text
My everyday business: A local bakery.
One asset it depends on: Its point-of-sale (POS) system.
Why the business needs that asset: The POS system processes customer payments, records transactions, and supports daily sales and financial reporting.
```

## 2. Confidentiality, Integrity, Availability

Define each goal in your own words, then describe one situation where more than one goal is affected and explain why.

```text
Confidentiality means: Ensuring sensitive information is only accessible to authorized individuals.
Integrity means: Maintaining the accuracy, completeness, and reliability of information by preventing unauthorized changes.
Availability means: Ensuring authorized users can access systems and information when needed.
A situation where goals overlap, and why: If ransomware encrypts the bakery's transaction records, both integrity and availability are affected. Employees may lose access to the records, and the accuracy or completeness of recovered information may be uncertain.
```

## 3. Event, Weakness, Consequence and Risk

Use your OWN non-clinic example to separate these four ideas.

```text
My example setting: A bakery that accepts online orders.
Threat / event (what could happen): An attacker attempts to gain unauthorized access to the bakery's online ordering account using stolen credentials.
Vulnerability (the weakness that lets it cause harm): The account uses a weak password without multifactor authentication (MFA).
Consequence (what goes wrong if it happens): The attacker could access customer information, modify orders, or disrupt business operations.
Risk (how the pieces combine into something to manage): Weak authentication increases the likelihood of unauthorized access, potentially resulting in financial losses, customer privacy concerns, and operational disruption.
```

## 4. Observed, Inferred and Unknown

Evidence you saw is different from a guess. If you did not see a safeguard, it is unknown — not proof it is missing.

```text
Something I observed directly: In this hypothetical example, a bakery employee leaves a workstation unlocked while stepping away from the counter.
Something I inferred from it: An unauthorized individual could potentially access information or applications on the workstation.
Something that is still unknown: Whether the workstation automatically locks after inactivity or whether anyone accessed it without authorization.
How I will label a safeguard I did not see: Unknown or not verified. The absence of evidence does not prove that a safeguard is missing.
```

## 5. Warning Signs and Safe Reporting

Suspicious is not the same as proven.

```text
Warning signs I would look for: Unfamiliar sender addresses, suspicious links or attachments, urgent requests, impersonation, and unexpected requests for credentials or payments.
How I would safely verify without clicking or replying: Independently contact the organization using its official website, verified phone number, or established communication channel.
Who I would report to, and how: Report the suspicious activity to the IT or security team through an approved reporting channel while preserving the original evidence.
Why suspicion alone does not prove compromise: Warning signs indicate a potential threat, but additional evidence is needed to establish whether unauthorized access, credential theft, or another security incident occurred.
```

## 6. Likelihood and Impact

Likelihood and impact are each rated 1–3. The classroom score is Likelihood x Impact. Bands: 1–2 low, 3–4 medium, 6–9 high. These are classroom judgments, not measured probabilities.

```text
What a likelihood of 1, 2 or 3 means to me: 1 (Low): Limited exposure, few weaknesses, and effective protections.
2 (Medium): Credible exposure and an identified weakness, with partial protection.
3 (High): Routine exposure and an identified weakness, with no reliable protection identified.
What an impact of 1, 2 or 3 means to me: 1 (Low): Minor disruption with limited consequences and quick recovery.
2 (Medium): Meaningful operational disruption, limited sensitive data exposure, or significant recovery effort.
3 (High): Severe operational disruption or sensitive data exposure or loss, with prolonged or uncertain recovery.
Existing controls vs proposed controls, in my words: Existing controls are safeguards already in place. Proposed controls are additional or improved safeguards recommended to reduce identified risks.
Why recording my reason matters more than the number: Documenting the reasoning connects the rating to evidence, makes the assessment transparent, and allows others to reassess the risk when circumstances change.
```

## 7. Controls and Residual Risk

Use a non-clinic example.

```text
A specific control: Enable MFA on the bakery's online ordering account.
How it helps: MFA adds another authentication requirement, reducing the likelihood that a stolen password alone will allow unauthorized access.
Risk remaining afterwards: Attackers could still use sophisticated phishing techniques, steal authenticated sessions, or exploit weaknesses in account recovery processes.
```

## 8. Talking to a Manager

```text
How I would explain a risk in plain language to a non-technical manager: Our online ordering account relies on a password alone. If someone steals that password, they could access customer information or interfere with orders. Adding a second verification step would make unauthorized access more difficult and help protect customers and daily business operations.
```

## 9. Questions and Terms to Revisit

```text
Terms I want to review: Compensating controls, risk appetite, and qualitative vs. quantitative risk assessment
Questions for my instructor: N/A
```
