# Audit and Monitoring

Healthcare AI workflows should be measurable, auditable, and continuously improved.

Auditability supports quality, privacy, operational review, and responsible AI governance.

---

## Audit goals

- Track what the AI decided
- Understand why routing occurred
- Detect repeated failures
- Identify unsafe patterns
- Support human override
- Improve intent taxonomy
- Monitor privacy and escalation
- Improve member experience

---

## Recommended audit fields

```json
{
  "correlationId": "abc-123",
  "timestamp": "2026-05-26T14:30:00Z",
  "channel": "mobile_chat",
  "authenticated": true,
  "primaryIntent": "claims_question",
  "secondaryIntents": ["benefits_question"],
  "confidence": 0.86,
  "riskCategory": "account_specific_financial",
  "decision": "route_to_specialist_queue",
  "targetQueue": "Claims Support",
  "knowledgeSourceUsed": "claims_help_faq_v3",
  "escalationReason": "claim-specific review required",
  "humanOverride": false,
  "outcome": "transferred"
}
```

---

## Avoid logging

- Raw PHI
- Full message transcript unless approved
- Full member ID
- Full claim ID
- Tokens
- Session IDs
- Auth headers
- Diagnosis/procedure details
- Medication details unless approved
- Dependent information unless necessary

---

## Monitoring metrics

| Metric | Why it matters |
|---|---|
| Intent accuracy | Measures understanding quality |
| Routing accuracy | Measures correct queue selection |
| Escalation rate | Shows how often AI stops |
| Human override rate | Reveals AI decision quality |
| Repeat contact rate | Measures unresolved issues |
| First contact resolution | Measures member support quality |
| Average handle time | Measures operational impact |
| Transfer rate | Measures routing efficiency |
| Complaint detection accuracy | Supports regulated handling |
| Privacy incident rate | Measures safety |
| Low-confidence rate | Helps improve taxonomy/model |

---

## Quality review process

Recommended weekly/monthly review:

1. Review low-confidence cases
2. Review human overrides
3. Review misroutes
4. Review repeated contacts
5. Review complaint/grievance detection
6. Review AI summaries
7. Review privacy sampling
8. Update intent taxonomy
9. Update knowledge sources
10. Update escalation rules

---

## Feedback loop

```text
AI decision
    ↓
Human outcome
    ↓
Quality review
    ↓
Taxonomy/rule update
    ↓
Knowledge update
    ↓
Model/prompt evaluation
    ↓
Improved workflow
```
