# CloudShield Conditional Access Framework

Microsoft Entra Conditional Access as code. Policies, groups, and named locations live under [`Config/`](https://github.com/Cloudshield-io/Conditional-Access-Framework/tree/main/Config) in the main repo.

The baseline is organized by **personas** (who a policy protects) and **levels** (recommended rollout order). Source of truth for policy files: [`Config/ConditionalAccess/`](https://github.com/Cloudshield-io/Conditional-Access-Framework/tree/main/Config/ConditionalAccess) (42 policies).

> [!IMPORTANT]
> Add emergency access accounts to **`SGU - CSB - CA400-BreakGlassAccounts`** before enabling policies.

## Wiki pages

| Page | Description |
|------|-------------|
| [Personas](Personas) | Who each band protects (000–600), including Users and Break glass |
| [Levels](Levels) | Where to start (L1 → L5); Agents parallel track |
| [Policies](Policies) | Full catalog by level and persona |
| [Deploy](Deploy) | Import, report-only, analyze, activate |
| [Exclusions](Exclusions) | Break glass and per-policy excludes |
| [Named locations](Named-Locations) | Country / compliant-network lists |
| [Naming](Naming) | `CA{NNN}-CSB-L{#}-…-vX.Y` formula and number ranges |
| [TODO](TODO) | Working checklist (maintained separately) |

## Start here

1. Learn [Personas](Personas)
2. Pick a starting [level](Levels) — Level 1 for every tenant
3. Follow [Deploy](Deploy)

Repo: [Cloudshield-io/Conditional-Access-Framework](https://github.com/Cloudshield-io/Conditional-Access-Framework)
