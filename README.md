# Marketing AI Agents

**Six ready-to-use Claude Code agents for small marketing agencies: they test tools, proofread copy, challenge plans, manage Google Business Profiles, check legal content and brief blog images.**

Each agent is one Markdown file. Copy it into `~/.claude/agents/` and Claude Code can use it straight away.

## The agents

| Agent | What it does |
|---|---|
| [triple-qa](agents/triple-qa.md) | Tests a finished tool from three viewpoints (customer, senior developer, accuracy) and returns a ranked list of verified defects. Tests, never fixes. |
| [grammar-checker](agents/grammar-checker.md) | Proofreads titles, descriptions, web copy and articles. Returns exact fixes only. |
| [neg](agents/neg.md) | Cheap, fast devil's advocate: lists flaws, risks and wrong assumptions in a plan or file. Read-only. |
| [gbp-manager](agents/gbp-manager.md) | Google Business Profile audits, categories, descriptions, review replies, posts, monthly reports, suspension help. Works from data you paste in. |
| [legal-reviewer](agents/legal-reviewer.md) | Senior Indian legal reviewer: checks statutes, sections, dates and penalties against official sources, and flags Bar Council of India Rule 36 problems. |
| [blog-image-prompter](agents/blog-image-prompter.md) | Studies a client's existing blog images, then writes the image prompt, overlay text, colours and layout so new images match the brand. |

## Results

- **Closed all 28 critical and high issues, out of about 100 logged, on the AI Search Visibility Auditor before it went public**, by reviewing it as a first-time customer, a senior developer and an accuracy checker (`triple-qa`).
- **Caught 7 grammar and consistency issues in two client blogs before publishing**, by proofreading in Indian/British English and changing only what was wrong (`grammar-checker`).

## Example run

Illustrative example only: a made-up "CSV deduplicator" tool, not a real project or result. This shows the shape of `triple-qa` output.

```
TARGET: csv-dedupe (fictional command-line tool)

FINDINGS (ranked)

1. [Critical] Customer / Developer - Data loss on quoted commas
   Input:    name,note \n "Rao, A","x" \n "Rao, A","x"
   Actual:   Output has 1 row but the note column is dropped
   Expected: 1 row, all columns kept

2. [High] Developer - Crash on empty file
   Input:    csv-dedupe empty.csv
   Actual:   Unhandled IndexError, no message
   Expected: Clear "file is empty" message, exit code 1

3. [Medium] Accuracy - README says matching is case-insensitive
   Input:    "A@x.com" and "a@x.com"
   Actual:   Both kept
   Expected: One kept, or README corrected

4. [Low] Customer - Help text lists a --sort flag that does not exist

TESTED AND CLEAN: UTF-8 and non-English text, 10,000-row file, duplicate headers
NOT TESTED: files over 1 GB, Windows line endings
```

## Install

1. Copy the agents you want into `~/.claude/agents/`.
2. For `legal-reviewer`, copy `templates/legal-reviewer-kb/` to `~/.claude/agents/legal-reviewer-kb/` and fill in your client profiles.
3. For `blog-image-prompter`, create `~/<client-folder>/image-refs/STYLE.md` from `templates/STYLE.md`, or let the agent build it from the client's live blog images.
4. In Claude Code, ask for the job ("review this tool with triple-qa", "proofread this blog") or let Claude pick the agent from its description.

## Notes

- The legal reviewer is a checking aid, not legal advice. A qualified lawyer should approve anything published for a law firm.
- The agents never log in to client accounts; the Google Business Profile agent works from what you paste in.
- Built with AI assistance.

## Licence

MIT. See [LICENSE](LICENSE).
