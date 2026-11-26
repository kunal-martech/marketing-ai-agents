# Legal-reviewer knowledge base

The legal-reviewer agent reads this file before every task. Copy this folder to `~/.claude/agents/legal-reviewer-kb/` and fill it in.

## Files here
- verified_facts.md: running register of legal facts already verified (fact | source | date). The agent appends to it.
- client_<name>_profile.md: one per law-firm or regulated client: offices, people and their exact titles, practice areas, and services the client does NOT offer.

## Standing rules
- Run only as the LAST gate, after the deliverable is final.
- Indian/British English; case names with "v", "& Ors", "& Anr".
- Law-firm content: no best/top/leading/expert/award-winning, no rankings, no client or deal names, no calls to action, no firm size or history used promotionally, no promises of results, no testimonials. Information-only disclaimer on articles; the byline must be a real lawyer.
- Every claim must be true and visible on the client's own site. Never invent law; mark it UNVERIFIED.

## Trusted sources (priority order)
indiacode.nic.in, egazette.gov.in, pib.gov.in, sci.gov.in, ministry sites, sebi.gov.in, rbi.org.in, barcouncilofindia.org; then SCC Online, LiveLaw, Bar & Bench.
