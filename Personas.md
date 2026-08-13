# Personas

Personas answer **who** a policy protects. Number bands make policies easy to scan in Entra and in Git.

```mermaid
flowchart TB
  subgraph floor [Floor for everyone]
    G["000 Global — bare minimum for all"]
  end

  subgraph layers [Stricter layers on top]
    A["100 Admins"]
    U["200 Users"]
    Gu["300 Guests"]
    S["500 Service accounts"]
    Ag["600 Agents"]
  end

  subgraph emergency [Emergency path]
    B["400 Break glass"]
  end

  G --> A
  G --> U
  G --> Gu
  G --> S
  G --> Ag
  B -.->|excluded from most policies| G
```

## At a glance

| Band | Persona | Plain-language role |
|------|---------|---------------------|
| **000** | Global | Catch-all rules everyone must meet |
| **100** | Admins | Privileged admin roles — tighter than Global |
| **200** | Users | Standard users — compliant devices and app protection |
| **300** | Guests | External / B2B users — limited reach and sessions |
| **400** | Break glass | Emergency access only — separate, tightly controlled |
| **500** | Service accounts | Automation accounts in a dedicated group |
| **600** | Agents | AI / agent identities and agent users |

## 000 Global

These policies are the **floor**. In general they apply across persona groups as catch-alls.

Think of them as the bare minimum everyone at least follows. Other personas may add stronger rules on top. Exclusions from Global policies should be rare and carefully considered.

Examples: MFA catch-all, block legacy authentication, MFA when registering a device, session hardening on unmanaged devices.

Device compliance and mobile app protection for everyday users live under **200 Users**, not Global.

## 100 Admins

Policies for people with **privileged Entra roles** (Global Admin, Security Admin, Conditional Access Admin, and other high-impact roles).

Admins are high-value targets, so this persona raises the bar: phishing-resistant MFA, shorter sessions, stricter evaluation.

## 200 Users

Policies for **standard users** — compliant devices (Windows, macOS, Android, iOS) and app protection on unmanaged mobile.

These controls used to sit on Global; they now live in the Users band so device/app requirements target everyday users without overloading the Global floor.

## 300 Guests

Policies for **guests and other external users** (B2B collaboration, direct connect, and similar).

Guests should not get the same access surface as employees. This persona requires MFA, limits apps and admin portals (Level 5), and hardens sessions.

## 400 Break glass

Policies for **emergency access accounts** only. Filename token: `BreakGlass`.

Break-glass accounts must still work when MFA or other controls fail — and must stay tightly controlled (strong authentication, short sessions, no persistent browser).

> [!IMPORTANT]
> Add break-glass accounts to the Break glass exclude group **before** you enforce other policies. See [Exclusions](Exclusions).

Most other policies exclude these accounts so emergency access is not locked out by the baseline itself.

## 500 Service accounts

Policies for **automation and non-interactive accounts** that still sign in somehow.

These identities are **included** via the `SGU - CSB - CA500-ServiceAccounts` group (not “all users”). Controls focus on MFA, trusted locations, and continuous access evaluation.

Prefer managed / workload identities when you can; use this persona for accounts that still need Conditional Access coverage.

## 600 Agents

Policies for **Microsoft Entra agent identities and agent users**.

Default stance is restrictive: block high-risk agents, deny broad agent-resource access unless allowed, require compliant devices and trusted networks where relevant.

Agent filenames omit `L#` — treat them as a parallel track. Validate licensing and compliant-network setup before enabling. See [Named locations](Named-Locations).

Next: [Levels](Levels) · [Policies](Policies) · [Exclusions](Exclusions)
