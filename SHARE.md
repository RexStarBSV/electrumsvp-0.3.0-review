# If you want this to reach the people it should

*This is section 7 of [PART-2.md](PART-2.md), repeated here so it can be linked on its own. If the two ever differ, PART-2.md is the one that counts.*

This report is of no use sitting here. Two groups need it, and in both cases the person who wrote it
cannot be the one who delivers it.

### Tell someone who uses ElectrumSVP

Most people running a wallet do not read security reports, and the advice in section 3 is useless to
someone who never sees it. If you know anyone holding BSV in ElectrumSVP v0.3.0 or v0.2.0, the single
most useful thing you can do is send them section 3 and nothing else. They do not need the 45 findings.
They need to know not to rely on it for large funds, to leave the decoy option off, not to treat a
confirmation as final, not to change their password on a wallet with imported keys, and to treat the
wallet file as if it were their recovery words.

Posting this where ElectrumSVP users will see it is welcome and is the point of publishing it at all.

### Pass it to the maintainer, because I cannot

**The author of this report is blocked by the maintainer on GitHub and on X.** That is their right, and
it is not a complaint. It is a practical problem: the report cannot be delivered, the issue asking for a
channel was closed 78 minutes after it was opened, and every later attempt to reach them goes to an
account that cannot see it. The record of all of that is in section 0.

So if you are someone the maintainer will hear from, passing this on is genuinely the only remaining
route. A link to this page is enough.

**Please do it civilly, and please do not pile on.** Do not abuse the maintainer, do not demand a
response, and do not treat this as a reason to attack a volunteer who has kept a wallet alive for this
ecosystem for years. A disclosure that produces a mob has failed, whatever it got right about the code,
and anyone using this report as cover for that is not helping its author, its reviewers or its readers.
One courteous message, or one link, is worth more than a hundred angry ones and is all that is being
asked for.

### There is already a channel here, and the block does not close it

The issues and discussions of this repository are open, and they are a channel the maintainer can use
today. The block runs one way: it stops the author of this report from interacting on the ElectrumSVP
repository, and it does not stop anyone from posting here. Nobody has to unblock anybody for a reply
to be possible.

That is not a substitute for the private channel asked for below, because the detailed report must not
be posted in public and will not be. It does mean that a correction, a dispute, a question, or simply
"send it to this address" can be said here, immediately, by anyone including the maintainer.

**One rule in this repository, and it is the same rule the report itself follows: no exploit detail,
no reproduction steps and no proof-of-concept code in a public issue or discussion, for any of the 45
items.** If you have that kind of detail, say that you have it without saying what it is, and it will
be handled the way the original report is: privately, and offered to the maintainer first. Anything
posted in breach of that will be removed promptly rather than left up while it is argued about.

### The request to TruthMachine, stated plainly

**Please open a private channel so the detailed report can be delivered.** Any of these is enough, and
each takes minutes:

- Switch on private vulnerability reporting in the ElectrumSVP repository settings, which GitHub
  provides at no cost and which creates a private, auditable thread.
- Add a `SECURITY.md` with any contact address.
- Name any other channel, anywhere, including one that does not involve GitHub or the author at all.
  If you would rather receive it through a third party you trust, say who, and it goes to them.

The moment one exists, the full report goes over, with locations, confirmation steps and suggested
patches for all 45 items, with no conditions and nothing withheld, and with no requirement that you
reply, credit anyone or acknowledge receipt. There is also a standing offer to retest a fixed release
at no cost, and section 6 commits in advance to reading the next release and to making fixes the
headline of that report rather than a footnote.

**None of the 45 items suggests bad faith**, and that is said in section 5 and meant. Keeping a BSV
desktop wallet alive is difficult, largely unrewarded work, and v0.3.0 contains real effort and real
improvements. The findings are the defects of a large codebase carried by very few hands. The only
thing being asked for is a way to hand over the detail so it can be fixed.

---
