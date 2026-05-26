# Framework Principles

AI agents in healthcare member support should be designed as governed workflow systems, not generic chatbots.

---

## Principle 1: AI should orchestrate support, not operate without boundaries

A healthcare AI agent should coordinate a workflow:

```text
Understand request
        ↓
Check context
        ↓
Apply rules
        ↓
Retrieve approved knowledge
        ↓
Summarize issue
        ↓
Resolve, route, or escalate
```

It should not freely answer every healthcare-related question.

---

## Principle 2: Member safety and trust are more important than automation

Automation is useful only when it improves member experience safely.

A high automation rate is not success if it creates:

- Incorrect answers
- Privacy exposure
- Poor escalation
- Member frustration
- Unclear responsibility
- Unsafe clinical handling
- Unsupported coverage conclusions

---

## Principle 3: Use approved knowledge sources only

Healthcare support answers should come from approved sources such as:

- Plan documents
- Benefit guides
- Support scripts
- Internal FAQs
- Policy libraries
- Provider directory APIs
- Claims explanation guides
- Pharmacy benefit documentation
- Compliance-approved language

The AI should not invent plan-specific or clinical answers.

---

## Principle 4: Use minimum necessary data

Do not pass all member data into the AI workflow by default.

Ask:

```text
What is the task?
What data is required?
Can we classify intent without PHI?
Can we summarize without unnecessary details?
Can we route using limited context?
Can sensitive fields be masked?
```

---

## Principle 5: Confidence is not enough

A high model confidence score does not automatically mean the answer is safe.

Routing and resolution decisions should consider:

- Confidence
- Risk category
- Authentication status
- Plan-specific sensitivity
- Clinical urgency
- Complaint/grievance language
- Regulatory handling
- Member sentiment
- Business rules
- Human-required policies

---

## Principle 6: Escalation is a safety feature

Human escalation is not failure. It is required when a request is sensitive, unclear, emotional, urgent, regulated, or outside approved AI boundaries.

---

## Principle 7: AI should reduce repetition

A strong AI support workflow should produce concise handoff summaries so members do not repeat the same story across chat, call center, or specialist queues.

---

## Principle 8: Auditability matters

Healthcare AI workflows should leave an audit trail:

- Detected intent
- Confidence score
- Knowledge source used
- Privacy rule applied
- Routing decision
- Escalation reason
- Human override
- Outcome

Audit logs should avoid unnecessary PHI.
