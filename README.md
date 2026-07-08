# de-ai-writing-skill

A Claude Skill (`SKILL.md`) that rewrites AI-generated prose so a human reader cannot tell an LLM wrote it. Install once, use before you send anything a human will judge.

## Install

```bash
npx skills add alex-jb/de-ai-writing-skill
```

Or on Claude Desktop / Cursor / OpenCode: point your skills directory at this repo.

## What it does

Given a paragraph of AI-generated text, the skill rewrites it so the tells are gone:

- Em dashes used as connectors → commas or periods
- "Not X, but Y" constructs → state Y directly
- LinkedIn vocabulary (`delve`, `robust`, `comprehensive`, `foster`, ...) → ordinary words
- Aphoristic one-sentence paragraphs stacked in a row → merged
- Grand manifesto closings → specific next steps
- Mid-sentence bold for emphasis → deleted

The skill keeps the specifics (numbers, dates, artifact names) and the personal register. It does not add or remove claims.

## Why

Every hiring manager, professor, and email reader in 2026 can spot LLM voice within a paragraph. The result is a credibility discount that is worse than a slightly rougher human draft. This skill is the check I run on my own submissions before I hit send.

## Example (before / after)

**Before:**

> The proof is not what I say — it's what I ship. My work spans a robust set of production systems, from a comprehensive banking compliance council to a nuanced multi-agent trading framework. This underscores my thesis: procurement-grade AI is a landscape where calibration matters. That is the exact gap I close.

**After:**

> The proof is what I ship. A banking compliance council with 761 tests. A trading agent with a public Brier calibration log. Both are shipped code, not marketing. I care about calibration because a bank auditor will ask the question the marketing deck avoids.

The rewrite dropped: 2 em dashes, 1 "not X but Y" construct, 5 LinkedIn vocab words (`robust`, `comprehensive`, `nuanced`, `underscores`, `landscape`), 1 grand closing.

## Scope

- **Use for:** emails, submissions, blog posts, LinkedIn updates, landing page copy, README hero sections.
- **Skip for:** internal notes, code comments, CHANGELOG entries. AI voice is fine in those.

## License

MIT. Fork it, edit the vocabulary list, ship your own version.
