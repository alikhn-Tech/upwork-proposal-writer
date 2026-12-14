---
name: proposal-contract-bug-detector
description: "Bug detector for proposal-and-contract-writer: tests rate, scope, terms, identity, secrets, the lawyer gate and the approval gate, and reports each bug with a fix."
---

# Proposal & Contract Bug Detector

**Owner:** proposal-and-contract-writer
**Supervisor:** proposal-and-contract-writer-supervisor

## Bug tests

| # | Test | Pass | Bug if |
|---|---|---|---|
| 1 | Rate | Stated and confirmed | Blank or assumed |
| 2 | Scope | Specific deliverables listed | Vague or open-ended |
| 3 | Payment terms | Schedule defined | Missing |
| 4 | Revision cap | Number stated | Unlimited revisions implied |
| 5 | Termination | Notice period stated | Missing |
| 6 | Identity | Freelancer's own name and site | Agency name or email |
| 7 | Lawyer gate | Flagged for review | Marked SEND-READY without sign-off |
| 8 | Approval | AWAITING GO | Sent without GO |
| 9 | Jurisdiction | Law stated | Blank |
| 10 | No secrets | No bank details, ID or keys | Any sensitive data present |
| 11 | Real facts | Every claim is in the profile or chat | Invented client, review or number |

## Output
Each bug: name, where it is, fix. If clean: `BUG DETECTOR: CLEAN ✓ → lawyer gate`
