# XDR: Extended Detection and Response

**XDR** stands for **Extended Detection and Response**. It grew out of **EDR**, or **Endpoint Detection and Response**.

---

## Where XDR Came From

With **EDR**, an agent is installed on endpoint systems such as servers, desktops, and laptops.

That agent can:

- monitor local activity
- detect suspicious behavior
- perform some response actions locally

The idea is to push detection and response closer to the source of the attack.

**XDR** extends that idea by providing a broader coordination layer. It can bring information up from endpoints and other sources to give a more comprehensive view.

---

## Top-Down vs Bottom-Up

SIEM traditionally used a bottom-up approach:

```text
Many systems send data up to a central database.
The central system analyzes everything.
```

XDR is more top-down:

```text
Agents live on endpoints.
The XDR platform coordinates them.
Response can happen close to the endpoint when appropriate.
```

---

## XDR Diagram

```mermaid
flowchart TB
  subgraph Devices["Endpoints / Devices"]
    S[Server]
    D[Desktop]
    L[Laptop]
  end

  subgraph Agents["EDR/XDR Agents"]
    SA[Server Agent]
    DA[Desktop Agent]
    LA[Laptop Agent]
  end

  XDR[XDR Console]
  SIEM[SIEM]

  S --> SA
  D --> DA
  L --> LA

  SA -->|local telemetry and alerts| XDR
  DA -->|local telemetry and alerts| XDR
  LA -->|local telemetry and alerts| XDR

  XDR -->|alerts, data, queries| SIEM
  SIEM -->|context, searches, alerts| XDR

  XDR -->|Federated search: do you have this IoC?| SA
  XDR -->|Federated search: do you have this IoC?| DA
  XDR -->|Federated search: do you have this IoC?| LA

  SA -->|match only| XDR
  DA -->|match only| XDR
  LA -->|match only| XDR
```

### Text version

```text
Endpoints:
 Server, Desktop, Laptop
      |
      v
 Agents collect local activity
      |
      v
 XDR coordinates detection and response
      |
      v
 Optional integration with SIEM
```

---

## Key XDR Ideas

### 1. Endpoint Agents

XDR platforms often use agents on endpoints. These agents can:

- collect process information
- collect file activity
- detect suspicious behavior
- isolate or block a device if needed
- support forensic investigation

---

### 2. Local Response

XDR can automate response close to the endpoint.

Examples:

- quarantine a laptop
- kill a suspicious process
- block a file hash
- isolate a server from the network

---

### 3. Federated Search

**Federated search** lets the XDR platform ask many systems to search their local data for a condition.

Example:

```text
Analyst: "Does anyone have file hash ABC123?"
Server 1:  No
Desktop 2: No
Laptop 3:  Yes — process X on user Y

Only the matching result is returned.
```

This is similar to the card game **Go Fish**:

> “Does anyone have any threes?”

Each player checks their hand and gives up only the matching cards.

---

### 4. Just-in-Time Data Collection

Instead of pre-storing every piece of data in one huge central database, XDR can leave data in place and collect it when needed.

This can help reduce data storage and processing costs.

---

## XDR Strengths

| Strength | Why it matters |
|---|---|
| Endpoint focus | Detailed visibility where attacks often start |
| Automated response | Faster containment at the endpoint |
| Federated search | Efficient searching without centralizing all data |
| Integration potential | Can work with SIEM and other security tools |

---

## XDR Challenges

| Challenge | Why it matters |
|---|---|
| Agent coverage | Systems without agents are blind spots |
| Data quality | Weak endpoint data limits detection |
| Integration complexity | Multiple products need to work together |
| Alert quality | XDR still needs good triggers and investigations |

---

## XDR and SIEM

XDR is not simply “SIEM replacement.” They can complement each other.

- SIEM is good at central correlation and high-quality alerts.
- XDR is good at endpoint investigation and automated response.
- A SIEM alert can trigger an XDR investigation.
- XDR can query local systems using federated search.

See: [SIEM vs XDR](/SIEM-vs-XDR)

Next: [Threat Hunting](/Threat-Hunting)
