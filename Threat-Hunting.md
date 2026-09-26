# Threat Hunting

**Threat hunting** is a proactive way to find threats that have not yet triggered an alarm.

Normal investigation is reactive:

```text
Alarm fires --> analyst investigates
```

Threat hunting is proactive:

```text
Analyst forms hypothesis --> searches for evidence --> finds hidden threat
```

---

## Why Hunting Matters

According to the transcript, the Ponemon Institute’s Cost of a Data Breach survey showed large delays:

- **Mean Time to Identify, MTTI** — about **200 days**
- **Mean Time to Contain, MTTC** — about **70 days**

Combined, that is about **270 days** from attack to resolution.

```mermaid
flowchart LR
  Recon[Reconnaissance<br/>attacker studies weak points]
  Attack[Attack / Breach]
  Dwell[Dwell Time<br/>attacker remains hidden]
  Aware[Organization Aware<br/>MTTI ≈ 200 days in example]
  Contain[Contain / Resolve<br/>MTTC ≈ 70 days in example]

  Recon --> Attack --> Dwell --> Aware --> Contain
```

### Text version

```text
Recon --> Attack --> Dwell Time --> Aware (MTTI) --> Contain (MTTC)
          ^              |
          |              v
          +-- threat hunting tries to move awareness earlier
```

The goal is to move awareness earlier. If we cannot prevent an attack, we want to detect it as soon as possible.

---

## Investigation vs Threat Hunting

| Type | Investigation | Threat Hunting |
|---|---|---|
| Trigger | Alarm or alert | Hypothesis, intuition, threat intelligence |
| Mindset | Reactive | Proactive |
| Question | “Why did this alarm fire?” | “What might be hiding that we have not found?” |
| Tools | SIEM, XDR, forensics | SIEM, XDR, endpoint data, network data, threat intelligence |
| Outcome | Confirm, dismiss, or respond to an incident | Find earlier threats, improve detections, reduce dwell time |

---

## Threat Hunting Process

```mermaid
flowchart TB
  HYP[1. Build a hypothesis]
  PLAN[2. Define scope and search plan]
  DATA[3. Query SIEM, XDR, endpoint, network, or identity data]
  FIND[4. Review findings]
  VALIDATE[5. Validate and enrich]
  RESPOND[6. Trigger response or improve detection]

  HYP --> PLAN --> DATA --> FIND
  FIND -->|No evidence| HYP
  FIND -->|Possible evidence| VALIDATE --> RESPOND
  RESPOND -->|Feed lessons learned| HYP
```

---

## What Is a Hunting Hypothesis?

A hypothesis is a testable guess.

Examples:

```text
Hypothesis 1:
 An attacker may be using stolen credentials from a specific geographic region.
 Search: failed logins, successful logins, new client IPs, and unusual time patterns.

Hypothesis 2:
 A malware family may have dropped a rare file hash on endpoints.
 Search: XDR endpoints for that file hash using federated search.

Hypothesis 3:
 An insider may be exfiltrating large data volumes after hours.
 Search: large outbound transfers, unusual file access, off-hours activity.
```

---

## Hunting Uses the Same Tools

Threat hunters use:

- [SIEM](/SIEM) to search historical and correlated data
- [XDR](/XDR) to search endpoint data and perform federated searches
- network and identity data where available
- threat intelligence and indicators of compromise, IoCs

The difference is not always the tool. The difference is the mindset:

> “There may already be a problem. Let us look for it before the alarm tells us.”

---

## Indicators of Compromise, IoCs

IoCs are signs that something may be wrong. Examples include:

- file hashes
- malicious IP addresses
- suspicious domains
- unusual process names
- rare command-line arguments
- unexpected privilege escalation
- unusual login locations or times

---

## Result of Good Hunting

Good threat hunting can:

- reduce dwell time
- find hidden intrusions earlier
- improve detection rules
- validate the value of prevention controls
- give the SOC better instincts

Next: [Response](/Response)
