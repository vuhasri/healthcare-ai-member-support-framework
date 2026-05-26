# Intent Detection Framework

Intent detection identifies what the member is trying to accomplish.

In healthcare support, intent detection must go beyond keywords because members may use unclear, emotional, or non-technical language.

---

## Common healthcare member intents

| Intent | Description | Example |
|---|---|---|
| id_card_help | Member needs ID card help | "How do I get my insurance card?" |
| claims_question | Member asks about claim status, denial, or bill | "Why did I get a bill?" |
| benefits_question | Member asks what is covered | "Is urgent care covered?" |
| eligibility_question | Member asks if coverage is active | "Am I still covered?" |
| provider_search | Member wants doctor/facility help | "Is this doctor in network?" |
| pharmacy_question | Medication, formulary, refill, coverage | "My medicine is not going through." |
| prior_authorization | Approval required before service/medication | "They said I need approval first." |
| billing_payment | Payment, invoice, premium, balance | "How do I pay this bill?" |
| technical_support | App login, crash, ID card not loading | "The app won't show my card." |
| complaint_grievance | Member expresses dissatisfaction | "Nobody is helping me." |
| clinical_urgency | Health/safety concern | "I have chest pain after taking medicine." |
| human_request | User asks for human support | "Connect me to a person." |

---

## Intent output schema

A strong intent detection result should be structured.

```json
{
  "primaryIntent": "claims_question",
  "secondaryIntents": ["benefits_question"],
  "confidence": 0.86,
  "riskCategory": "account_specific_financial",
  "requiresAuthentication": true,
  "requiresHumanReview": true,
  "suggestedNextStep": "route_to_claims_or_benefits_support",
  "detectedEntities": {
    "serviceType": "urgent care",
    "timeReference": "last week",
    "issue": "unexpected bill"
  }
}
```

---

## Confidence bands

| Confidence | Suggested handling |
|---|---|
| 0.90+ | Can proceed if low-risk and policy allows |
| 0.75–0.89 | Ask clarification or route based on rules |
| 0.50–0.74 | Clarify, route, or human review |
| Below 0.50 | Escalate or ask for simpler restatement |

Confidence must always be combined with risk and business rules.

---

## Risk categories

| Risk category | Examples | Handling |
|---|---|---|
| low_risk_navigation | App navigation, ID card location | AI can often guide |
| general_education | General benefit explanation | Use approved knowledge |
| account_specific | Claims, eligibility, billing | Authentication required |
| financial_or_plan_specific | Cost, denial, coverage | Often route or human review |
| clinical_or_safety | Symptoms, medication reaction | Escalate per policy |
| complaint_or_grievance | Dissatisfaction, formal complaint | Human/special handling |
| identity_or_access | Verification mismatch | Human/security workflow |
| regulatory_sensitive | Appeals, grievances, legal | Human review |

---

## Entity extraction

Intent detection should identify useful entities without over-collecting sensitive data.

Examples:

```json
{
  "entities": {
    "topic": "urgent care bill",
    "serviceType": "urgent care",
    "timeReference": "last week",
    "memberEmotion": "confused",
    "mentionedDocuments": ["bill"],
    "languagePreference": "English"
  }
}
```

Avoid unnecessary extraction of sensitive health details unless required and approved.

---

## Clarifying questions

Use clarifying questions when the intent is unclear.

Poor:

```text
Please provide more details.
```

Better:

```text
Are you asking about a claim, a bill, or whether a service is covered?
```

Healthcare support should reduce confusion quickly.

---

## Testing intent detection

Test with:

- Short messages
- Emotional messages
- Misspellings
- Multilingual phrases
- Ambiguous healthcare terms
- Multiple intents in one message
- Complaint language
- Urgent clinical phrases
- Account-specific requests
- Requests for human agent
