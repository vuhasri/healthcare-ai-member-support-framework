# Human Escalation Framework

Human escalation is a core safety control in healthcare AI workflows.

AI should know when to stop, when to ask clarification, when to route to a specialist queue, and when to transfer to a human agent immediately.

---

## Escalation principles

- Escalation is not failure.
- Sensitive healthcare workflows need human judgment.
- Members should be able to ask for a person.
- AI should not continue when confidence is low.
- AI should not make unsupported coverage or clinical conclusions.
- Escalation should include useful context.
- Escalation should avoid unnecessary PHI.

---

## Escalation triggers

Escalate when any of these are detected:

| Trigger | Reason |
|---|---|
| User asks for human | Respect member preference |
| Low confidence | Avoid wrong routing/answers |
| Repeated failure | Prevent frustration |
| Complaint/frustration | May require special handling |
| Clinical urgency | Safety concern |
| Identity mismatch | Security/privacy risk |
| Account-specific claims dispute | Complex financial/plan context |
| Appeal/grievance | Regulated workflow |
| Prior authorization complexity | Plan-specific handling |
| Sensitive family/dependent issue | Privacy risk |
| AI cannot verify context | Avoid unsupported response |
| Policy exception | Requires human judgment |

---

## Escalation output schema

```json
{
  "decision": "escalate_to_human_agent",
  "escalationType": "specialist_queue",
  "targetQueue": "Claims Support",
  "reason": "Account-specific claim review required",
  "confidence": 0.72,
  "summary": "Member is asking about an unexpected bill after an urgent care visit.",
  "contextIncluded": [
    "member message",
    "authenticated status",
    "detected intent",
    "risk category"
  ],
  "privacyNotes": "No unnecessary PHI included in handoff."
}
```

---

## Handoff summary structure

A useful handoff summary should include:

1. What the member is asking
2. What has already happened in the conversation
3. Detected intent
4. Risk category
5. Authentication status
6. Suggested destination
7. Reason for escalation
8. Any member emotion/frustration signals
9. What not to repeat or ask again
10. Privacy notes

---

## Example handoff

Member message:

```text
“I called yesterday and they said my daughter’s medication needed approval. The pharmacy still says it’s not covered. I don’t know what to do.”
```

Handoff summary:

```text
Member is asking about a medication coverage/prior authorization issue for a dependent. They were previously told approval may be required, but the pharmacy still reports the medication is not covered. Route to pharmacy benefits or prior authorization support. Member appears frustrated and needs next-step guidance. Avoid making a coverage decision without specialist review.
```

---

## Escalation levels

| Level | Description | Example |
|---|---|---|
| Level 1 | AI asks clarifying question | Ambiguous request |
| Level 2 | Route to specialist queue | Claims, benefits, pharmacy |
| Level 3 | Transfer to live human agent | Frustration, complex account-specific issue |
| Level 4 | Urgent/safety escalation | Clinical urgency or safety concern |
| Level 5 | Compliance/special handling | Grievance, appeal, complaint |

---

## Human override

Human agents should be able to:

- Review AI intent classification
- Override routing
- Correct summary
- Mark AI response as incorrect
- Escalate further
- Add notes
- Flag privacy concern
- Provide feedback for improvement

Human override should be logged for quality monitoring.
