# What happens next, and the next audit

*This is section 6 of [PART-2.md](PART-2.md), repeated here so it can be linked on its own. If the two ever differ, PART-2.md is the one that counts.*

### The detailed report is still on offer

The detailed report, with locations, confirmation steps and suggested patches for all 45 items, is
written and undelivered, because there is still no private channel to deliver it to. It goes to the
maintainer in full and immediately the moment one exists: private vulnerability reporting switched on,
a security contact published, or any channel they name. That offer has no deadline and no conditions.

### There will be one more audit, of the next release

**This is a commitment, made in advance and in public, so that nobody has to wonder what happens
next: when a further release of ElectrumSVP appears, it will be read once more, and the result will
be published whatever it says.**

It is one more audit, not a standing watch. Saying so plainly matters in both directions. The
maintainer is not being put under indefinite observation by a stranger, and readers are not being
promised an ongoing service that may quietly stop. One release, one reading, one honest report, and
then this ends unless there is a reason for it not to.

No date is given for it, because no date is owed. It happens when a release appears, not on a
schedule.

**What that audit will look for, in this order:**

1. **Whether each of the 45 items is fixed.** Every one will be checked individually and recorded as
   fixed, partly fixed, not fixed, or no longer applicable because the code it concerned is gone. A
   partial fix will be described as a partial fix and not rounded up to a fix. Where an item was
   marked in this report as not established by reading, the new reading will say whether the release
   settles it.

2. **Whether the fixes actually close the problem, or only move it.** A change that silences a symptom
   while leaving the cause reachable by another route is not a fix, and will be reported as what it
   is. This is the most useful part of a second reading, and the part a maintainer rarely gets from
   anyone: the first audit tells you where the holes are, and only a second one tells you whether the
   patches hold.

3. **Regressions.** Whether anything that worked correctly in v0.3.0 has been broken by the changes.
   The list of what was confirmed to be good in section 5 is the baseline for this, and every item on
   it will be re-checked: the checksums and their signature, the shipped header file, the block
   header side of the proof check, paged history, the watch-only workflow, the animated code transfer,
   and support for an alternative server implementation. Fixing security problems is the most common
   way to introduce functional ones, and nobody is served by a release that is safer and broken.

4. **New issues in new code.** Whatever the release adds will be read on its own terms, not only as a
   patch to what came before. New features bring new surface, and the features in v0.3.0 brought most
   of the new surface in this report.

5. **Whether the process problems are addressed.** Whether a private reporting channel now exists, and
   whether there is a security policy, a contact and a way for the next person to report something
   without having to do any of this in public. That single change would make most of this document
   unnecessary next time, and it is the recommendation that costs the least to act on.

**Same method, same standards, same restraint.** It will be done the same way: by reading the released
source, with no live testing and no exploit code, with every claim pointing at something checkable,
with anything uncertain labelled as uncertain, and with the same rule about coordinates. Anything
found and still unfixed will again be reported in impact terms only, with the detail offered privately
first and a period to fix it before anything is published. The same courtesy applies however this
round ends.

**Fixes will be credited properly, and prominently.** If the next release closes these findings, that
will be the headline of the next report, not a footnote in it. Writing that would be a better outcome
than writing this one, and it is the outcome being hoped for. A maintainer who fixes 45 issues in a
volunteer project deserves to have that said loudly by the person who raised them.

**If it is independently reviewed again, it will say so**, including who took part and what they could
not verify, under the same embargo and the same anonymity terms offered here.

### Corrections and challenges

Anyone who maintains a BSV wallet and wants these findings checked against their own code is welcome
to ask. So is anyone who believes something here is wrong: a correction will be published as
prominently as the original claim, with the date and what was wrong, and in the same place rather than
quietly edited into the original text.

---
