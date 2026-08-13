# Exclusions

Exclusions let you make a **narrow** exception without turning off Conditional Access.

```mermaid
flowchart TB
  Need["Need an exception?"]
  Narrow["Per-policy exclude group"]
  BTG["Break glass group"]
  Policy["Only that one policy skips the user"]
  AlmostAll["Almost all policies skip the account"]

  Need -->|"day-to-day exception"| Narrow --> Policy
  Need -->|"true emergency access"| BTG --> AlmostAll
```

## Three layers

| Layer | Group pattern | Use when |
|-------|---------------|----------|
| **Break glass** | `SGU - CSB - CA400-BreakGlassAccounts` | Emergency accounts only |
| **Per-policy** | `SGU - CSB - CA###-… - Exclude` | Exempt someone from **one** control |
| **Include** | `SGU - CSB - CA500-ServiceAccounts` | Put an account **into** the service-account persona |

Groups live under [`Config/Groups/`](https://github.com/Cloudshield-io/Conditional-Access-Framework/tree/main/Config/Groups).

## Break glass

> [!IMPORTANT]
> Populate break-glass accounts **before** you enforce policies. Do not use this group for everyday exceptions.

Break-glass accounts are excluded from most user-scoped policies so emergency access still works. Persona **400** also applies dedicated controls to those accounts (auth strength, short sessions). See [Personas](Personas).

## Per-policy excludes

Prefer the **smallest** exception:

1. One control → that policy’s `… - Exclude` group  
2. Service-account location → CA530 exclude (kept in sync with trusted-location blocking where referenced)  
3. Emergency only → Break glass group  

Document why the exclusion exists and when it should end. Review membership regularly.

## Agents

Agent policies (CA600–604) currently ship with empty exclude lists. Review exclusions deliberately before production enablement.

## Import note

[`Config/MigrationTable.json`](https://github.com/Cloudshield-io/Conditional-Access-Framework/blob/main/Config/MigrationTable.json) maps display names → IDs so imports remap groups correctly across tenants.

Next: [Deploy](Deploy) · [Named locations](Named-Locations)
