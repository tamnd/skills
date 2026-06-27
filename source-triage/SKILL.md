---
name: source-triage
description: >-
  Rank and vet sources before you trust them. Use when you have a pile of search
  results, links, or references and need to decide which ones to read, which to
  cite, and how much weight each can carry. Sorts primary from secondary, fresh
  from stale, neutral from sponsored, and flags sources too weak for the claim
  they are being used to support. Pairs with deep-research and fact-check.
---

# Source Triage

Not all sources are worth the same. A standards document, a vendor blog, a Reddit
thread, and a press release can all show up in the same search, and treating them
as equal is how wrong conclusions get a confident tone. Triage is the cheap step
that decides where to spend reading time and how much trust each source has
earned before you cite it.

The goal is not to find the one perfect source. It is to rank what you have, read
the strong ones first, and know the weakness of every source you end up using so
the weakness travels with the claim.

## When to reach for this

Use it the moment you have more links than you can read closely, or before you
cite anything that matters. It is the filter between a raw result list and the
sources you actually rely on. Inside deep-research it runs after search and
before fetch; on its own it answers "which of these should I trust?".

## The triage pass

For each source, settle four things quickly, then rank.

### 1. Tier: how close is it to the original?

- **Primary**: the thing itself. The research paper, the dataset, the filing, the
  spec, the source code, the official documentation, the named person speaking on
  the record. Highest trust for what it directly states.
- **Secondary**: competent reporting or analysis built on a primary source, where
  you can see which primary it rests on. Good for context and synthesis.
- **Tertiary**: encyclopedias, roundups, and summaries of summaries. Fine for
  orientation, weak as a citation. Follow it back to its primary.
- **Opinion or blog**: useful for argument and perspective, not for fact unless
  the author is themselves a primary source on the topic.
- **Forum or social**: signal and leads, rarely proof. Treat as a pointer to a
  real source, not as the source.

Always trace a claim to where the fact originated. Ten pages repeating one
report is one source, not ten.

### 2. Authority: who is behind it, and do they know this?

Check the author and the publisher. Domain expertise, a track record, an
institution with something to lose by being wrong, all raise trust. Anonymous,
off-topic, or content-farm origins lower it. A cardiologist on heart disease
outranks a generalist site, even a popular one.

### 3. Recency: is it still true?

Find the publish or last-updated date. Weigh it against how fast the field moves.
A two-year-old benchmark in machine learning is probably stale; a decade-old math
proof is not. When a source hides its date, distrust it a notch.

### 4. Independence and incentive: who gains if you believe it?

Name the incentive. A vendor benchmarking its own product, a press release, an
affiliate-driven "best of" list, a study funded by the party it flatters, all
carry a conflict of interest. That does not make them false, but it means the
claim needs a neutral source to stand on before you rely on it.

## Ranking and reading order

Sort by tier first, then authority, then recency. Read the strongest sources
closely; skim the rest only to confirm or contradict the strong ones. Stop
reading a source the moment it is clearly redundant with a stronger one you have
already read.

Aim for at least one primary source behind any central claim. If the best you
have for a central claim is secondary, say so and keep looking. If the best you
have is a forum post, the claim is a lead, not a finding.

## Handling the awkward cases

- **Paywalled primary vs free secondary**: prefer the primary if you can reach
  the relevant part (abstract, cached copy, the quoted passage in a secondary).
  If you genuinely cannot, cite the secondary and flag that the primary was not
  read directly.
- **Strong source, narrow scope**: a primary source is only primary for what it
  actually covers. Do not stretch a precise finding into a broad one.
- **Popular but weak**: traffic is not authority. A widely shared blog post is
  still a blog post.
- **One loud dissenter**: a single contrarian source against a solid consensus is
  worth reading for the steel-man, but it does not flip the weight on its own.
  Note it as a minority view.

## Output

Produce a short ranked list: each source with its tier, a one-line authority and
recency read, any conflict of interest, and a verdict (read closely, skim, or
skip). Carry the tier and any flag forward so that when the source is cited, its
weakness is cited with it.

## Anti-patterns

- Counting citations instead of tracing them; mistaking repetition for
  corroboration.
- Letting popularity or ranking position stand in for authority.
- Ignoring dates on a fast-moving topic.
- Citing a source whose incentive you never checked.
- Reading everything equally instead of front-loading the strong sources.
