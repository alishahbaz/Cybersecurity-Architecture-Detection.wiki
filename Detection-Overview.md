# Detection Overview

**Detection** is the middle part of the security formula:

```text
Security = Prevention + Detection + Response
                 D
```

Detection means getting information from all security domains, feeding it into a monitoring system, and turning that information into useful awareness.

---

## The Four Detection Activities

| Activity | Question it answers | Example |
|---|---|---|
| **Monitor** | What is happening right now? | Collecting logs from firewalls, servers, identity systems, and endpoints |
| **Analyze** | What is suspicious? | Correlating failed logins, unusual geography, and endpoint alerts |
| **Report** | Are we getting better or worse? | Monthly alarm counts, resolution times, breach duration |
| **Threat hunt** | What might be hidden that we do not have an alarm for? | Searching for a known attacker technique before an alert fires |

---

## Detection Pipeline Diagram

```mermaid
flowchart LR
  subgraph Sources["Security Domains / Data Sources"]
    IAM[Identity & Access]
    EP[Endpoint]
    NET[Network]
    APP[Application]
    DATA[Data]
  end

  MON[Monitor<br/>Collect logs, events, and flow data]
  ANA[Analyze<br/>Correlate, rules, anomalies, trends]
  REP[Report<br/>Dashboards, metrics, management reports]
  HUNT[Threat Hunt<br/>Proactive hypothesis-driven search]
  ALARM[Alarms / Alerts]
  SOC[SOC / Analysts]

  IAM --> MON
  EP --> MON
  NET --> MON
  APP --> MON
  DATA --> MON

  MON --> ANA
  ANA --> REP
  ANA --> HUNT
  MON --> ALARM
  ANA --> ALARM
  HUNT --> ALARM
  ALARM --> SOC
```

### Text version

```text
Identity + Endpoint + Network + Application + Data
              |
              v
        Monitor (collect)
              |
              v
        Analyze (correlate, rules, anomalies)
         /                    \
      Report               Threat Hunt
         \                    /
          v                  v
        Alarms / Alerts / Investigations
              |
              v
              SOC
```

---

## Who Does Detection?

Detection is usually performed by the **Security Operations Center**, or **SOC**. The SOC is the organization of people, processes, and technology that watches for problems, investigates alerts, and reports on security posture.

Key technologies used by the SOC include:

- **SIEM** — central monitoring and correlation platform
- **XDR** — extended detection and response, often endpoint-focused

---

## Detection Is Not the Same as Response

Detection says:

> “Something suspicious may be happening.”

Response says:

> “Now what do we do about it?”

This Wiki focuses on detection. The [Response](/Response) page is the placeholder for the next topic.

Next: [SOC](/SOC)
