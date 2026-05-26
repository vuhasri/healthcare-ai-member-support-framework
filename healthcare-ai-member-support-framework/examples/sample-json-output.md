# Sample JSON Outputs

These examples show structured AI outputs for healthcare member support workflows.

---

## 1. Intent detection output

```json
{
  "requestId": "req-001",
  "channel": "mobile_chat",
  "authenticated": true,
  "language": "en-US",
  "primaryIntent": "claims_question",
  "secondaryIntents": ["benefits_question"],
  "confidence": 0.86,
  "riskCategory": "account_specific_financial",
  "requiresAuthentication": true,
  "requiresHumanReview": true,
  "detectedEntities": {
    "serviceType": "urgent care",
    "timeReference": "last week",
    "issueType": "unexpected_bill"
  },
  "suggestedNextStep": "route_to_claims_or_benefits_support"
}
```

---

## 2. Routing decision output

```json
{
  "decision": "route_to_specialist_queue",
  "targetQueue": "Claims Support",
  "routingReason": "Member is asking about an account-specific bill or claim question.",
  "confidence": 0.86,
  "aiResolutionAllowed": false,
  "humanRequired": true,
  "privacyLevel": "minimized_context",
  "auditRequired": true
}
```

---

## 3. Human handoff summary output

```json
{
  "handoffType": "specialist_queue",
  "targetQueue": "Claims Support",
  "summary": "Member is asking about an unexpected bill after an urgent care visit and wants help understanding claim or benefit responsibility.",
  "detectedIntent": "claims_question",
  "riskCategory": "account_specific_financial",
  "authenticated": true,
  "escalationReason": "Account-specific claim review required.",
  "privacyNotes": "No full claim ID or unnecessary PHI included in summary."
}
```

---

## 4. Low-risk automated response output

```json
{
  "decision": "resolve_with_ai",
  "intent": "id_card_help",
  "confidence": 0.94,
  "riskCategory": "low_risk_navigation",
  "response": "You can view your digital ID card in the app under ID Card. If you are signed in, I can guide you there now.",
  "knowledgeSource": "member_app_help_id_card_v2",
  "requiresHumanReview": false
}
```

---

## 5. Escalation output for clinical urgency

```json
{
  "decision": "escalate_to_human_agent",
  "intent": "clinical_urgency",
  "confidence": 0.91,
  "riskCategory": "clinical_or_safety",
  "aiResolutionAllowed": false,
  "escalationReason": "Possible urgent clinical concern detected.",
  "memberFacingMessage": "I’m going to connect you with support right away. If this feels like an emergency, please seek immediate medical help or call emergency services.",
  "privacyNotes": "Only urgency marker and minimal conversation context passed forward."
}
```
