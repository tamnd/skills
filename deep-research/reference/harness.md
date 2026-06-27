# Running deep-research as a parallel harness

The five stages were built to fan out. When the agent can spawn subagents, run
the stages as a pipeline and the wall-clock time drops to roughly the slowest
single chain instead of the sum of every step. The discipline does not change:
scope wide, verify hard, cite everything. Only the execution shape changes.

## The shape

```
scope (1 agent)
  -> for each angle, in parallel:
       search (1 agent per angle)
         -> dedup URLs against everything seen so far (plain code, not an agent)
         -> for each novel source, in parallel:
              fetch + extract claims (1 agent per source)
  -> rank claims by importance, then source quality; cap the list
  -> for each claim, in parallel:
       verify with N independent voters (N agents per claim)
       keep the claim if fewer than the refute-quorum vote to kill it
  -> synthesize the survivors into the report (1 agent)
```

Search feeds fetch with no barrier between them: a source found by the first
angle can be fetched while a later angle is still searching. The one place a
barrier is correct is before verify, because the full claim pool must be
assembled before you rank and cap it.

## Counts that work well

- Angles: 5 (range 3 to 6).
- Sources fetched: cap around 15. More than that is usually diminishing returns
  and rising cost.
- Claims per source: 2 to 5, falsifiable only.
- Claims verified: cap around 25, ranked by importance then source quality.
- Verifier votes per claim: 3, with 2 refutations required to kill the claim.
  Default a vote to refuted when it cannot confirm.

## Why three voters and not one

A single verifier that happens to be credulous lets a plausible-but-wrong claim
through. Three independent passes with a refute-by-default stance catch the
failure modes a single pass misses, and the majority vote is robust to one voter
abstaining or erroring. If you can give each voter a distinct lens (does the
quote support it, is there contradicting evidence, is the source strong enough)
you catch more than three identical passes would.

## Degrading gracefully

When the agent cannot spawn subagents, run the same stages sequentially in one
context. Keep the verify stage. Sequential verify on the top claims is slower but
loses nothing in rigor. The thing you must never drop, in either mode, is the
attempt to refute every claim before reporting it.
