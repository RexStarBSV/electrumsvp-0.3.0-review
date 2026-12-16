# The independent review

The 21 findings of Part 1 were not published on one reader's judgement. They were put, under embargo,
to independent reviewers in a private repository, each with read-only access to the full detail
including locations and confirmation steps, and each asked to check the scope, the facts and the
severity against the released source.

Three reviewers were invited. Two took part. A third was invited and was not able to, and is not named
here: naming somebody who declined serves no purpose and is theirs to disclose, not anyone else's.

One of the two consented to be named and the other did not. Their results are reported together, at
their request, so that nothing here says which part of the review came from which reading.

## What they were asked

1. Confirm the scope: that tag `v0.3.0` resolves to the commit the report claims, and that cited
   locations match a checkout of it.
2. Check each of the 21 findings against the source, and record a verdict per finding.
3. Check each severity against the wallet-impact scale the report publishes, rather than against a
   general feeling of seriousness.
4. Record explicitly anything they could **not** verify, and why.

The fourth was as important as the others. A review that reports only what it confirmed is not a
review, because a reader cannot tell the difference between a claim that was checked and a claim that
was skipped.

## Who took part

**[kodyVim](https://github.com/emmydev9) ([@kodyvim_](https://x.com/kodyvim_))**, named with their
consent, given when the review began and confirmed again for this public report.

**One reviewer who asked not to be named**, which is respected here and everywhere else. Nothing in
this repository narrows who they are: not the order anyone appears in, not their timezone, not how
they were reached, not any detail of how they work, and not which part of the result below came from
which reading.

The two worked separately and neither saw the other's notes. A second careful reading of the same
source, by someone with no stake in the first reader's conclusions, is a stronger check than one
reading taken on trust.

## What the review returned

| | Count |
|---|---|
| Findings validated against the released commit | 21 |
| Severities confirmed against the published scale | 21 |
| Further items supplied that were not in this report at all | 19 |
| Further items supplied that extend findings in this report | 5 |

Precision notes were recorded on four of the severities, at the boundary between two levels rather
than against the finding itself.

**Method.** Source inspection against the released commit, with no live network testing and no
exploit code, plus an offline check of the proof-walking logic for the highest-severity finding,
written independently rather than copied from the report.

**Recorded as not verified.** Live network behaviour, GUI and regtest runtime behaviour, and anything
depending on a library that was not installed in a reviewer's environment. Where a finding's
consequence turns on one of those, the review said so rather than confirming it.

**A condition of the review, which is honoured.** The technical details of the more serious items stay
private until the maintainer has patched them, because several carry a risk of fund loss or key
exposure. That is the same standard this report already applied to its own findings.

## What the review changed

The report went from 21 findings to **45 line items: 9 high severity, 34 medium and 2 low.** One of
the five extensions does not add a separate issue but escalates an original medium finding to high, by
supplying a second and easier route to the same outcome; it is counted once.

Three of the four highest-severity additions need no network attacker at all. They need a copy of a
file, or a single careless launch, which is a different and in some ways worse class of risk than
anything in the original 21.

## What this review is not

It is not an audit by a security firm, and nobody is claiming otherwise. It is three people reading
source code carefully, working separately, with every claim pointing at something a fourth person can
check, and with the limits of each reading written down. The method and its limits
are in [PART-2.md](PART-2.md), section 8.
