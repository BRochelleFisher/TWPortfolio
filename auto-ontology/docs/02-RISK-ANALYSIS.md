# Risk Analysis and Mitigation
Draft 2026-12-14.

| Risk | Impact | Mitigation |
|---|---|---|
| AI suggestions wrong (POS, replacements) | Bad dictionary, lost trust | Human approval gate on every entry; show counts + contexts as evidence; confidence shown, never auto-applied |
| Agent-style runaway (output feeding actions unreviewed) | Unsafe, against Rochelle's philosophy | Script-first design; tool only writes files the user asks for; no autonomous actions |
| Decision-pattern learning entrenches early mistakes | Consistent but wrong suggestions | Reset-training option; patterns visible/editable; suggestions always overridable |
| Old scripts' provenance/licensing unclear | Cannot claim as own work | Build from scratch; old code as inspiration only; note in README |
| Corpus copyright (sample texts) | Legal/reputation | Demo with public-domain or own text; warn users re their corpora |
| Adoption failure (cool but unused, as before) | Portfolio goal missed | One-step install, worked example, solve a named writer pain, adoption metrics, feedback loop |
| Scope creep into full authoring suite | Never ships | SOW out-of-scope list; v1 = dictionary creation only |
| API cost / key handling for AI features | Users blocked or surprised | Core tool works without AI; AI skill optional; keys stay in user's environment, never in repo |
| Privacy: user corpora sent to AI | Confidential docs leak | Local parsing by default; AI sees only words/contexts user approves sending; documented clearly |
