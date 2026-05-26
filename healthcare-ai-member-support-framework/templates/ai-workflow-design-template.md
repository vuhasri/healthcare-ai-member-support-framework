# AI Workflow Design Template

## Workflow name

**Name:**  
**Owner:**  
**Date:**  
**Channel:** Mobile app / chat / call center / portal / email  
**Status:** Draft / Pilot / Production  

---

## Business problem

What member support problem does this workflow solve?

---

## Member scenario

Example member message:

```text

```

---

## Intended AI role

- [ ] Intent detection
- [ ] Issue summarization
- [ ] Knowledge retrieval
- [ ] Routing decision
- [ ] Agent assist
- [ ] Automated response
- [ ] Human escalation
- [ ] Audit support

---

## Data required

| Data | Required? | Why needed? | Sensitive? | Minimization approach |
|---|---|---|---|---|
| Message text | Yes | Detect intent | Possible | Remove unnecessary history |
| Auth status | Yes | Determine account-specific handling | No/Low | Use boolean |
| Member ID | No/Maybe | Account-specific workflow | Yes | Use tokenized reference |

---

## Intent and risk

**Primary intent:**  
**Risk category:**  
**Confidence threshold:**  
**Authentication required:** Yes / No  
**Human review required:** Yes / No  

---

## Knowledge sources

| Source | Approved? | Owner | Version | Refresh cadence |
|---|---|---|---|---|
|  |  |  |  |  |

---

## Routing / escalation logic

Describe when the AI resolves, routes, or escalates.

---

## Audit fields

List what will be logged.

---

## Privacy review

- [ ] Minimum necessary data used
- [ ] PHI/PII minimized
- [ ] Prompt logging reviewed
- [ ] Transcript retention reviewed
- [ ] Vendor/model terms reviewed
- [ ] Human disclosure reviewed

---

## Release decision

- [ ] Approved for pilot
- [ ] Needs revision
- [ ] Not approved
