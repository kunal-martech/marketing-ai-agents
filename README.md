# Marketing AI Agents

**Six Claude Code agents that do the checking a small marketing agency never has time for:** testing tools before they ship, proofreading client copy, poking holes in plans, running Google Business Profiles, catching legal mistakes in law-firm content, and briefing blog images that match a client's style.

Each agent is one Markdown file. Copy it into `~/.claude/agents/` and Claude Code can use it straight away.

## Results

- **Found and helped close about 140 issues across three tools before they went public, including every critical and high one**, by reviewing each tool as a first-time customer, a senior developer and an accuracy checker (`triple-qa`).
- **Caught 7 grammar and consistency issues in two client blogs before publishing**, by proofreading in Indian/British English and changing only what was wrong (`grammar-checker`).

## The agents

| Agent | What it does | When to use it |
|---|---|---|
| [triple-qa](agents/triple-qa.md) | Tests a finished tool from three viewpoints (customer, senior developer, accuracy) and returns a ranked list of verified defects. It tests, never fixes. | Before calling any tool or page done |
| [grammar-checker](agents/grammar-checker.md) | Proofreads titles, descriptions, web copy and articles for grammar, spelling, punctuation and consistency. Returns exact fixes only. | Before delivering any client text |
| [neg](agents/neg.md) | A cheap, fast devil's advocate: lists flaws, risks, wrong assumptions and wasted effort in a plan or file. Read-only. | Before committing to a plan |
| [gbp-manager](agents/gbp-manager.md) | Google Business Profile assistant: audits, categories, services, descriptions, review replies, posts, monthly reports, suspension help. Works from data you paste in; keeps one folder per client. | Any Google Business Profile task |
| [legal-reviewer](agents/legal-reviewer.md) | Senior Indian legal reviewer: checks statutes, sections, dates and penalties against official sources, flags overstatement and Bar Council of India Rule 36 problems in law-firm content. | Last step before delivering legal or law-firm content |
| [blog-image-prompter](agents/blog-image-prompter.md) | Studies a client's existing blog images, then writes the AI image prompt, overlay text, colours and layout so new images match the brand, using the client's real product photo. | Whenever a blog needs images |

## Install

1. Copy the agents you want into `~/.claude/agents/`.
2. For `legal-reviewer`, copy `templates/legal-reviewer-kb/` to `~/.claude/agents/legal-reviewer-kb/` and fill in your client profiles.
3. For `blog-image-prompter`, create `~/<client-folder>/image-refs/STYLE.md` from `templates/STYLE.md`, or let the agent build it from the client's live blog images.
4. In Claude Code, ask for the job ("review this tool with triple-qa", "proofread this blog") or let Claude pick the agent from its description.

## Notes

- The legal reviewer is a checking aid, not legal advice. A qualified lawyer should approve anything published for a law firm.
- The agents never log in to client accounts; the Google Business Profile agent works from what you paste in.
- Built with AI assistance.
