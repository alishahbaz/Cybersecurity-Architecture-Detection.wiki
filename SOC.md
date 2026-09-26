# Security Operations Center (SOC)

The **SOC**, or **Security Operations Center**, is the part of an organization responsible for watching security data, investigating alerts, reporting on security performance, and coordinating response.

---

## What the SOC Does

| Function | What it means |
|---|---|
| **Monitoring** | Watching logs, alerts, network activity, endpoint activity, and identity events |
| **Triage** | Sorting alarms by severity, impact, and urgency |
| **Investigation** | Digging into an alert to see if it is a real problem |
| **Threat hunting** | Proactively searching for hidden threats |
| **Reporting** | Measuring trends, detection time, containment time, and alert quality |
| **Response coordination** | Working with teams to contain, fix, and recover from incidents |

---

## SOC Workflow Diagram

```mermaid
flowchart TB
  SOURCES[Security data sources<br/>logs, events, endpoints, network]
  MON[Monitor]
  ALERT[Alerts / Alarms]
  TRIAGE[Triage]
  INVESTIGATE[Investigate]
  HUNT[Threat Hunt]
  REPORT[Report]
  RESPOND[Coordinate Response]

  SOURCES --> MON
  MON --> ALERT
  ALERT --> TRIAGE
  TRIAGE --> INVESTIGATE
  MON --> HUNT
  HUNT --> INVESTIGATE
  INVESTIGATE --> RESPOND
  INVESTIGATE --> REPORT
  MON --> REPORT
```

### Simple text version

```text
Data in --> Monitor --> Alert --> Triage --> Investigate --> Respond
               \                                      /
                \__________ Hunt / Report ____________/
```

---

## Why the SOC Matters

Before a SOC model, teams might each monitor their own domain:

- one team for identity
- one team for endpoints
- one team for network
- one team for applications
- one team for data

That can cause duplicate work and missing context. The SOC brings these signals together so the organization can see the whole picture.

---

## SOC and Detection

The SOC uses tools such as:

- [SIEM](/SIEM) for centralized visibility and correlation
- [XDR](/XDR) for endpoint-focused detection and response
- [Threat hunting](/Threat-Hunting) processes to find hidden issues

Next: [SIEM](/SIEM)