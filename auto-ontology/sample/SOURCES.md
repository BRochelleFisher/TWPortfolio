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
