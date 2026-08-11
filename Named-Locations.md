# Named locations

Named locations are allow-lists (or trusted networks) that location policies use. Customize them **per customer before** turning those policies on.

```mermaid
flowchart LR
  SignIn["Sign-in"] --> Policy["Location policy"]
  Policy -->|"from allow-list / expected set"| Allow["Allowed"]
  Policy -->|"everywhere else"| Block["Blocked"]
```

## Locations in this baseline

| Name | What it is | Typical use |
|------|------------|-------------|
| `ALLOWED COUNTRIES - SERVICE ACCOUNTS` | Country allow-list for automation | Service-account location pin (CA301) |
| `ALLOWED NETWORKS - SERVICE ACCOUNTS` | Trusted network list for automation | Service-account location pin (CA301) |
| `HIGH RISK COUNTRIES` | High-risk country list | High-risk country block (CA011) |
| `All Compliant Network locations` | Tenant compliant networks | Agent network requirement (CA404) |

JSON: [`Config/NamedLocations/`](https://github.com/Cloudshield-io/Conditional-Access-Framework/tree/main/Config/NamedLocations).

## How policies use them

Location policies typically either:

1. **Include** a named list (block only those countries — e.g. CA011 + `HIGH RISK COUNTRIES`), or  
2. Include **All** locations and **exclude** the trusted allow-list / compliant network (sign-ins from the allow-list pass; others are blocked)

## Customize per customer

- Set country codes to where people and automation actually work  
- Keep service-account country and network lists separate when automation must be tighter than users  
- For CA404, configure Global Secure Access / compliant networks so the compliant-network location is meaningful  

Keep display names stable — import remapping relies on them via [`MigrationTable.json`](https://github.com/Cloudshield-io/Conditional-Access-Framework/blob/main/Config/MigrationTable.json).

Next: [Deploy](Deploy) · [Exclusions](Exclusions)
