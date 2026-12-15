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

## Addendum 2026-12-15 — UX, security guardrails, definitions (from Bunni)

### UX modeled on RiftClip (her BlueVoyant tool)
- Paste text, Run check, Clear. Ideally later: read text from another browser tab automatically.
- Color states per word: black = fine / don't check again; purple = in dictionary, not yet classified allowed/not allowed; yellow = not in dictionary; green = in dictionary, allowed, correct part of speech; red = not allowed (including allowed as one part of speech but not another, e.g. verb not noun).
- Part-of-speech check is required (RiftClip does not yet check the part of speech actually used).
- Linguistic check tab: for purple/yellow words, show all examples of the word from the sample corpus.
- Style check tab: ASD-STE100 style rules — words per sentence, sentences per paragraph, parenthetical phrases count as their own sentence, technical nouns/verbs count as one word.
- Linguistic check must RUN the AI in place — no copy-paste of prompts to an external AI.
- AI output: classification suggestion, sample examples, and rewrites when a word should not be allowed.
- Rewrites must use ONLY allowed words. Replacements are often not one-to-one (e.g. "individual" -> rewrite sentence with "each" or "different", not "separate" which is not allowed).
- User can edit any AI suggestion and add her own phrasing — control is essential.
- User can override AI: mark a word as technical noun or technical verb and add it to the dictionary as approved.
- Updating the ontology dictionary happens only on explicit user choice/approval.

### Security guardrails (system requirement, before any build)
- The agent/script must never go rogue: it only suggests; a human approves every dictionary change.
- No autonomous actions beyond the check the user ran; no internet/account access beyond approved definition sources; work stays in her GitHub repo with full audit trail; pause and rollback must be possible.

### Automatic definitions
- AI finds good definitions automatically (manual definition-hunting takes too much time).
- Security-specific meanings preferred over general dictionary meanings (dictionary.com is a fallback only).
- Candidate open sources: NIST CSRC Glossary (csrc.nist.gov/glossary), CNSS glossary, OWASP glossary — verify licensing before copying text; link/attribute where required.

### Addendum 2026-12-15 (continued)
- Definition sources to note: NIST CSRC Glossary first, CNSS, OWASP; TechTarget security definitions as a remembered source (check current availability/licensing). General dictionary only as fallback.
- Approval signing: settings hold the user's initials; every approval (checkmark or quick voice command) is stamped with those initials. Others making their own copy change the initials in settings, so provenance is visible: what Bunni approved vs what ASD-STE approved vs their own.
- Examples are essential (as in ASD-STE): a replacement makes no sense until you see examples. Each entry needs a bad/original example and a good example.
- Multiple examples per word: where a not-allowed word has 3-4 different allowed alternatives, show 3-4 examples, one per alternative, pulled from the big sample text where possible, so the user can see when to use which.
- Automatic rewrite: a button where AI replaces words / rewrites sentences in a given text according to the examples, finding the patterns that make the best change. Before/after shown; user edits/approves with initials; nothing changes without approval.
