# auto-ontology — Controlled Language Tool — Project Plan
Owner/Product lead: Rochelle Fisher. Started 2026-12-14.
Status: DRAFT for Rochelle's review. Nothing pushed to GitHub yet.

## Vision
A tool other technical writers want to use: parse a large text sample, build a
controlled-language dictionary from real usage, with AI suggesting and a human
deciding. Script-first and reviewable, not an autonomous agent: output never
feeds other actions before a human sees it.

## Product principles
1. Human decides. AI counts, suggests, explains; author/team approves.
2. Empty dictionary start (Rochelle's method): usage decides which part of
   speech is most/best used, not a pre-allowed/not-allowed list.
3. Learn from decisions: review choices train consistent future suggestions.
4. Reset training: each author/team may use existing decision patterns or
   reset them and start fresh.
5. Adoption first: one-step install, clear README, worked example.

## Files in this plan set
- 01-STATEMENT-OF-WORK.md — scope, deliverables, milestones, out of scope
- 02-RISK-ANALYSIS.md — risks and mitigations
- 03-REQUIREMENTS.md — functional/non-functional requirements, user stories
- 04-ARCHITECTURE.md — components, data model, AI skill design
- 05-ADOPTION-PLAN.md — how people find, try, and keep using it; metrics

## Open decisions for Rochelle
- Tool name: DECIDED auto-ontology (2026-12-14)
- Location: DECIDED folder inside TWPortfolio repo (portfolio link is on resumes already out); folder name auto-ontology
- Interface first: command line, Claude skill, or both
- Sample corpus to demo with (her sampleAgg.txt or a public-domain text)
