# Week 7 Notes — Cloud Heights: The Guard Post

**Student Name:** Siri Keyaka

**Week:** 7

## Firewall and Security Group

```text
A firewall controls incoming and outgoing network traffic based on configured security rules. An Azure Network Security Group (NSG) provides similar protection for cloud resources by allowing or denying traffic based on specific conditions.

Inbound rules control traffic entering a resource, while outbound rules control traffic leaving it. Each direction has its own rule evaluation order.
```

## Rule Anatomy

```text
(priority, direction, source, destination, protocol, port, action)
```

## First Match Wins

```text
Security rules are evaluated from the lowest priority number to the highest. Once traffic matches a rule, its action is applied, and the remaining rules are not evaluated.

For example, an Allow rule at priority 300 takes precedence over a matching Deny rule at priority 4096. This makes rule placement important because an incorrectly prioritized rule can override the intended security configuration.
```

## Least Privilege

```text
Least privilege means granting only the access necessary to perform a specific task. Network security rules should restrict access to the required source, destination, protocol, and port whenever possible.

For example, allowing only Grid Beacon to access TCP port 8080 is more secure than allowing an entire subnet or using Any as the source. This reduces the attack surface and prevents unnecessary network exposure.
```

## Testing and Evidence

```text
Creating a security rule does not automatically prove that it works as intended. The destination service must be running, and a connection test must be performed to verify the expected outcome.

A successful connection confirms that the tested source can reach the service, but it does not prove that every other source is blocked. Screenshots, rule configurations, and test results provide evidence that can support troubleshooting, security reviews, and audits.

Evidence should never contain passwords, private access links, or other sensitive credentials.
```

## Troubleshooting and Remediation

```text
When a connection fails, I should first determine whether the issue is related to the service, network configuration, or access permissions.

I would verify that the VM is running, confirm that the service is listening on the correct port, review the security rule fields, and check the priority order for conflicting rules. After identifying the issue, I would make the narrowest necessary correction and retest the connection.

I should document the original issue, the corrective action, and the final test result. Protected baseline rules should remain unchanged.
```

## Questions I Still Have

```text
(add your questions here)
```
