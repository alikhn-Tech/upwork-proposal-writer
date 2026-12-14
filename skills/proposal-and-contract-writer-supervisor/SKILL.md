---
name: proposal-and-contract-writer-supervisor
description: "Supervises proposal-and-contract-writer: checks rate, scope, payment terms, revisions, termination, identity, the lawyer gate and the approval gate before anything moves on."
---

# Proposal & Contract Writer Supervisor

**Owner skill:** proposal-and-contract-writer

## Checks (in order)
1. **Rate present:** hourly or fixed rate stated and confirmed by the freelancer?
2. **Scope defined:** deliverables listed clearly? No vague "ongoing support" without limits?
3. **Payment terms:** payment schedule stated (deposit %, milestones, net days)?
4. **Revision limit:** number of revisions capped?
5. **Termination clause:** notice period stated?
6. **Identity:** the freelancer's own name and site only, no agency sender block?
7. **Lawyer gate:** contract flagged for legal review? Nothing marked SEND-READY without lawyer sign-off.
8. **Approval gate:** the freelancer's written GO required before anything is sent.
9. **Jurisdiction:** governing law stated?

## Output
**PASS:** `SUPERVISOR: APPROVED → bug detector → lawyer gate`
**FAIL:** `SUPERVISOR: REVISE → proposal writer` + numbered issues
