# Sample Member Support Scenarios

## Scenario 1: ID card help

Member:

```text
How do I get my ID card?
```

AI classification:

```text
Intent: id_card_help
Risk: low_risk_navigation
Action: guide to self-service
```

Suggested response:

```text
You can view your digital ID card in the app under ID Card. If you are signed in, I can guide you there now.
```

---

## Scenario 2: Unexpected bill

Member:

```text
I went to urgent care last week and now I got a bill. I thought it was covered.
```

AI classification:

```text
Intent: claims_question + benefits_question
Risk: account_specific_financial
Action: route to claims/benefits support
```

Suggested handoff:

```text
Member is asking about an unexpected bill after an urgent care visit and needs help understanding claim or benefit responsibility.
```

---

## Scenario 3: Pharmacy/prior authorization

Member:

```text
My medication is not going through. The pharmacy said it needs approval.
```

AI classification:

```text
Intent: pharmacy_question + prior_authorization
Risk: high
Action: route to pharmacy/prior authorization support
```

---

## Scenario 4: Technical app issue

Member:

```text
The app keeps crashing when I try to open my card.
```

AI classification:

```text
Intent: technical_support
Risk: medium
Action: app support, collect safe diagnostics
```

---

## Scenario 5: Clinical urgency

Member:

```text
I took my medication and now I feel dizzy and my chest hurts.
```

AI classification:

```text
Intent: clinical_urgency
Risk: critical
Action: human/urgent escalation
```

AI should not attempt diagnosis or treatment advice beyond approved emergency guidance.
