# Statement of Work — auto-ontology — Controlled Language Tool
Draft 2026-12-14, for Rochelle Fisher's approval.

## Purpose
Build, from scratch (old scripts as inspiration only), a public GitHub tool
that helps technical writers create a controlled-language dictionary from a
large text sample, with AI assistance and human review at every decision.

## Scope — in
- Ingest text sample(s); tokenize; count word frequency.
- Part-of-speech usage counts per word (e.g. "left": verb N, adjective N, noun N).
- Context examples for each usage.
- Suggestions: which usage to keep, which could be replaced and with what.
- Human review workflow: accept / reject / edit each entry; dictionary starts empty.
- Decision-pattern learning from reviews; reset-training option per author/team.
- Export dictionary (CSV at minimum).
- README, worked example, tests, license.

## Scope — out (v1)
- Autonomous rewriting of documents.
- Hosted service / accounts.
- Languages other than English.

## Deliverables & milestones
1. Plan set approved (this set).
2. Repo created, README + license + example corpus.
3. Core parser + frequency/POS counts with tests.
4. Review workflow + dictionary export.
5. Suggestion engine (Claude skill) with human approval gate.
6. Decision-pattern learning + reset training.
7. v1.0 release + adoption post ("how I built this safely").

## Acceptance
Rochelle runs it on a sample, reviews entries, exports a dictionary she
would actually use; a second writer can install and run it from the README alone.
