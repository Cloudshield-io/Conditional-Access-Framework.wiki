# Naming

Names are built so Entra, Git, and the importer stay aligned.

## Conditional Access policies

```text
CA{NNN}-CSB-L{#}-{Persona}-{Category}-{AppsScope}-{Platform}-{Control}[-BLOCK]-v{major}.{minor}
```

| Part | Meaning | Example |
|------|---------|---------|
| `CA{NNN}` | Policy number / persona band | `CA000`, `CA100`, `CA250` |
| `CSB` | Cloud Shield Baseline | `CSB` |
| `L{#}` | Baseline level | `L1` … `L5` |
| Persona | Who it targets | `Global`, `Admins`, `Users`, `Guests`, `BreakGlass`, `ServiceAccounts`, `Agents` |
| Category | Control family | `IdentityProtection`, `SessionProtection`, `AttackSurfaceReduction`, `DeviceProtection`, `DataProtection`, … |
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
| 200–299 | Users |
| 300–399 | Guests |
| 400–499 | Break glass |
| 500–599 | Service accounts |
| 600–699 | Agents |

Within a band, the last two digits of `CA{NNN}` map to category ranges (compact: first policy in a category starts at the range start; unused controls do not leave gaps):

| Policy number (last two digits) | Category |
|---------------------------------|----------|
| 00–19 | IdentityProtection |
| 20–29 | SessionProtection |
| 30–49 | AttackSurfaceReduction |
| 50–59 | DeviceProtection |
| 60–69 | DataProtection |
| 70–99 | Reserved |

Shared control order inside a category (skip a row if that persona does not have it):

- IdentityProtection: auth strength → register security info → high user risk → high sign-in risk → admin-portals MFA
- SessionProtection: sign-in frequency → persistent browser → CAE → disable resilience
- AttackSurfaceReduction: legacy auth → authentication transfer → device code flow → unknown platforms → high-risk countries → untrusted locations → non-guest apps → admin-portals BLOCK
- DeviceProtection: register/join → Windows → macOS → Android → iOS
- DataProtection: app-enforced restrictions → Android App Protection → iOS App Protection

### Category tokens

| Token | Use |
|-------|-----|
| `IdentityProtection` | MFA, risk, register security info |
| `SessionProtection` | Sign-in frequency, persistent browser, CAE, resilience |
| `AttackSurfaceReduction` | Blocks (country, apps, platforms, networks) |
| `DeviceProtection` | Device join / compliance |
| `DataProtection` | App restrictions / app protection |
| `BaseProtection` | Agent device / base controls (Agents track; numbering only) |

### Exceptions you will see

- **Agents** omit `L#` today (`CA600-CSB-Agents-…`) and keep their original last-two-digit sequence (`CA600`–`CA604`)
- Break glass persona token is `BreakGlass` (policies CA400, CA420, CA421)

## Groups

```text
SGU - CSB - CA###-… - Exclude
SGU - CSB - CA400-BreakGlassAccounts
SGU - CSB - CA500-ServiceAccounts
```

Exclude group names do **not** include the policy version suffix.

## Version bumps

When you change a policy:

1. Edit JSON under [`Config/ConditionalAccess/`](https://github.com/Cloudshield-io/Conditional-Access-Framework/tree/main/Config/ConditionalAccess)  
2. Bump `-v{major}.{minor}` in **filename** and `displayName`  
3. Leave exclude group names unchanged unless the logical policy identity changes  

Next: [Policies](Policies) · [Deploy](Deploy)
