# Privacy Guardrails

AI member support workflows must protect sensitive healthcare information by default.

The safest design uses minimum necessary data, approved knowledge sources, controlled logging, and clear escalation rules.

---

## Minimum necessary data model

Before sending data to an AI workflow, classify the task.

| Task | Data needed |
|---|---|
| Intent classification | Message text, channel, language, auth status |
| General FAQ response | Approved knowledge article, no member-specific PHI |
| Account-specific routing | Auth status, intent, limited member context |
| Human handoff summary | Relevant issue summary, minimized sensitive details |
| Claims-specific review | Route to human/system workflow, avoid broad AI exposure |
| Clinical/urgent issue | Escalation trigger, avoid AI diagnosis |

---

## Data minimization checklist

- [ ] Is PHI required for this step?
- [ ] Can intent be detected without member identity?
- [ ] Can fields be masked or tokenized?
- [ ] Can the AI use category-level context instead of full details?
- [ ] Is the data needed for routing or just convenience?
- [ ] Is the data needed for the human handoff?
- [ ] Does the prompt contain unnecessary history?
- [ ] Are transcripts stored only when approved?
- [ ] Are logs scrubbed?
- [ ] Are third-party model terms approved?

---

## Prompt privacy checklist

- [ ] Avoid full member profile unless needed.
- [ ] Avoid claim details unless required and approved.
- [ ] Avoid dependent names where possible.
- [ ] Avoid diagnosis/procedure details unless approved.
- [ ] Use placeholders or references instead of raw identifiers.
- [ ] Do not include tokens, secrets, auth headers, or session IDs.
- [ ] Do not include unnecessary chat history.
- [ ] Do not include internal-only policy text unless allowed.
- [ ] Do not include production logs.
- [ ] Do not use real PHI in test prompts.

---

## Approved knowledge sources

AI responses should be grounded in approved sources:

- Benefit guides
- Plan documents
- Approved FAQs
- Support scripts
- Provider directory APIs
- Claims explanation guides
- Pharmacy benefit documentation
- Internal policy libraries
- Compliance-approved language
- Public-facing help center content

The AI should state uncertainty when approved knowledge is insufficient.

---

## Logging and audit guardrails

Audit logs should capture decision quality without exposing unnecessary PHI.

Good audit fields:

```json
{
  "correlationId": "abc-123",
  "timestamp": "2026-05-26T14:30:00Z",
  "channel": "mobile_chat",
  "authenticated": true,
  "primaryIntent": "claims_question",
  "confidence": 0.86,
  "riskCategory": "account_specific_financial",
  "decision": "route_to_specialist_queue",
  "escalationReason": "claim-specific review required",
  "knowledgeSourceUsed": "claims_help_faq_v3"
}
```

Avoid:

- Raw member ID
- Full claim ID
- Full message transcript
- Tokens
- Diagnosis
- Medication details unless approved
- Full document text
- Unmasked dependent information

---

## Privacy failure examples

Risky:

```text
Send full claims history and member profile to AI for all chat requests.
```

Better:

```text
Classify intent with message text and auth status. Retrieve account-specific data only when needed, allowed, and controlled.
```

Risky:

```text
Store all AI conversations indefinitely for model training.
```

Better:

```text
Define retention, consent, access controls, and training restrictions before storing transcripts.
```

---

## Human disclosure

Where appropriate, members should understand when AI is assisting.

Example:

```text
I can help route your request and summarize the issue. A support specialist may review account-specific questions.
```

Disclosure should be clear, calm, and not overly technical.
