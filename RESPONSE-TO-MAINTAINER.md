# Response to TruthMachine

By RexStarBSV (RexStarBSV@protonmail.com), 22 December 2026

This answers:

- His issue: [Project Response to: (ElectrumSVP 0.3.0 review – Part 2), issue #48](https://github.com/TruthMachine/ElectrumSVP/issues/48)
- His document: [the PDF, at the exact commit answered here](https://github.com/TruthMachine/ElectrumSVP/blob/6d9e3f198d764e71ad3155e403f6f59e37cd6303/Project%20Response%20to%200.3.0%20Review%20Part%202.pdf)

It concerns [Part 1](PART-1.md) and [Part 2](PART-2.md) of this review. I have taken his response at face value. I have not tested his new code, so where this page says "he says it is fixed", that is all it means.

## The short version

He calls the findings lies and propaganda. In the three days before he published that, he pushed 21 commits, and he cites most of them as fixes for those same findings.

You don't patch propaganda.

## Who I am and why I did this

I am not on anyone's payroll, for my BRC work or for anything else I do here. I work independently and for free, for the good of the BSV ecosystem, and I take it seriously. I write BRC proposals and I build BSV wallets of my own, so weigh my findings with that in mind, and check them against his code.

Nobody commissioned this review. It was not an attack. It was an honest effort to help the project and to protect the people who use it.

He quotes someone else as wanting his project dead. I am not that person and I do not speak for them.

## What the record shows

| When (UTC) | What happened |
|---|---|
| 7 December, 05:40 | Version 0.3.0 is released |
| 7 December, 17:09 | I publish Part 1 with the details held back, and [ask for a private channel](https://github.com/TruthMachine/ElectrumSVP/issues/44) |
| 7 December, 18:27 | He closes that request, without a comment |
| 14 December | Part 2 is published. He has made no commit since release day |
| 18 December, 23:40 | The first fix is committed |
| 21 December, 06:43 | The 21st commit |
| 21 December, 23:53 | He publishes his response calling the findings lies |

He says the serious issues had already been reported to him by others. Then he knew, and the fixes still came only after Part 2.

## No user has these fixes

The only version people can download is still 0.3.0, from 7 December. His response gives no date for the next one. If you use ElectrumSVP today, you have none of these fixes, and the [safety advice in Part 2](PART-2.md#3-if-you-use-this-wallet-read-this-part) still applies.

## "Fabricated"

His own words, side by side:

| Finding | What he calls it | What he then says |
|---|---|---|
| N-2, Tails detection | "completely unfounded and a fabricated lie" | "I did find a small bug in a platform check which detects TAILS". His commit is titled "Fix Tails detection during config initialization" |
| S-19, the fee shown before signing | "another fabricated claim" | "I had forgot to add the previous output option to the animated QR code workflow in version 0.3.0, and it is now added" |
| EXT-S19, no excessive-fee check at broadcast | "largely unfounded" | "this may not be on the broadcast path" |
| S-18, coins hidden from view | "Nothing is hidden" | "if coins ever become hidden", change a setting |

On N-2, he also says his own tests on Tails show the traffic going through Tor. We did not test that. The finding was that the wallet fails to recognise Tails, and that is what he fixed.

## Claims that are not true

- **"That improvement is ignored by the reporters"**, about his new TLS option. Part 1 has a paragraph on it, headed "'Enhanced TLS verification' is an opt-in checkbox, off by default", and asks him questions about it.
- **We "used only regtesting."** Part 2 says: "The wallet was not run, the tests were not run". It was a source review, and we said so.
- **Findings marked "new" show that the report did not exist when Part 1 came out.** Part 2 explains the label. The first report had 21 findings. The independent review then added 24 items.
- **We offered no fixes.** Every finding in Part 2 comes with one.
- **We are anonymous.** I publish under one pseudonym with a working email address. One reviewer, kodyVim, is named. The other asked not to be.

## What he has not fixed

By his own account:

- **N-1 (HIGH), weak protection of the wallet file.** He considered a fix and decided against it. He writes: "Most simple passwords won't protect you from brute force attacks on the wallet file." He adds that weaker encryption makes a wallet easier to recover if you forget the password. It is also easier for a thief.
- **S-2 (HIGH), the server is not verified by default.** Still off by default. He tightened the sweep feature only. He also writes that "the vast majority of servers have upgraded to CA certificates", which weakens his main reason for leaving it off.
- **N-5, bad servers are never blacklisted.** He confirms it and is leaving it, because he does not yet know why it was turned off.
- **N-9, a fork can corrupt the header file.** He calls it a "known issue" with no full fix yet.

He cites commits against 22 of the 45 items. Most of the other 23 he disputes, declines or puts off. For many of them he says we demonstrated nothing and kept the details from him. We kept them from the public, because users are still exposed. He could have had them on 7 December.

## Where he is right

**N-17 was wrong as we rated it.** We said a wrong constant could affect which coins the wallet shows and spends. He says that code was never called, and he has removed it. The constant was wrong, but dead code does not put anyone's coins at risk. It should not have been rated medium. This is recorded in [CORRECTIONS.md](CORRECTIONS.md).

He also fixed things, and that is good for his users. The next release will be read once more, as promised, and fixes that hold will be the headline.
