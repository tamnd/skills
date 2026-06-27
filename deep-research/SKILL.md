---
name: deep-research
description: >-
  Run a deep, multi-source research pass and produce a cited report whose every
  claim has survived adversarial verification. Use when the user wants a
  thorough answer to an open question (technical, market, scientific, product)
  that one search cannot settle, or asks to "research", "investigate", "compare
  the options", or "find out whether". Not for quick lookups with a single
  obvious source.
---

# Deep Research

Most research answers fail in one of two ways: they stop at the first source
that sounds right, or they pile up citations without ever testing whether the
citations agree. This skill avoids both. It spreads the search across several
angles so one biased corner of the web cannot dominate, then it tries to break
every claim before it lets the claim into the report. What survives is what you
report, with its sources and its confidence stated plainly.

The method is five stages run in order: scope, search, fetch, verify,
synthesize. Each stage has a job and a stopping rule. Do not skip verify. A
research report that has not tried to refute itself is just a summary of the
first page of results.

## When to reach for this

Use it when the question is open and the cost of being wrong is real: choosing a
technology, sizing a market, settling a disputed fact, comparing approaches with
tradeoffs, or anything where a confident wrong answer is worse than a slower
right one. For a single fact with one authoritative source, just look it up.

Before you start, check the question is specific enough to research. If it is
underspecified ("what laptop should I buy", with no budget, use case, or
region), ask two or three narrowing questions first, then research the refined
version. A vague question produces a vague report no matter how much work you do.

## Stage 1: Scope

Turn the question into three to six search angles that cover it from different
directions. The point of multiple angles is coverage that one query cannot give:
a single search returns one slice of the web, and that slice has a bias you
cannot see from inside it.

Pick angles that suit the domain. Useful default spreads:

- General: broad overview, technical or academic, recent news, contrarian or
  skeptical, practitioner or implementation detail.
- Technical choice: state of the art, benchmarks and numbers, known limitations,
  real-world adoption, cost and tradeoffs.
- Medical or scientific: mechanism, common explanations, serious alternatives,
  authoritative references, red flags and contraindications.
- Market: size and growth, the main players, the skeptics and short theses,
  regulation, unit economics.

Write each angle as a concrete search query plus one line on why it is included.
Make the queries specific enough to surface high-signal results. Avoid two angles
that would return the same pages.

## Stage 2: Search

Run each angle as its own search. Return the four to six most relevant results
per angle, ranked by relevance to the original question and not just to the angle
query. Skip obvious content farms and SEO spam on sight. For each result keep the
URL, the title, and one line on why it bears on the question.

When the same URL shows up under more than one angle, that is a signal the source
is central. Keep one copy and note the overlap. Deduplicate by normalized URL
(strip the scheme, `www.`, and trailing slash) so the same page found two ways
does not get fetched twice.

## Stage 3: Fetch and extract

Fetch the top sources within a fixed budget (around 15 pages is plenty for most
questions; say so if you cap it lower). For each page:

1. Read the actual content, not the search snippet.
2. Rate the source: primary (original research, the institution itself, the
   filing, the spec), secondary (competent reporting on a primary source), blog
   or opinion, forum, or unreliable. The rating sets how much weight a claim from
   it can carry.
3. Pull two to five falsifiable claims that bear on the question. A claim is
   falsifiable when it is concrete and checkable, not a vague generality. Each
   claim carries a direct quote from the source as its support and a note on
   whether it is central, supporting, or tangential to the question.
4. Record the publish date. An old claim about a fast-moving field is suspect by
   default.

If a fetch fails, the page is paywalled, or it turns out irrelevant, record zero
claims and mark it unreliable. Do not invent claims to fill a quota.

## Stage 4: Verify (do not skip)

This is the stage that separates research from summarizing. Take the claims,
ranked by importance and source quality, and try to refute each one. Be a
skeptic, not a fan.

For each claim, run it past the checklist below, ideally from more than one
independent pass. If you can afford several independent verification passes per
claim, take a vote: a claim survives only when a clear majority of passes fail to
refute it. Default to refuted when uncertain. A claim that cannot be confirmed is
not a finding.

Refutation checklist:

1. Does the quote actually support the claim, or is the claim an overreach or a
   misread of the quote?
2. Search for contradicting evidence. Does any credible source dispute or heavily
   qualify this?
3. Is the source strong enough for the claim's strength? Extraordinary claims
   need primary sources, not a forum post.
4. Is it outdated? Check dates against how fast the field moves.
5. Is it marketing, a press release, a cherry-picked benchmark, or forum
   speculation dressed as fact?

Mark the claim refuted if it is unsupported by its quote, contradicted, carried
by a source too weak for its weight, outdated, or marketing fluff. Keep it only
when it is well supported, current, and backed by a source whose quality matches
the claim's strength. Record the evidence either way; the refuted pile belongs in
the report too, for transparency.

## Stage 5: Synthesize

Now write the report from the surviving claims.

1. Merge claims that say the same thing and combine their sources. Three sources
   behind one finding is stronger than three near-duplicate findings.
2. Group related claims into findings, each one a direct answer to a part of the
   question.
3. Assign confidence per finding: high (multiple primary sources, verification
   unanimous), medium (secondary sources or a split verification vote), low
   (single source or blog-quality support).
4. Open with a three to five sentence summary that answers the question directly.
5. State the caveats: what stayed uncertain, which sources were weak, what is
   time-sensitive and may have changed.
6. List the open questions that surfaced but did not get answered.

Use the report template in [reference/report-template.md](reference/report-template.md).

## Rules

- Every claim in the report carries its source. No source, no claim.
- Confidence is stated, never implied. A reader must see how solid each finding is.
- The refuted claims are reported, not hidden. Transparency about what failed is
  part of the answer.
- Source quality gates claim strength. A strong claim on a weak source is a weak
  claim.
- Recency is a first-class check, not an afterthought, for any moving field.
- If the whole pass comes back inconclusive (everything refuted, or all sources
  weak), say so. An honest "the evidence does not settle this" beats a confident
  guess.

## Anti-patterns

- Stopping at the first source that confirms the expected answer.
- Citing many sources that all trace back to the same original, and calling that
  corroboration.
- Treating a vendor's benchmark or a press release as a neutral fact.
- Skipping verify because the claims "look right".
- Burying uncertainty so the report reads cleaner than the evidence supports.

## Running it as a parallel harness

The stages map cleanly onto a fan-out and verify pipeline when the agent supports
spawning subagents (one searcher per angle, one extractor per source, several
independent verifiers per claim). The discipline is identical whether you run it
in one context or across many: scope wide, verify hard, cite everything. See
[reference/harness.md](reference/harness.md) for the parallel shape and the
counts that work well.
