# Issue Summarization Framework

Issue summarization reduces repetition and improves handoff quality.

Healthcare members often repeat the same issue across chat, call center, specialist queues, and follow-up interactions. AI-generated summaries can improve member experience when they are accurate, neutral, concise, and privacy-aware.

---

## Summary goals

A good summary should be:

- Short
- Accurate
- Neutral
- Actionable
- Privacy-minimized
- Useful for routing
- Useful for human agents
- Free from unsupported conclusions

---

## Summary types

| Type | Purpose |
|---|---|
| Routing summary | Helps determine queue/team |
| Agent handoff summary | Helps human agent continue support |
| Post-call summary | Reduces after-call work |
| Member-facing recap | Confirms understanding |
| Audit summary | Supports quality review |

---

## Summary structure

Recommended structure:

```json
{
  "memberNeed": "What the member wants",
  "issueContext": "Relevant context from the conversation",
  "detectedIntent": "Intent category",
  "riskLevel": "Low/medium/high/critical",
  "nextStep": "Resolve, route, or escalate",
  "notesForAgent": "Short operational note",
  "privacyNotes": "What sensitive data was minimized"
}
```

---

## Example

Member message:

```text
“I went to urgent care last week and now I received a bill. I thought urgent care was covered.”
```

Summary:

```text
Member is asking about an unexpected bill after an urgent care visit and wants to understand claim or benefit responsibility. This appears to be an account-specific claims/benefits question and should be routed to claims or benefits support.
```

---

## Avoid overstatement

Do not say:

```text
The member was incorrectly billed.
```

Unless verified.

Say:

```text
The member believes they may have received an unexpected bill and needs help reviewing claim or benefit responsibility.
```

---

## Sensitive data handling

- Do not include full member ID in summary.
- Do not include full claim ID unless required.
- Avoid diagnosis or procedure details when not needed.
- Avoid dependent names unless necessary and approved.
- Avoid copying full transcripts.
- Use minimal relevant context.

---

## Summary quality checklist

- [ ] Does it capture the member’s need?
- [ ] Does it avoid unsupported conclusions?
- [ ] Is it short enough for an agent to read quickly?
- [ ] Does it include the suggested route?
- [ ] Does it mention risk/escalation reason?
- [ ] Does it avoid unnecessary PHI?
- [ ] Can a human agent continue without asking the member to repeat everything?
- [ ] Is it written in plain language?
- [ ] Is it neutral and non-blaming?
- [ ] Is it useful for audit or quality review?
