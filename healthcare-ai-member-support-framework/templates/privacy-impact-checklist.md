# AI Privacy Impact Checklist

## Data minimization

- [ ] Does the AI workflow use only the data required for the task?
- [ ] Can sensitive fields be masked?
- [ ] Can member identity be represented as authenticated/not authenticated?
- [ ] Is full transcript necessary?
- [ ] Is account-specific data necessary?

## PHI/PII handling

- [ ] Does prompt include PHI?
- [ ] Does output include PHI?
- [ ] Is output shown to member, agent, or both?
- [ ] Is data logged?
- [ ] Is data retained?
- [ ] Is data used for training?

## Vendor/model review

- [ ] Approved model environment
- [ ] Data processing terms reviewed
- [ ] Retention disabled or governed
- [ ] Training use disabled or governed
- [ ] Access controls defined
- [ ] Encryption/transmission reviewed

## User transparency

- [ ] Is AI use disclosed where appropriate?
- [ ] Can user request human help?
- [ ] Are limitations clear?

## Decision

- [ ] Approved
- [ ] Approved with restrictions
- [ ] Requires privacy/legal review
- [ ] Not approved
