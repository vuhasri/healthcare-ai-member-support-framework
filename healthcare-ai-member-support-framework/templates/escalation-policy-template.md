# Escalation Policy Template

## Workflow

**Workflow name:**  
**Owner:**  
**Date:**  

---

## Escalation triggers

- [ ] User asks for human
- [ ] Low confidence
- [ ] Repeated failure
- [ ] Complaint/frustration
- [ ] Clinical urgency
- [ ] Identity mismatch
- [ ] Claims/benefits exception
- [ ] Prior authorization complexity
- [ ] Appeal or grievance
- [ ] Policy exception
- [ ] Privacy concern
- [ ] Other:

---

## Escalation destinations

| Trigger | Destination | Required summary fields |
|---|---|---|
| Claims question | Claims Support | Intent, summary, auth status |
| Complaint | Complaint workflow | Summary, sentiment, timestamps |
| Clinical urgency | Human/clinical path | Minimal summary, urgency marker |

---

## Human handoff requirements

- [ ] Detected intent
- [ ] Member summary
- [ ] Authentication status
- [ ] Risk level
- [ ] Reason for escalation
- [ ] Suggested queue
- [ ] Privacy note
- [ ] Conversation reference

---

## Human override

Describe how human agents can correct or override AI decisions.

---

## Monitoring

How often will escalations be reviewed?
