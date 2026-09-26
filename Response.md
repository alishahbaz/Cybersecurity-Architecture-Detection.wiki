# Response: Coming Soon

**Response** is the final part of the security formula:

```text
Security = Prevention + Detection + Response
                                  R
```

Detection answers:

> “Something may be wrong.”

Response answers:

> “What do we do now?”

This page is a placeholder for the next topic in the series.

---

## Response Topics to Cover

| Topic | Question |
|---|---|
| **Incident triage** | Is this a real incident? How urgent is it? |
| **Containment** | How do we stop the problem from spreading? |
| **Eradication** | How do we remove the attacker or malicious code? |
| **Recovery** | How do we restore normal operations safely? |
| **Lessons learned** | What did we learn? How do we improve prevention and detection? |

---

## Response Workflow Diagram

```mermaid
flowchart LR
  D[Detection]
  ASSESS[Assess and triage]
  CONTAIN[Contain]
  ERAD[Eradicate]
  RECOVER[Recover]
  REVIEW[Post-incident review]
  P[Improve Prevention]
  D2[Improve Detection]

  D --> ASSESS --> CONTAIN --> ERAD --> RECOVER --> REVIEW
  REVIEW --> P
  REVIEW --> D2
```

### Text version

```text
Detection --> Assess --> Contain --> Eradicate --> Recover --> Review
                                                              |
                                                              v
                                            Improve Prevention & Detection
```

Next: [Home](/README)
