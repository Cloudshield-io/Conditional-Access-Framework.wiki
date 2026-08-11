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
| CA002 | Global | Block legacy authentication |
| CA003 | Global | MFA when registering or joining a device |
| CA008 | Global | MFA when registering security info |
| CA200 | Guests | MFA for guests / external users |
| CA500 | Break glass | Require break-glass authentication strength |
| CA501 | Break glass | Sign-in frequency for break-glass |
| CA502 | Break glass | Never persistent browser for break-glass |

### Level 2 — Strengthen, low employee impact

| ID | Persona | Intent |
|----|---------|--------|
| CA004 | Global | Block authentication transfer |
| CA005 | Global | Block device code flow |
| CA010 | Global | High user risk → risk remediation |
| CA015 | Global | Block unknown / unwanted platforms |
| CA022 | Global | MFA for Microsoft admin portals |
| CA107 | Global | Block high sign-in risk |
| CA101 | Admins | Phishing-resistant MFA for admins |
| CA102 | Admins | Sign-in frequency (admins) |
| CA103 | Admins | Never persistent browser (admins) |
| CA105 | Admins | Phishing-resistant MFA or TAP when registering security info |
| CA202 | Guests | Sign-in frequency (guests) |
| CA203 | Guests | Never persistent browser (guests) |
| CA206 | Guests | Block high user risk (guests) |
| CA300 | Service accounts | MFA for service accounts group |
| CA301 | Service accounts | Block service accounts outside trusted locations |
| CA302 | Service accounts | Continuous Access Evaluation for service accounts |

### Level 3 — Users and devices

| ID | Persona | Intent |
|----|---------|--------|
| CA006 | Global | App-enforced restrictions for unmanaged browser Office 365 |
| CA013 | Global | Sign-in frequency on unmanaged devices |
| CA014 | Global | Never persistent browser on unmanaged devices |
| CA601 | Users | Require compliant Windows devices |
| CA602 | Users | Require compliant macOS devices |
| CA603 | Users | Require compliant Android devices |
| CA604 | Users | Require compliant iOS devices |
| CA605 | Users | App protection for unmanaged iOS |
| CA606 | Users | App protection for unmanaged Android |

### Level 4 — Security over convenience

| ID | Persona | Intent |
|----|---------|--------|
| CA011 | Global | Block high-risk countries |
| CA106 | Admins | Disable auth resilience defaults for admins |

### Level 5 — Maximum foundation

| ID | Persona | Intent |
|----|---------|--------|
| CA201 | Guests | Block guests from non-guest apps |
| CA204 | Guests | Block guests from Microsoft admin portals |

### Agents track (no L# tag)

Enable when you use agent identities / agent users — typically after Level 2 or 3.

| ID | Persona | Intent |
|----|---------|--------|
| CA400 | Agents | Block high-risk agent identities |
| CA401 | Agents | Deny-by-default agent identity → agent resources |
| CA402 | Agents | Compliant device for agent users |
| CA403 | Agents | Block risky agent users |
| CA404 | Agents | Require compliant network for agent users |

---

## By persona

### 000 Global

CA000, CA002, CA003, CA004, CA005, CA006, CA008, CA010, CA011, CA013, CA014, CA015, CA022, CA107

### 100 Admins

CA101, CA102, CA103, CA105, CA106

### 200 Guests

CA200, CA201, CA202, CA203, CA204, CA206

### 300 Service accounts

CA300, CA301, CA302

### 400 Agents

CA400, CA401, CA402, CA403, CA404

### 500 Break glass

CA500, CA501, CA502

### 600 Users

CA601, CA602, CA603, CA604, CA605, CA606

---

## Related

- [Levels](Levels) — where to start
- [Personas](Personas) — who policies protect
- [Naming](Naming) — how names are built
- [Deploy](Deploy) — import and enable safely
