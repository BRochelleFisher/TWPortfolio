# Architecture (draft)
- Parser/counter (Python): tokenize, frequency, POS tagging, contexts.
- Review store: decision log (word, usage, decision, replacement, reviewer, date).
- Pattern learner: derives suggestion rules from decision log; reset = clear log/patterns.
- AI skill (Claude): reads counts/contexts, proposes keep/replace + rationale;
  proposals enter review queue only — never write dictionary directly.
- Export: dictionary.csv (word, approved POS, meaning/use, replacement for
  disallowed uses, examples).
Data stays local by default; AI receives only approved words/contexts.
