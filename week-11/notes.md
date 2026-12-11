# Week 11 Notes — IAM & Active Directory

**Student Name:** Siri Keyaka

**Date:**

Use your own words and everyday examples. These notes support your thinking; they are not your lab answers. Do not copy your lab answers here — those belong in the Cloud Heights Identity Center.

## 1. Person vs Identity vs Account

```text
A person is: The actual individual who needs access to an organization's systems or resources.
An identity is: A digital representation of a person that includes identifying information such as their name, employee ID, department, and job responsibilities.
An account is: A digital account associated with an identity that allows a person to authenticate and access a specific system or service.
An everyday example that shows the difference: I am a person. My employee profile containing my name, employee ID, and department represents my identity. My company email and Windows login are accounts associated with that identity.
```

## 2. OU vs Group vs Role vs Permission

```text
An organizational unit (OU) is: A container within Active Directory used to organize users, computers, and other directory objects and simplify administration.
A group is: A collection of accounts that can be managed together and assigned shared access to resources.
A role is: A collection of permissions associated with a specific job function or responsibility.
A permission is: An authorization to perform a specific action on a resource, such as reading, modifying, or deleting a file.
How they fit together in one sentence: OUs organize directory objects, groups simplify access management, roles define what actions are allowed, and permissions determine what users can do with specific resources.
```

## 3. Authentication vs Authorization

```text
Authentication means: Verifying that a user is who they claim to be through credentials such as a password, biometrics, or MFA.
Authorization means: Determining which resources a user can access and what actions they are allowed to perform.
A real-life analogy (for example, an airport or an office building): An employee scans their badge to enter an office building (authentication), but the badge only grants access to certain rooms based on their job responsibilities (authorization).
```

## 4. Least Privilege

```text
Least privilege means: Giving users only the minimum access necessary to perform their job responsibilities.
One place in the labs where giving more access would have been risky: Giving Blair permission to modify or delete Case Summaries instead of read-only access could have resulted in unauthorized changes or data loss.
```

## 5. RBAC

```text
Role-based access control means: Managing access by assigning permissions to roles based on job responsibilities rather than granting permissions individually to each user.
One role from the labs and what it allowed: The Audit Reviewer role allowed users to read and export Audit Evidence without granting permission to delete it.
```

## 6. ABAC

```text
Attribute-based access control means: Granting or denying access based on attributes such as a user's department, device, location, resource classification, or other conditions.
How it differs from RBAC: RBAC determines access based on assigned roles, while ABAC evaluates specific attributes and conditions when making access decisions.
```

## 7. AD DS vs Entra ID

```text
AD DS is: Active Directory Domain Services is a directory service used to manage domain users, computers, authentication, and access to organizational resources.
Microsoft Entra ID is: A cloud-based identity and access management service used to manage identities, authentication, and access to cloud applications and services.
One similarity and one difference: Both manage identities and authentication. AD DS primarily supports traditional domain environments, while Microsoft Entra ID primarily supports cloud-based identity and access management.
```

## 8. Azure Resource RBAC

```text
What Azure resource RBAC controls: It determines who can access Azure resources, what actions they can perform, and the scope of their access.
How it relates to what I did in the simulator: The simulator demonstrated how roles, group memberships, and permissions determine access to resources. Azure RBAC applies similar principles to resources such as virtual machines and resource groups.
```

## 9. Joiner / Mover / Leaver

```text
Joiner (what happens when someone starts): Accounts are created, approved permissions are assigned, and authentication requirements are established based on the employee's responsibilities.
Mover (what happens when someone changes roles): Previous access is reviewed and removed where necessary, and new permissions are assigned based on the employee's updated responsibilities.
Leaver (what happens when someone leaves): Accounts are disabled, active sessions are revoked, and access permissions are removed to prevent continued access.
Why the leaver step matters most for security: Former employees or contractors may retain unauthorized access to sensitive systems and information if offboarding is incomplete. This creates security, compliance, and insider threat risks.
```

## 10. Sign-in Logs vs Audit Logs

```text
Sign-in logs show: Authentication activity, including successful and failed sign-ins, timestamps, source IP addresses, devices, and authentication details.
Audit logs show: Administrative and system changes, including account modifications, group membership changes, and changes to access permissions.
One question each log can answer: Sign-in log: Did a user successfully authenticate after multiple failed attempts?
Audit log: Who added a user to a privileged group, and was the change associated with an approved request?
```

## 11. Useful Terms and Questions

```text
Terms I want to review: - Attribute-based access control (ABAC)
- Azure RBAC and resource scopes
- Privileged Identity Management (PIM)
- Session tokens and session hijacking
Questions for my instructor:
```
