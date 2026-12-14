# Requirements
Draft 2026-12-14.

## User stories
- As a technical writer, I load a large sample and see each word with frequency
  and part-of-speech usage counts, so I can decide its controlled use.
- As a reviewer, I accept/reject/edit suggestions one by one; nothing enters
  the dictionary without my decision.
- As a team lead, I share our decision patterns; a new author can adopt them
  or reset training and start fresh.
- As an adopter, I install in one step and run the worked example in minutes.

## Functional
FR1 Ingest .txt (later .md/.xml) samples; FR2 frequency counts; FR3 POS usage
counts + contexts; FR4 replacement suggestions with rationale; FR5 review
queue with accept/reject/edit; FR6 empty-start dictionary; FR7 decision log;
FR8 pattern learning from decisions; FR9 reset training; FR10 CSV export.

## Non-functional
Runs locally; no account; core works offline/without AI; deterministic counts
(same input, same counts); tests for parser and counts; readable code a writer
can audit.
