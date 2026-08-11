# Naming

Names are built so Entra, Git, and the importer stay aligned.

## Conditional Access policies

```text
CA{NNN}-CSB-L{#}-{Persona}-{Category}-{AppsScope}-{Platform}-{Control}[-BLOCK]-v{major}.{minor}
```

| Part | Meaning | Example |
|------|---------|---------|
| `CA{NNN}` | Policy number / persona band | `CA000`, `CA101`, `CA601` |
| `CSB` | Cloud Shield Baseline | `CSB` |
| `L{#}` | Baseline level | `L1` … `L5` |
| Persona | Who it targets | `Global`, `Admins`, `Guests`, `ServiceAccounts`, `Agents`, `BreakGlass`, `Users` |
| Category | Control family | `IdentityProtection`, `AttackSurfaceReduction`, `DeviceProtection`, `SessionProtection`, … |
| Control | What it does | `StrengthMFA`, `DeviceCodeFlow`, … |
| `-BLOCK` | Grant control is block | optional |
| `-vX.Y` | Version | `-v1.0` |

**Rule:** `displayName` matches the filename without `.json`.

Example:

```text
CA000-CSB-L1-Global-IdentityProtection-AnyApp-AnyPlatform-StrengthMFA-v1.0
```

### Persona bands

| Range | Persona |
|-------|---------|
| 000–099 | Global |
| 100–199 | Admins |
| 200–299 | Guests |
| 300–399 | Service accounts |
| 400–499 | Agents |
| 500–599 | Break glass |
| 600–699 | Users |

Within a band, the last two digits of `CA{NNN}` map to category ranges:

| Policy number (last two digits) | Category |
|---------------------------------|----------|
| 00–19 | IdentityProtection |
| 20–39 | AttackSurfaceReduction |
| 40–59 | DeviceProtection |
| 60–69 | SessionProtection |
| 70–89 | Reserved |
| 90–99 | Reserved |

### Category tokens

| Token | Use |
|-------|-----|
| `IdentityProtection` | MFA, risk, register security info |
| `AttackSurfaceReduction` | Blocks (country, apps, platforms, networks) |
| `DeviceProtection` | Device join / compliance |
| `SessionProtection` | Sign-in frequency, persistent browser, CAE, resilience |
| `BaseProtection` | Agent device / base controls |
| `DataProtection` | App restrictions / app protection |

### Exceptions you will see

- **Agents** omit `L#` today (`CA400-CSB-Agents-…`)  
- Break glass persona token is `BreakGlass` (policies CA500–502)

## Groups

```text
SGU - CSB - CA###-… - Exclude
SGU - CSB - CA500-BreakGlassAccounts
SGU - CSB - CA300-ServiceAccounts
```

Exclude group names do **not** include the policy version suffix.

## Version bumps

When you change a policy:

1. Edit JSON under [`Config/ConditionalAccess/`](https://github.com/Cloudshield-io/Conditional-Access-Framework/tree/main/Config/ConditionalAccess)  
2. Bump `-v{major}.{minor}` in **filename** and `displayName`  
3. Leave exclude group names unchanged unless the logical policy identity changes  

Next: [Policies](Policies) · [Deploy](Deploy)
