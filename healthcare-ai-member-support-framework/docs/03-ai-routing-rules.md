# AI Routing Rules

Smart routing sends the member request to the correct support path.

AI routing should combine intent detection with authentication status, risk level, confidence, business rules, line of business, language, queue availability, and escalation policies.

---

## Routing decision model

```text
Detected intent
        +
Confidence score
        +
Risk category
        +
Authentication status
        +
Business rules
        +
Queue mapping
        +
Privacy constraints
        ↓
Routing decision
```

---

## Example routing table

| Primary intent | Risk | Default route | AI resolution allowed? |
|---|---|---|---|
| id_card_help | Low | Self-service / digital ID card help | Yes |
| provider_search | Medium | Provider search workflow | Yes, with approved source |
| claims_question | Medium/High | Claims support queue | Limited |
| benefits_question | Medium | Benefits support or approved FAQ | Limited |
| eligibility_question | High | Eligibility support queue | No, account-specific |
| pharmacy_question | Medium/High | Pharmacy support | Limited |
| prior_authorization | High | Prior auth support | No or restricted |
| complaint_grievance | High | Complaint/grievance workflow | No |
| clinical_urgency | Critical | Human/clinical escalation | No |
| technical_support | Low/Medium | App support | Yes |
| human_request | N/A | Human agent | No |

---

## Routing output schema

```json
{
  "routingDecision": "route_to_specialist_queue",
  "targetQueue": "Claims Support",
  "routingReason": "Account-specific claim/bill question detected",
  "confidence": 0.86,
  "requiresAuthentication": true,
  "humanRequired": true,
  "summaryForQueue": "Member is asking about an unexpected bill after an urgent care visit."
}
```

---

## Queue mapping examples

```json
{
  "claims_question": {
    "defaultQueue": "Claims Support",
    "requiresAuthentication": true,
    "aiResolutionAllowed": false
  },
  "id_card_help": {
    "defaultQueue": "Digital Self-Service",
    "requiresAuthentication": true,
    "aiResolutionAllowed": true
  },
  "technical_support": {
    "defaultQueue": "Digital App Support",
    "requiresAuthentication": false,
    "aiResolutionAllowed": true
  },
  "clinical_urgency": {
    "defaultQueue": "Human Escalation",
    "requiresAuthentication": false,
    "aiResolutionAllowed": false
  }
}
```

---

## Routing safeguards

- [ ] Do not route clinical urgency to a generic queue.
- [ ] Do not auto-resolve complaints or grievances.
- [ ] Do not provide account-specific answers without authentication.
- [ ] Do not route based only on keywords.
- [ ] Do not ignore member language preference.
- [ ] Do not lose context during transfer.
- [ ] Do not expose unnecessary PHI in routing notes.
- [ ] Do not route low-confidence cases automatically.
- [ ] Do not override human request for support.
- [ ] Do not use AI routing without audit logging.

---

## Routing quality metrics

Track:

- Routing accuracy
- Transfer rate
- Repeat contact rate
- First contact resolution
- Average handle time
- Member satisfaction
- Human override rate
- Escalation rate by intent
- Low-confidence routing rate
- Privacy incidents or near misses
