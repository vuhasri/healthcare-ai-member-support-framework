# Implementation Roadmap

A healthcare AI member support workflow should be implemented in phases.

---

## Phase 1: Discovery and governance

- Define business goals
- Identify member support pain points
- Map current queues and workflows
- Define approved AI use cases
- Define restricted use cases
- Identify privacy/compliance stakeholders
- Define success metrics
- Define escalation policies
- Define audit requirements
- Define human override model

Deliverables:

- Use case list
- Intent taxonomy draft
- Privacy impact checklist
- Escalation policy
- Success metrics

---

## Phase 2: Intent taxonomy and routing foundation

- Create intent taxonomy
- Map intents to queues
- Define risk categories
- Define confidence thresholds
- Define clarifying questions
- Define routing output schema
- Test with real-world sample messages without PHI
- Review with support operations

Deliverables:

- Intent taxonomy
- Routing rules
- Sample JSON output
- Test scenarios

---

## Phase 3: Approved knowledge retrieval

- Identify approved sources
- Define source ownership
- Define update cadence
- Add metadata/versioning
- Define retrieval boundaries
- Define when answer is allowed
- Define when escalation is required

Deliverables:

- Knowledge source registry
- Retrieval policy
- Source versioning plan

---

## Phase 4: Summarization and human handoff

- Define handoff summary structure
- Define privacy-minimized summary rules
- Build agent-assist summary view
- Test summary accuracy
- Allow human correction
- Log overrides

Deliverables:

- Summary template
- Handoff workflow
- Human correction process

---

## Phase 5: Low-risk AI resolution

Start with:

- ID card help
- App navigation
- General FAQs
- Provider search guidance
- Communication preference guidance

Avoid initial automation for:

- Claim denial decisions
- Appeals/grievances
- Clinical urgency
- Complex coverage exceptions

Deliverables:

- Low-risk automation pilot
- Monitoring dashboard
- Safety review

---

## Phase 6: Monitoring and continuous improvement

- Track metrics
- Review misroutes
- Review escalations
- Review privacy issues
- Update rules
- Improve prompts
- Refresh knowledge sources
- Expand only after safety review

Deliverables:

- Monthly quality review
- Updated taxonomy
- Updated knowledge base
- Updated governance checklist
