# A reading of ElectrumSVP v0.3.0

An independent source review of [ElectrumSVP](https://github.com/TruthMachine/ElectrumSVP) v0.3.0,
with 45 findings, reviewed by two independent reviewers before publication.

**Impact only. No exploit detail, no file locations and no reproduction steps for any unfixed issue.**

By RexStarBSV (RexStarBSV@protonmail.com).

## Start here

| If you | Read |
|---|---|
| **use ElectrumSVP** and want to know what to do | [PART-2.md, section 3](PART-2.md#3-if-you-use-this-wallet-read-this-part) |
| want the findings | [PART-2.md, section 4](PART-2.md#4-the-findings) |
| want the whole story in order, with links and timestamps | [LINKS.md](LINKS.md) |
| want to know who checked this and how | [REVIEW.md](REVIEW.md) |
| want my answer to the maintainer's response of 21 December | [RESPONSE-TO-MAINTAINER.md](RESPONSE-TO-MAINTAINER.md) |
| want to help | [SHARE.md](SHARE.md) |
| **are the maintainer** | [SHARE.md](SHARE.md), and please see the note below |

## The short version

Part 1 was published on 7 December 2026, together with an issue asking the maintainer to open a
private channel so a detailed report could be delivered. That issue was closed 78 minutes later and no
channel was opened. A seven-day deadline for the security findings was stated publicly at the time and
ran to 14 December 2026, 17:10 UTC.

In that week the findings were reviewed independently by two reviewers, working separately and
without sight of each other's notes. [kodyVim](https://github.com/emmydev9)
([@kodyvim_](https://x.com/kodyvim_)) consented to be named; the other asked not to be, and that is
respected here. Between them the review validated all 21 original findings and all 21 severities, and
added 24 further items. Which part of the result came from which reading is not stated, by request.

Nothing has been fixed. At the time of publication the repository had a single branch at the same
commit, no commit of any kind since the release, no release after v0.3.0, and no security policy or
advisory.

**Update, 22 December 2026.** Since 18 December the maintainer has committed changes that he cites as
fixes for many of these findings, and he has published [a response](https://github.com/TruthMachine/ElectrumSVP/issues/48).
None of those changes is in a release yet: v0.3.0 is still the version people download. I have not
tested them. My answer is in [RESPONSE-TO-MAINTAINER.md](RESPONSE-TO-MAINTAINER.md).

The combined result is 45 line items: 9 high severity, 34 medium, 2 low.

## For the maintainer

The detailed report, with locations, confirmation steps and suggested patches for all 45 items, is
written and has not been delivered, because there is nowhere private to send it. It goes over in full
the moment there is: private vulnerability reporting switched on, a `SECURITY.md` with any address, or
any other channel you name, including one that routes through a third party and never involves me.

No reply, credit or acknowledgement is required. A retest of a fixed release is offered at no cost,
and [NEXT-AUDIT.md](NEXT-AUDIT.md) commits in advance to reading the next release and to making fixes
the headline of that report rather than a footnote.

**The issues and discussions here are open and you can use them.** The block runs one way: it stops me
interacting on the ElectrumSVP repository and it does not stop you posting here. Nobody has to unblock
anybody for a reply to be possible.

## One rule in this repository

**No exploit detail, no reproduction steps and no proof-of-concept code in any issue or discussion,
for any of the 45 items.** The whole report is written to avoid handing anyone a weapon and the
comment section underneath it is not going to become the place that does. If you have that kind of
detail, say that you have it without saying what it is. Anything posted in breach of this is removed
promptly rather than left up while it is argued about.

**Do not use this as a reason to abuse the maintainer.** Keeping a BSV desktop wallet alive is
difficult, largely unrewarded work, and none of the 45 items suggests bad faith. A disclosure whose
comment section becomes a pile-on has failed whatever it got right about the code. Abuse is removed.

## Corrections

If something here is wrong, open an issue. A correction is published as prominently as the original
claim, with the date and what was wrong, in [CORRECTIONS.md](CORRECTIONS.md) rather than quietly
edited into the text.

## Contents

- [PART-1.md](PART-1.md): the 7 December reading, exactly as published.
- [PART-2.md](PART-2.md): the full report. Every finding with a plain-language scenario.
- [REVIEW.md](REVIEW.md): who reviewed it, what they checked, what they could not verify.
- [LINKS.md](LINKS.md): the record, with timestamps.
- [SHARE.md](SHARE.md): how to help, and the request to the maintainer.
- [NEXT-AUDIT.md](NEXT-AUDIT.md): the commitment to read the next release.
- [RESPONSE-TO-MAINTAINER.md](RESPONSE-TO-MAINTAINER.md): my answer to his response of 21 December.
- [CORRECTIONS.md](CORRECTIONS.md): what was wrong here, with dates. Empty at publication, by design.
- [CONTACT.md](CONTACT.md): how to reach me.
