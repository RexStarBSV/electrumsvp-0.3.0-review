# The record: every link, in order

*This is section 0 of [PART-2.md](PART-2.md), repeated here so it can be linked on its own. If the two ever differ, PART-2.md is the one that counts.*

Everything in this account is public and checkable. Nothing below has been edited after the fact, and
where a timestamp matters it is given to the minute in UTC so the sequence can be read without taking
anyone's word for it.

**The software under review**

- The repository: <https://github.com/TruthMachine/ElectrumSVP>
- The v0.3.0 release announcement: <https://electrumsv.io/articles/2026/electrumsvp-0_3_0.html>
- What was read: tag `v0.3.0`, which is tag object `dde598cb6471b3a5743bca4b3829ff44c4f4976f` and
  peels to commit `4230c6de66e7c63adb248174e880d8877bb29351`. Both independent reviewers confirmed
  that resolution against their own checkouts before reviewing anything.

**Part 1, and the request for a private channel**

- **Part 1 of this reading**, published 7 December 2026 at 17:09 UTC:
  <https://gist.github.com/RexStarBSV/04cb08daab453d7e34daa918887964b5>
- **The issue asking the maintainer to open a private reporting channel**, opened 7 December 2026 at
  17:09 UTC: <https://github.com/TruthMachine/ElectrumSVP/issues/44>
- The first comment on that issue, one minute later, carries the link to Part 1 and states the
  deadline: "The seven day period (168 hours from the time this issue was posted) ends at 14 December
  2026, 17:10 UTC."
- **The issue was closed at 18:27 UTC the same day**, 78 minutes after it was opened. No private
  channel was opened, no security policy was added and no advisory was published, then or since.
- A comment on the Part 1 gist, at 19:23 UTC that evening, records that the account was blocked on
  GitHub and the issue closed, and is the reason the rest of this has had to be conducted in public.

**The maintainer's earlier public position on proof verification**

- Issue #21, "Coordinated security disclosure", opened 29 October 2026 and closed:
  <https://github.com/TruthMachine/ElectrumSVP/issues/21>. Part 1 quotes the maintainer's statement
  there exactly. It matters to finding S-1 because the statement rests on a proviso, that the proof is
  correctly verified, and the proof side is the half that is not strict enough.

**The maintainer's response, and mine** (added 22 December 2026, not part of PART-2.md)

- His issue #48, opened 22 December 2026 at 00:03 UTC:
  <https://github.com/TruthMachine/ElectrumSVP/issues/48>
- His document, at the exact commit answered:
  <https://github.com/TruthMachine/ElectrumSVP/blob/6d9e3f198d764e71ad3155e403f6f59e37cd6303/Project%20Response%20to%200.3.0%20Review%20Part%202.pdf>
- My answer: [RESPONSE-TO-MAINTAINER.md](RESPONSE-TO-MAINTAINER.md)

**What is deliberately not linked**

The private repository used for the independent review is not named or linked. That is not reticence
about the product, whose name and version appear throughout this document: it is the reviewers'
anonymity. One reviewer asked not to be named, and anything that points at where the review was
carried out is a step towards identifying them.

The detailed report is not published and is not linked, because it has not been delivered: there is
still nowhere private to send it. It contains locations, confirmation steps and suggested patches for
all 45 items, and it goes to the maintainer in full the moment a channel exists.

---
