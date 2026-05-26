# Approved Knowledge Retrieval

AI agents in healthcare member support should retrieve information from approved, current, and governed knowledge sources.

---

## Why approved retrieval matters

Healthcare AI must avoid unsupported answers.

A generic language model may produce confident but incorrect information about:

- Coverage
- Claims
- Provider network status
- Eligibility
- Prior authorization
- Pharmacy rules
- Plan-specific exceptions
- Clinical questions
- Regulatory workflows

Approved knowledge retrieval reduces hallucination and keeps answers aligned with organization-approved content.

---

## Approved source examples

- Plan documents
- Benefit summaries
- Member handbooks
- Support scripts
- Internal FAQs
- Claims explanation guides
- Pharmacy formulary documentation
- Provider directory APIs
- Eligibility APIs
- Prior authorization guidelines
- Compliance-approved response language
- Public help center pages

---

## Retrieval rules

- [ ] Use only approved sources.
- [ ] Track source version.
- [ ] Check source freshness.
- [ ] Match source to plan/line of business.
- [ ] Do not use general web search for account-specific answers.
- [ ] Do not answer beyond retrieved evidence.
- [ ] Provide uncertainty language when needed.
- [ ] Escalate when source confidence is insufficient.
- [ ] Log source reference without exposing PHI.
- [ ] Review knowledge updates regularly.

---

## Retrieval output schema

```json
{
  "retrievalStatus": "source_found",
  "sourceName": "Member ID Card Help FAQ",
  "sourceVersion": "v3.2",
  "sourceType": "approved_faq",
  "applicablePlan": "general",
  "confidence": 0.91,
  "answerAllowed": true,
  "requiresHumanReview": false
}
```

---

## When retrieval is not enough

Escalate when:

- Source is outdated
- Source does not match member plan
- Source conflicts with another source
- Request is account-specific
- Request involves clinical urgency
- Request involves complaint/grievance
- Request requires policy exception
- Confidence is low

---

## Safe answer pattern

```text
Based on the information available, I can explain the general process. For your specific claim or account details, I can connect you with the right support team.
```

This pattern is useful when general guidance is allowed but account-specific interpretation requires human or system review.
