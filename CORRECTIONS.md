# Corrections

Empty at publication, and that is deliberate rather than a claim of perfection.

If anything in this repository is wrong, open an issue. Every correction is recorded here with its
date, what was claimed, what is actually true, and who pointed it out if they want the credit. The
original text is not quietly edited: a reader who saw the first version must be able to find out what
changed.

This applies to everything, including a severity someone thinks is overstated, and including a finding
someone can show is not a finding at all.

## 22 December 2026: N-17 was rated too high

**What was claimed.** PART-2.md rated N-17 as medium and said a wrong constant could make the wallet show or spend the wrong coins.

**What is true.** The constant was wrong, but the maintainer reports that the code containing it was never called. Dead code has no effect on a user's coins, so the impact described did not exist.

**Who pointed it out.** TruthMachine, in his response of 21 December 2026.
