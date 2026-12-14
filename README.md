# Freelance Proposal & Contract Writer (Claude skill)

Claude skill that writes tailored Upwork, Fiverr and LinkedIn proposals and freelance contract drafts from real facts only, with a supervisor and bug detector that catch invented claims.

**Who it's for:** Freelancers and small agencies who send a lot of proposals and want every one tailored and honest.

## What it does

- Reads the job post, lists the client's goal, must-haves and screening questions.
- Writes a short, outcome-first proposal with one real proof point and a smart question.
- Drafts a freelance contract with scope, milestones, payment terms, revisions, IP and termination.
- A supervisor and a bug detector check rates, scope, identity and secrets before anything moves on.
- Nothing is ever sent: every output ends with STATUS: AWAITING GO.

## Skills in this repo

| Skill | What it does |
|---|---|
| `proposal-and-contract-writer` | Writes Upwork, Fiverr and LinkedIn proposals and freelance contract drafts from real facts only, tailored to each job, with nothing sent without the freelancer's written GO. |
| `proposal-and-contract-writer-supervisor` | Supervises proposal-and-contract-writer: checks rate, scope, payment terms, revisions, termination, identity, the lawyer gate and the approval gate before anything moves on. |
| `proposal-contract-bug-detector` | Bug detector for proposal-and-contract-writer: tests rate, scope, terms, identity, secrets, the lawyer gate and the approval gate, and reports each bug with a fix. |

## Install

### Claude Code

```bash
git clone https://github.com/alikhn-Tech/freelance-proposal-writer.git
mkdir -p ~/.claude/skills
cp -r freelance-proposal-writer/skills/* ~/.claude/skills/
```

On Windows, copy each folder inside `skills/` into `%USERPROFILE%\.claude\skills\`. To use the skills in one project only, copy them into that project's `.claude/skills/` folder instead. Start a new Claude Code session and the skills load on their own.

### claude.ai

1. Download this repo (Code → Download ZIP) and unzip it.
2. Zip each folder inside `skills/` on its own (the folder that holds `SKILL.md`).
3. In claude.ai, open Settings, find the Skills section, and upload each zip.

### Set up

- Copy `freelancer-profile.example.md` to `freelancer-profile.md` in your project and fill it in. The skills read it so they never guess facts about you.
- Pairs well with contract-legal-review-gate and cv-tailoring-agent.

## Example prompts

- "Write an Upwork proposal for this job: <paste job post>"
- "Draft a contract for a 3-week n8n automation project, fixed price, 2 revisions"
- "Run the supervisor and bug detector on this proposal"

## Safety by design

These skills draft and check. They never send, post, pay, apply or sign on their own: every output waits for your written approval.

## Licence

MIT. See [LICENSE](LICENSE).

---

Built by **Ali Khan** · [alikhn.com](https://alikhn.com) · AI automation, web development and growth marketing for small businesses.
