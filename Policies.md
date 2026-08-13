# Policy catalog

One list of policies in this baseline. Source of truth: [`Config/ConditionalAccess/`](https://github.com/Cloudshield-io/Conditional-Access-Framework/tree/main/Config/ConditionalAccess) (42 JSON files).

```mermaid
flowchart LR
  Levels["By level L1–L5"] --> Catalog["This page"]
  Personas["By persona 000–600"] --> Catalog
  Agents["Agents track"] --> Catalog
```

Browse by [level](#by-level) or by [persona](#by-persona). Intent lines are short summaries — open the JSON for exact conditions.

---

## By level

### Level 1 — Every tenant

| ID | Persona | Intent |
|----|---------|--------|
| CA000 | Global | MFA for all users (catch-all) |
| CA030 | Global | Block legacy authentication |
| CA050 | Global | MFA when registering or joining a device |
| CA001 | Global | MFA when registering security info |
| CA300 | Guests | MFA for guests / external users |
| CA400 | Break glass | Require break-glass authentication strength |
| CA420 | Break glass | Sign-in frequency for break-glass |
| CA421 | Break glass | Never persistent browser for break-glass |

### Level 2 — Strengthen, low employee impact

| ID | Persona | Intent |
|----|---------|--------|
| CA031 | Global | Block authentication transfer |
| CA032 | Global | Block device code flow |
| CA002 | Global | High user risk → risk remediation |
| CA033 | Global | Block unknown / unwanted platforms |
| CA004 | Global | MFA for Microsoft admin portals |
| CA003 | Global | Block high sign-in risk |
| CA100 | Admins | Phishing-resistant MFA for admins |
| CA120 | Admins | Sign-in frequency (admins) |
| CA121 | Admins | Never persistent browser (admins) |
| CA101 | Admins | Phishing-resistant MFA or TAP when registering security info |
| CA320 | Guests | Sign-in frequency (guests) |
| CA321 | Guests | Never persistent browser (guests) |
| CA301 | Guests | Block high user risk (guests) |
| CA500 | Service accounts | MFA for service accounts group |
| CA530 | Service accounts | Block service accounts outside trusted locations |
| CA520 | Service accounts | Continuous Access Evaluation for service accounts |

### Level 3 — Users and devices

| ID | Persona | Intent |
|----|---------|--------|
| CA060 | Global | App-enforced restrictions for unmanaged browser Office 365 |
| CA020 | Global | Sign-in frequency on unmanaged devices |
| CA021 | Global | Never persistent browser on unmanaged devices |
| CA250 | Users | Require compliant Windows devices |
| CA251 | Users | Require compliant macOS devices |
| CA252 | Users | Require compliant Android devices |
| CA253 | Users | Require compliant iOS devices |
| CA260 | Users | App protection for unmanaged Android |
| CA261 | Users | App protection for unmanaged iOS |

### Level 4 — Security over convenience

| ID | Persona | Intent |
|----|---------|--------|
| CA034 | Global | Block high-risk countries |
| CA122 | Admins | Disable auth resilience defaults for admins |

### Level 5 — Maximum foundation

| ID | Persona | Intent |
|----|---------|--------|
| CA330 | Guests | Block guests from non-guest apps |
| CA331 | Guests | Block guests from Microsoft admin portals |

### Agents track (no L# tag)

Enable when you use agent identities / agent users — typically after Level 2 or 3.

| ID | Persona | Intent |
|----|---------|--------|
| CA600 | Agents | Block high-risk agent identities |
| CA601 | Agents | Deny-by-default agent identity → agent resources |
| CA602 | Agents | Compliant device for agent users |
| CA603 | Agents | Block risky agent users |
| CA604 | Agents | Require compliant network for agent users |

---

## By persona

### 000 Global

CA000, CA001, CA002, CA003, CA004, CA020, CA021, CA030, CA031, CA032, CA033, CA034, CA050, CA060

### 100 Admins

CA100, CA101, CA120, CA121, CA122

### 200 Users

CA250, CA251, CA252, CA253, CA260, CA261

### 300 Guests

CA300, CA301, CA320, CA321, CA330, CA331

### 400 Break glass

CA400, CA420, CA421

### 500 Service accounts

CA500, CA520, CA530

### 600 Agents

CA600, CA601, CA602, CA603, CA604

---

## Related

- [Levels](Levels) — where to start
- [Personas](Personas) — who policies protect
- [Naming](Naming) — how names are built
- [Deploy](Deploy) — import and enable safely
