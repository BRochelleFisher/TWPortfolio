# Sample Corpus Sources — candidates
Rule: only text whose license permits reuse in this public repo. Record
source, license, and attribution for every file added. Free to read is not
the same as free to redistribute.

## Tier 1 — safest, start here
- NIST SP 800 series / FIPS (csrc.nist.gov): US Government work, public domain
  in the US (17 USC 105), attribution desired. Security software + hardware.
- OWASP WSTG / Top 10 / ASVS: Creative Commons (WSTG CC BY-SA 4.0).
  Share-alike: derivatives under same license — keep in separate files.
- Microsoft Learn / Azure docs on GitHub: documentation CC BY 4.0 (attribution).
- AWS documentation samples (aws-samples): docs CC BY-SA 4.0, code MIT-0.
- Red Hat Security Data: CC BY 4.0.

## Tier 2 — usable with care
- IETF RFCs: reuse terms in RFC 5378/BCP 78; attribution, no modification
  outside IETF standards process for some uses — verify before adding.
- PTES text: GFDL 1.2 via unofficial mirror; copyleft, keep separate.
- Open-source project docs (Linux kernel, OpenSSL, Wireshark, Suricata,
  Zeek, osquery): check each repo license (GPL/CC) before adding.

## Avoid for redistribution
- OSSTMM: CC BY-NC-ND — no derivatives/commercial redistribution.
- Vendor docs with no open license (most product manuals, SANS, CIS Controls
  PDFs): free to read, not free to republish. Link, do not copy.
- MSRC/Cisco advisory data: redistribution unconfirmed/restricted.

## Collection plan
1. NIST SP 800 set first (public domain) -> sample/security-nist.txt
2. Add OWASP + Microsoft/AWS docs in separate attributed files.
3. Strip to plain text; keep a manifest: file, source URL, license, date.

## Collected 2026-12-14 (manifest)
| File | Source | License | Size | Words |
|---|---|---|---|---|
| security-nist.txt | NIST SP 800-53r5, 800-53B, 800-37r2, 800-61r3, 800-63-3, 800-115, 800-171r3, 800-190, 800-207, 800-218 — https://nvlpubs.nist.gov/nistpubs/SpecialPublications/ (800-115 via Legacy/SP) | US Government work, public domain in US (17 USC 105), attribution desired | 7.9 MB | 462,912 |
| security-owasp.txt | OWASP Web Security Testing Guide — https://github.com/OWASP/wstg | CC BY-SA 4.0, attribution OWASP Foundation; share-alike, kept separate | 1.9 MB | 259,888 |

Focus: technical/procedural/enablement writing (controls, incident handling,
testing procedures, secure development), not marketing.

## Link-only candidates (do NOT copy text)
- CrowdStrike documentation: customer/internal-use license, non-transferable,
  no redistribution right found. Link only.
- SentinelOne documentation: terms bar modifying/distributing documentation
  or derivative works. Link only.
- Check Point documentation: copyright notice — no part may be reproduced
  without prior written authorization. Link only.
- ASD-STE100 (Issue 9, Jan 2025): free to obtain from asd-ste100.org, NOT
  free to redistribute; © ASD, reproduction needs written authority except
  listed member/education categories. Dictionary (~900 approved words) must
  not be reproduced. Use principle only: plainest word, one meaning, one
  part of speech. Rochelle may obtain her own official copy for reference.

## Seed plain-English replacements (STE-style principle, our own list)
leverage -> use; utilize -> use; facilitate -> help; commence -> start;
terminate -> end/stop; approximately -> about; sufficient -> enough;
purchase -> buy; assistance -> help; demonstrate -> show.
Corpus counts 2026-12-14: facilitate 136, sufficient 119, leverage 34,
demonstrate 33, utilize 32 — good first review candidates.

## Merged single sample file (2026-12-14)
Bunni's instruction: ONE sample file for all lookups. `security-nist.txt`
and `security-owasp.txt` were merged into `sample.txt` and then removed;
the additions below were appended into the same `sample.txt`, each under a
`SOURCE:` header line with its license. Target was 40,000-50,000 unique
words (lowercase, regex [a-z][a-z'\-]*).
Result: sample.txt = 2,828,248 words, 43,039 unique words, 23.7 MB.
(Note: 40k+ unique words cannot fit in ~100k total words; unique-word
growth is logarithmic, so reaching the unique target required ~2.8M
total words.)

| Section in sample.txt | Source | License | Words contributed |
|---|---|---|---|
| NIST SP 800 set (above) | nvlpubs.nist.gov | US Government work, public domain in US (17 USC 105) | 462,912 |
| OWASP WSTG (above) | github.com/OWASP/wstg | CC BY-SA 4.0, OWASP Foundation | 259,888 |
| OWASP ASVS 5.0 (English only) | github.com/OWASP/ASVS | CC BY-SA 4.0, OWASP Foundation | 28,942 |
| OWASP Cheat Sheet Series | github.com/OWASP/CheatSheetSeries | CC BY-SA 4.0, OWASP Foundation | 199,606 |
| FreeBSD Handbook + articles (English) | github.com/freebsd/freebsd-doc | FreeBSD Documentation License (BSD-style permissive), The FreeBSD Documentation Project | 467,006 |
| OpenSSL manual pages | github.com/openssl/openssl doc/ | Apache License 2.0, The OpenSSL Project | 761,289 |
| Zeek documentation | github.com/zeek/zeek doc/ | BSD 3-Clause, The Zeek Project / Regents of the University of California | 637,014 |

All retrieved 2026-12-14; converted to plain text (markup and code blocks
stripped). Word counts are alphabetic tokens as counted above and include
small header/attribution lines in the final total.

### Merged-file licensing
- NIST/public-domain portions: unrestricted in the US; attribution kept.
- OWASP portions (WSTG, ASVS, Cheat Sheets): remain under CC BY-SA 4.0
  with attribution to the OWASP Foundation; share-alike applies to those
  portions and to adaptations of them. They are identified by their
  `SOURCE:` headers inside sample.txt.
- FreeBSD (BSD-style), OpenSSL (Apache-2.0) and Zeek (BSD-3-Clause)
  portions: permissive; keep attribution/license notices (in SOURCES.md
  and section headers) when redistributing.
- Vendor docs (CrowdStrike/SentinelOne/Check Point) and the ASD-STE100
  dictionary remain link-only / not copied, per above.
