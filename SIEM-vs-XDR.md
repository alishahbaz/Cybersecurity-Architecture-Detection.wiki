# SIEM vs XDR

SIEM and XDR are related but different. The best message is not:

```text
SIEM versus XDR
```

but:

```text
SIEM plus XDR
```

They can complement each other.

---

## Quick Comparison

| Area | SIEM | XDR |
|---|---|---|
| Full name | Security Information and Event Management | Extended Detection and Response |
| Origin | Often from log management or network monitoring vendors | Grew out of EDR, Endpoint Detection and Response |
| Main approach | Centralize data, correlate, alert, report | Endpoint agents, coordinated response, federated search |
| Data model | Large central security database | Local endpoint data plus just-in-time queries |
| Primary strength | Cross-domain visibility and correlation | Endpoint investigation and automated response |
| Alerting | Strong when data is centralized and rules are tuned | Strong for endpoint-focused detections |
| Response | Usually triggers workflows or integrations | Can perform response actions on endpoints |
| Cost driver | Volume of data ingested and stored | Number of endpoints, agents, and response capabilities |
| Typical user | Security analysts, SIEM analysts, SOC teams | Endpoint analysts, threat hunters, incident responders |

---

## How They Fit Together

```mermaid
flowchart TB
  A[All security domains<br/>identity, endpoint, network, app, data]
  SIEM[SIEM<br/>central visibility, correlation, alerts]
  XDR[XDR<br/>endpoint detection, response, federated search]
  END[Endpoint agents]
  LOCAL[Local search and response]

  A --> SIEM
  A --> XDR
  SIEM -->|alerts, context, data| XDR
  XDR -->|endpoint findings| SIEM
  XDR --> END
  END --> LOCAL
  XDR -->|federated search| END
  END -->|match only| XDR
```

### Text version

```text
All data sources
     |
     v
  SIEM: central alerts and correlation
     |
     v
  XDR: endpoint investigation and response
     |
     v
  Federated search asks local systems:
  "Do you have this indicator?"
```

---

## Why Both?

### SIEM advantages

SIEM is useful when:

- you need a single view across many systems
- one attack produces signals in multiple domains
- you need historical data in one place
- you need policy-based rules and reporting
- you want to measure trends for management

### XDR advantages

XDR is useful when:

- you need detailed endpoint investigation
- you want automated containment on endpoints
- you want to search many systems without moving all data
- you want to respond close to the attack source
- you want to complement SIEM alerts with local context

---

## A Practical Workflow

```mermaid
flowchart LR
  S1[SIEM detects unusual pattern]
  S2[Creates high-quality alarm]
  S3[Analyst opens incident]
  S4[XDR searches endpoints for related indicators]
  S5[XDR returns matching endpoints only]
  S6[Analyst contains or investigates]
  S7[Results feed back into SIEM rules/reports]

  S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7
```

### Go Fish Analogy

A federated search is like asking a room of players:

> “Does anyone have a file hash for this malware?”

Each endpoint looks in its local hand. Only endpoints with a match return data.

That is more efficient than forcing every endpoint to upload all its data to the central database first.

---

## Bottom Line

| Need | Better fit |
|---|---|
| Cross-domain correlation | SIEM |
| Historical centralized search | SIEM |
| Endpoint compromise investigation | XDR |
| Automated endpoint response | XDR |
| Efficient local search | XDR federated search |
| Overall detection program | SIEM + XDR |

Next: [Threat Hunting](/Threat-Hunting)
