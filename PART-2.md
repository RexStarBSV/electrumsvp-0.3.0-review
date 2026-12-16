# PART 2 of a reading of ElectrumSVP v0.3.0

By RexStarBSV (RexStarBSV@protonmail.com)

Published at the end of the seven-day period announced in Part 1. Part 1 is unchanged; this part says
what each problem is, what it could cost you, and how it can be fixed.

**If you have arrived here first, section 0 has every link in order:** Part 1, the issue asking for a
private reporting channel and the record of its closure, the release being reviewed, and the exact
commit all of it was read against.

---

## How to read this, and where the detail stops

**There are no file paths, line numbers, function names or reproduction steps in this part.** Part 1
promised that for anything still unfixed those would be left out, and nothing has been fixed, so they
are left out for all 45 items.

Every finding below has the same four parts:

- **What it is**, in plain words.
- **How it could be used against you**, as a scenario from your side of it.
- **What someone would need**, meaning the position an attacker has to be in, not the steps they
  would take.
- **The fix.**

The scenarios are deliberately written from the victim's point of view. They tell you what position
someone has to be in and what they walk away with, because that is what you need in order to judge
your own risk. They do not tell anyone what to send, what to change or how to build anything, because
that is what turns a disclosure into a weapon. If a scenario reads as though it stops just short of
the interesting part, that is on purpose.

A note on the word "attacker". Several of the worst items here need no attacker at all. They are
things that go wrong during ordinary use, on their own, and they are marked as such.

---

## 0. The record: every link, in order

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

**What is deliberately not linked**

The private repository used for the independent review is not named or linked. That is not reticence
about the product, whose name and version appear throughout this document: it is the reviewers'
anonymity. One reviewer asked not to be named, and anything that points at where the review was
carried out is a step towards identifying them.

The detailed report is not published and is not linked, because it has not been delivered: there is
still nowhere private to send it. It contains locations, confirmation steps and suggested patches for
all 45 items, and it goes to the maintainer in full the moment a channel exists.

---

## 1. What has happened since Part 1

Part 1 was posted on 7 December 2026 with a seven-day deadline for the security findings, ending
14 December 2026 at 17:10 UTC. Three things happened in that week.

**The report was reviewed independently.** Rather than publish one reader's opinion, the findings were
put, under embargo, to independent reviewers in a private repository, each with read-only access to
the full detail including locations and confirmation steps.

**The review validated all 21 findings and added 24 more.** See section 2.

**Nothing was fixed.** At the time of writing the public repository has a single branch, at the same
commit the review was carried out against, with no commit of any kind since the day the release and
the issue were published; there is no release after v0.3.0; and the issue asking for a private
reporting channel was closed 78 minutes after it was opened, with no channel opened, no security
policy added and no advisory published. The detailed report still has nowhere private to go.

I would much rather be writing that the fixes landed. They did not, and the deadline was stated in
advance, so this is what was promised.

**What happens after this is also stated in advance: when a further release appears it will be read
once more, to check every one of these findings, to check whether the fixes hold rather than merely
move the problem, and to look for regressions in what currently works.** That is set out in full in
section 6. It is one more audit and not a standing watch, and if the next release closes these
findings that will be the headline of the next report rather than a footnote in it.

---

## 2. The independent review

Three reviewers were invited into a private, embargoed repository. Two took part; a third was invited
and was not able to.

The two worked separately, each with read-only access to the full detail, and neither saw the other's
notes. **[kodyVim](https://github.com/emmydev9) ([@kodyvim_](https://x.com/kodyvim_)) consented to be
named, and confirmed that consent again for this public report. The other reviewer asked not to be
named, and that is respected here and everywhere else.** Nothing in this report narrows who they are:
not the order anyone appears in, not their timezone, not how they were reached, not any detail of how
they work, and not which part of the result came from which reading. The result below is the review's,
reported together on purpose and at the reviewers' request.

**What the review returned.**

- **All 21 findings validated** against the released commit, and **all 21 severities confirmed**
  against the published scale, with precision notes on four and explicit boundaries recorded wherever
  a claim depends on a running server, a GUI session or a library that was not installed.
- **24 further items supplied**: 19 that were not in the report at all, and 5 that extend findings
  in it.

**Method.** Source inspection against the released commit, with no live network testing and no exploit
code, plus an offline check of the proof-walking logic for the highest-severity item, written
independently rather than copied from the report. Anything that could not be settled by reading was
recorded as not verified rather than confirmed.

The review asked that the technical details of the more serious items stay private until the
maintainer has patched them. That request is honoured, and it is the same standard applied to the
original findings. The review's own closing words are the right frame for all of this: the findings
are shared in good faith, for consideration by the maintainer, and regardless of any disagreements or
competition in the ecosystem, the goal is simply a more honest, hardened and trusted result for
users.

**The combined picture: 45 line items, of which 9 are high severity, 34 medium and 2 low.** To be
precise rather than to inflate it, one of the five extensions does not add a separate issue but
escalates an original medium finding to high, by supplying a second and easier route to the same
outcome.

That is not 45 separate catastrophes. It is one wallet carrying a large number of individually fixable
defects, several of which compound.

---

## 3. If you use this wallet, read this part

- **Do not rely on v0.3.0 or v0.2.0 for large funds.** Going back to v0.2.0 is not a fix: most of the
  serious problems affect it too, and it lacks v0.3.0's genuine improvements.
- **Leave the experimental decoy subscription option off.** As built it can leave you with less
  privacy than with it off.
- **Do not treat a payment as final because the wallet shows it as confirmed.** Check anything that
  matters against a second, independent source before releasing goods.
- **Do not change your wallet password** if the wallet holds imported private keys, or is a multisig
  account made by an earlier version, until a fixed release says it is safe.
- **Treat the wallet file itself as if it were your recovery words.** Keep it and its backups out of
  synchronised folders, and use a long random password rather than a memorable one.
- **If you ever started the wallet's local control interface with an empty password**, assume that is
  still switched off and check it.
- **If you run it on Tails**, do not assume the wallet has turned on Tor routing for you. It has not.
  Set the proxy by hand in the wallet's own settings.
- **If you migrated a wallet from an older version that stored recovery words unencrypted**, assume
  the plain words are still recoverable from the file, and move the funds to a freshly made wallet.
- **Keep recovery words on paper**, and prefer a wallet whose keys never touch an online computer for
  savings.
- **Check downloads** against the published checksums and the checksums against their signature. That
  part of the project works and was verified.

Nobody is known to have lost funds because of any of this, and no such claim is made. The risk is real
enough that waiting for fixes is the cautious choice.

**If you know somebody who uses this wallet, send them this list.** Section 7 says why that matters
more than anything else in this document, and what else would help.

---

## 4. The findings

Severities use the wallet-impact scale published with the original report: loss or theft of funds, key
or seed exposure, trust bypass, privacy leak, denial of service, wrong display.

---

### Group A: Money you think arrived, but did not

#### S-1 (HIGH): a payment can be shown as confirmed when it was never mined

**What it is.** The release's headline improvement is that a payment is only treated as settled once
proof it was included in a block has been checked. The check does not validate the shape of that
proof, so a proof for a transaction that was never mined can be made to match a real block. The block
header side of the check is sound; the gap is on the proof side.

**How it could be used against you.** You sell something for BSV. The buyer pays, and you watch your
wallet. The payment appears, and then it moves from pending to confirmed, which is the moment you have
been taught to trust. You hand over the goods, or you release the digital item, or you mark the
invoice paid. The transaction was never mined and never will be. There is nothing to chase later,
because there is nothing on the chain to chase.

**What someone would need.** Either to be the server your wallet is talking to, or to be anywhere on
the network path between you and it, which the next finding makes easy in the shipped configuration.
A coffee shop network, a compromised home router, or a hostile public server is enough.

**Who is affected.** Anyone relying on the confirmed balance. Merchants most of all, because they act
on confirmation by profession.

**The fix.** Check the length of every element of the proof and bound its depth against the number of
transactions in the block. Both are needed; either alone leaves the gap open.

#### EXT-S5 (HIGH, escalates S-5): one quick dishonest answer at startup can reset your chain history

**What it is.** Early in a session, a single unverified reply can cause the wallet to throw away the
chain history it has built up and fall back to the old copy shipped inside the application. Added by
the independent review; it is the reason S-5 is escalated.

**How it could be used against you.** You open the wallet on a network you do not control. Before you
have done anything, it quietly discards what it knew about the chain and starts again from an old
snapshot. Everything slows to a crawl while it re-downloads, and in the meantime your wallet's picture
of the chain is whatever it is being told. If the same thing happens every time you start, the wallet
may not finish starting at all.

**What someone would need.** To answer faster than the honest hosts, from one of a small fixed set the
wallet consults, or to sit on the network path to one of them.

**Who is affected.** Every user who is not fully offline.

**The fix.** Never replace stored chain history on the word of a single unverified answer; require the
new history to be better than the old one by a rule the wallet enforces itself.

#### S-2 (HIGH): the connection to the server is not verified by default

**What it is.** Server certificate verification is off in the default configuration. This was already
public in Part 1.

**How it could be used against you.** You use the wallet on any network you do not fully control. Some
one between you and the server can read every address you ask about, and can answer in place of the
server. On its own that is a privacy problem. Combined with S-1 it is how a fake confirmation reaches
you, and it is the delivery route for most of Group B.

**What someone would need.** To be on the network path. No certificate, no compromise of the real
server, nothing clever.

**Who is affected.** Everyone on the default settings.

**The fix.** Verify by default. Make any exception explicit, narrow and visible in the interface.

#### EXT-S1 (MEDIUM): verification bundles can be built around a transaction that does not match its own identifier

**What it is.** When the wallet builds or inspects a verification bundle, a transaction whose contents
do not match its stated identifier can be cached and exported, and the simple verification window can
report success without performing the full set of checks.

**How it could be used against you.** You generate a verification bundle to prove a payment to someone
else, or you are sent one and check it. The window says it verifies. What you have proved is not what
you think you have proved, and if you pass the bundle on you pass the problem on with it.

**What someone would need.** To supply the transaction data, or to be the unverified host answering.

**Who is affected.** Anyone using the verification bundle features, which are a selling point of this
release.

**The fix.** Check that a transaction matches its identifier before caching or exporting it, and make
the simple window perform the same checks as the full path or say plainly that it does not.

---

### Group B: Funds you can no longer reach

These need no attacker. They happen during ordinary use.

#### S-4 (HIGH): changing your password can strand imported private keys

**What it is.** Changing the wallet password re-encrypts some keys and not others. Imported private
keys are left encrypted under the old password while everything else moves to the new one.

**How it could be used against you.** Nobody attacks you. You change your password, which is the thing
every security guide tells you to do, and perhaps you change it precisely because you fear the old one
was exposed. Afterwards the coins on your imported keys cannot be used or exported. They need the old
password. If you have forgotten it, or you changed it because it was compromised, those funds are
gone, and the wallet gave you no warning before or after.

**Who is affected.** Anyone with imported private keys who changes their password. Also present in
v0.2.0.

**The fix.** Check every stored key against the old password first, then write the new marker and all
re-encryptions in a single database transaction, with a one-time repair for wallets already affected.

#### S-21 (MEDIUM): a password change can fail half way and split a wallet across two passwords

**What it is.** The password change is not atomic and has no rollback, and a fix in this release makes
the next change fail on certain multisig wallets left in a mixed state by earlier versions.

**How it could be used against you.** You change the password on an older multisig wallet. It fails
part way through. Some keys now need the new password and some the old, and the wallet is in a state
neither password opens completely. You did nothing wrong.

**Who is affected.** Multisig wallets created by earlier versions.

**The fix.** As above: verify everything first, write everything in one transaction.

#### S-6 (MEDIUM): a sweep can leave coins behind on a key you then throw away

**What it is.** Sweeping funds from a paper key can retrieve an incomplete set of the coins on it, and
the sweep path will fall back to unencrypted connections.

**How it could be used against you.** You sweep a paper wallet, see the funds arrive, and destroy the
paper because it is now empty. It was not empty. The coins that were not swept are unreachable,
because you have destroyed the only copy of the key. Separately, anyone watching the network learns
which address you swept, which links that paper wallet to you.

**What someone would need.** For the incomplete-sweep version, to be the server or on the path. The
cleartext fallback needs only someone watching.

**The fix.** Remove the unencrypted fallback, and treat an incomplete result as a failure rather than
a result.

#### EXT-S6 (MEDIUM): the sweep dialog trusts pasted coin data without checking it

**What it is.** Coin data pasted into the sweep dialog is trusted without proof or funding checks, and
a missing field is silently given a default.

**How it could be used against you.** You are helped by someone who sends you the coin data to paste
in, or you copy it from a service. The sweep produces a transaction that is invalid, or that moves
less than you intended, or that leaves coins behind, and the reason is a field that was missing and
quietly assumed.

**The fix.** Verify pasted coin data against proofs and funding transactions, and refuse rather than
default a missing field.

#### S-18 (MEDIUM): opening a file someone sent you can hide your own future funds

**What it is.** Opening an unsigned transaction causes the wallet to create keys up to a position
taken from the file, with no upper limit and no gap-limit check.

**How it could be used against you.** Someone sends you a transaction to look at, which is a normal
thing in multisig and watch-only workflows. Opening it pushes your wallet's key creation far past
where it should be. Months later you restore that wallet from your recovery words on a new machine.
The restore scans a reasonable distance ahead, finds nothing beyond that point, and stops. Funds that
arrived at the far-out addresses are not shown, and you have no reason to suspect they exist.

**What someone would need.** Your account's extended public key, which every unsigned export carries,
so any cosigner or watch-only holder already has it.

**The fix.** Create keys only within the gap limit, and only after you choose to keep the transaction.

---

### Group C: Your wallet file is worth more than you think

These need no network attacker. They need a copy of a file.

#### N-1 (HIGH, new): the wallet password is much weaker protection than it appears

**What it is.** The password is turned into an encryption key by a method that is fast, has no
per-wallet randomness, and is not memory-hard. The encryption itself is unauthenticated, so stored
values can be altered as well as read. Older wallets are worse again.

**How it could be used against you.** Your laptop is stolen, or a backup folder syncs to a cloud
drive, or a piece of malware copies one file and leaves. The thief does not need your password. They
take the file away and guess at enormous speed, offline, with no limit and nothing to slow them down,
and because there is no per-wallet randomness they can attack many stolen wallets at once rather than
one at a time. A password you chose to be memorable will not survive this. When they succeed they have
your seed and your private keys, which means they have every coin in that wallet and every coin that
ever arrives at it afterwards.

**What someone would need.** Read access to the file, once. No network, no server, no timing, nothing
else.

**Who is affected.** Everyone with a password-protected wallet. Worse for anyone with a short password,
since there is also no minimum length (N-19).

**The fix.** A versioned encryption format using a modern memory-hard key derivation with per-wallet
random salt, and an authenticated cipher bound to the wallet and the field, migrating old records
transparently on first unlock.

#### N-3 (HIGH, new): old plaintext recovery words survive the migration that was meant to remove them

**What it is.** When a wallet is migrated from an older format that stored recovery words in the
clear, the migration removes them from the active records but does not erase the space they occupied
inside the file. The plain words remain recoverable from it.

**How it could be used against you.** You read that older versions stored seeds unencrypted, you
upgraded specifically to fix that, and you believe the problem is behind you. It is not. Anyone who
gets a copy of that wallet file, or of any backup made after the migration, can recover your recovery
words in plain text without guessing anything at all. There is no password step. The upgrade gave you
a false sense that the exposure ended.

**What someone would need.** A copy of the file. That is all.

**Who is affected.** Anyone whose wallet was ever affected by the earlier plaintext-seed problem and
who upgraded expecting it to be cleaned up. That earlier problem is the project's own public issue
[#16](https://github.com/TruthMachine/ElectrumSVP/issues/16), "Seed phrase saved in plaintext even
with a wallet password", reported against v0.2.0-beta.1 and closed on 15 September 2026. If you made
or imported a wallet in a version affected by that, this applies to you, and to every copy and backup
you have made of that wallet file since.

**The fix.** Rewrite the database during migration so the freed space is genuinely gone, and tell
affected users that files and backups made before the fix should be treated as compromised.

#### N-13 (MEDIUM, new): local files are more readable than they should be

**What it is.** Several files are written with permissions more open than needed, including ones
holding activity metadata; a saved image can retain sensitive content; and some configuration writes
are not atomic.

**How it could be used against you.** On a shared or work machine, another account can read files
about your wallet activity. If you ever used the save button on a dialog showing a secret as a code,
that image may still be on disk. If the wallet is interrupted while saving its configuration, the file
can be left corrupt and the wallet may not open.

**The fix.** Tighten permissions, do not write secrets to images, and make configuration writes atomic.

#### N-8 (MEDIUM, new): an empty password can mean no encryption at all

**What it is.** In some paths an empty or absent password silently results in plaintext being stored
rather than an error, and one persistence guard is of a kind that disappears when the program is run
in optimised mode.

**How it could be used against you.** You create or import a wallet through a script or a command-line
path rather than the normal wizard, with no password or an empty one, and the seed or private key is
written into the database unencrypted. Nothing tells you. Normal creation through the interface is not
affected.

**The fix.** Refuse an empty password rather than treating it as "no encryption wanted", and never
guard persistence with a check that can be compiled away.

---

### Group D: Protection silently switched off

#### N-4 (HIGH, new): one launch with a blank password permanently disables local interface authentication

**What it is.** Starting the wallet's local control interface once with an empty password stores that
empty password permanently, leaving the interface unauthenticated on every later start. There is also
no check on which host a request claims to be for, and some settings can be redirected by a connected
client.

**How it could be used against you.** You try the local interface once, following a guide or testing
something, and pass an empty password to get going. You never do it again. From then on, every time
you start the wallet, the full command surface is open with no authentication to any program running
on your computer, and reachable from a website you visit through a well-known browser technique that
turns a web page into a local client. Anything that can speak to that interface can command your
wallet. Nothing in the interface tells you it is open.

**What someone would need.** Any code running on your machine, or a web page you visit.

**The fix.** Never store an empty credential. Require an explicit, visible opt-out. Check the host a
request names, and stop clients redirecting file and data paths.

#### N-2 (HIGH, new): on Tails, the automatic Tor proxy never turns on

**What it is.** The wallet checks whether it is running on Tails by looking for the wrong system file,
so it never recognises Tails and never enables the Tor proxy it is supposed to configure automatically.

**How it could be used against you.** You chose Tails precisely because it routes traffic for privacy,
and you believe the wallet is cooperating with it. It is not. Depending on how
your system is set up, either the wallet cannot connect at all and you never learn why, or it tries to
connect directly, outside the privacy network, exposing the network address you went to considerable
trouble to hide, along with when you use your wallet.

**Who is affected.** Tails users who rely on the wallet's automatic configuration rather than setting
the proxy by hand. Naming the platform here is deliberate: a Tails user needs to recognise themselves
in this, and nothing about naming it helps an attacker, because there is nothing here to exploit. It
is a protection that silently does not happen.

**The fix.** Correct the detection and fail loudly rather than silently when the expected environment
is not found.

#### N-7 (MEDIUM, new): several requests ignore your proxy setting

**What it is.** The update check at startup, exchange-rate lookups and an optional cosigner service
bypass the configured proxy.

**How it could be used against you.** You set a proxy in the settings because you do not want your
network address associated with your wallet use. Every time you start the wallet it contacts the
project's own site directly, outside the proxy, telling that site and everyone on the path your real
address and the times you use your wallet. You did everything the interface asked of you.

**The fix.** Route every request through the configured proxy, with no exceptions.

#### N-14 (MEDIUM, new): frozen coins can be spent anyway on one tab

**What it is.** Coins you have explicitly frozen are not honoured in the coin-splitting tab, and an
example interface allows frozen coins to be included.

**How it could be used against you.** You freeze specific coins to protect them, which may be exactly
how you protect tokens or inscriptions from being spent as ordinary funds. You then use the splitting
tab, and the thing you froze is spent. The protection you relied on was not applied there.

**The fix.** Enforce freezing in every path that can select coins.

---

### Group E: The privacy feature that reduces privacy

#### S-3 (HIGH): the cover traffic is a permanent identifier for your installation

**What it is.** With the decoy subscription option on, the cover values come from a single pool per
installation, and the same values are sent to every server and every wallet.

**How it could be used against you.** You switch the option on for privacy. You keep separate wallets
so they cannot be linked. You use different servers, perhaps over a privacy network. Because the same
cover values go everywhere, a server, or anyone comparing notes between servers, can see that your
separate wallets and separate sessions are one person, with certainty rather than by inference. This
is the one place where turning the feature on leaves you worse off than leaving it off.

**The fix.** Derive the cover set from a per-wallet secret and the server's identity, and never share
stored values across wallets.

#### S-14 and S-16 (MEDIUM): the cover traffic is trivially separable from real traffic

**What it is.** Cover requests are sent with different framing, on a different cadence, in a fixed
order, without the rate-limiting that real requests obey, and they never produce the follow-up
requests that real addresses produce.

**How it could be used against you.** A server that keeps logs simply discards the cover traffic and
keeps the real list, because the two do not look alike. You believe you are hidden in a crowd; the
crowd is wearing a different uniform. Even with the framing fixed, the absence of follow-up traffic
still gives the real addresses away.

**The fix.** Build cover and real requests in one place so they are indistinguishable by
construction, and give cover traffic the same follow-on behaviour as real traffic.

#### S-15 (MEDIUM): the feature contacts a third party directly, around your proxy, and names itself

**What it is.** Part of the feature contacts an outside service directly, ignoring the proxy, and
identifies itself by name in the request.

**How it could be used against you.** You enabled a privacy feature. That feature tells a third party
your real network address, the times you start your wallet, and, by the name it sends, that you are
using this wallet and this feature. The privacy option is how you were exposed.

**The fix.** Route it through the configured proxy and remove the identifying name.

#### S-17 (MEDIUM): a dropped connection can stall the feature for minutes

**What it is.** A connection drop while a cover request is pending stalls the feature for up to around
ten minutes; whether it can also stop the whole network layer depends on a bundled library version and
was not established by reading.

**The fix.** Run it in its own supervised group so its failures stay its own.

---

### Group F: Silent failure: payments that never appear

All of these share one shape. A background worker stops permanently on its first unexpected error
while the session stays open and the interface still looks connected and synchronised. Your wallet's
displayed state and its real state drift apart, with nothing to tell you.

#### S-9 and S-11 (MEDIUM): history and address monitoring stop while the wallet looks fine

**How it could be used against you.** Someone pays you. It never appears. The wallet shows connected
and synchronised, there is no error, and nothing looks wrong, so you tell the sender they did not pay.
The payment is on the chain. Depending on which worker stopped, this affects either updates to your
history or the monitoring of addresses created after the failure, so new receive addresses may simply
never be watched.

**The fix.** Handle errors per item, and when a worker must stop, close the session that depends on it
so you see a disconnection rather than a false calm.

#### S-10 (MEDIUM): a timed-out batch is dropped and the wallet still calls itself synchronised

**How it could be used against you.** Your balance is shown as lower than it is, with no warning and
the word "synchronised" on screen. You may conclude a payment never arrived, or spend on the basis of
a wrong total.

**The fix.** Re-queue on timeout and count outstanding requests in the synchronised state.

#### S-12 (MEDIUM): one malformed reply from one server ends every connection

**How it could be used against you.** A single server, hostile or merely broken, answers one
handshake badly and your wallet loses all of its connections until you change settings or restart.

**The fix.** Validate the reply's shape and contain unexpected errors to the one connection.

#### N-10 (MEDIUM, new): there is no supervisor, so one escaped error stops networking for good

**How it could be used against you.** Any unexpected error in a top-level network task leaves the
wallet open and apparently normal, but permanently disconnected and never updating again.

**The fix.** Supervise the top-level tasks and restart or surface a failure rather than absorbing it.

#### EXT-S13 (MEDIUM): one unobtainable transaction can latch the wallet out of synchronised forever

**How it could be used against you.** A single transaction that cannot be fetched, because it is
oversized or a server withholds it, means your wallet never reports itself synchronised again and
generates endless background traffic. You cannot tell whether you are up to date.

**The fix.** Treat a permanently unobtainable item as a bounded failure rather than an endless retry.

#### N-15 (MEDIUM, new): several crashes can block spending or opening the wallet

**How it could be used against you.** Creating a zero-fee transaction, spending a coin that another
copy of the wallet froze, or a malformed contact entry can crash the wallet in ways that stop you
sending, stop you seeing your balance, or stop the wallet opening at all.

**The fix.** Handle these cases rather than failing on them.

---

### Group G: A server or a file can exhaust or mislead your wallet

#### S-8 (MEDIUM): the wallet believes the server about how much history there is

**How it could be used against you.** A dishonest server reports an enormous amount of history. Your
wallet tries to take it all, with no cap on entries, pages or total time, and either exhausts your
machine's memory or hangs forever, showing no error.

**The fix.** The client sets its own bounds and enforces them.

#### S-13 (MEDIUM): one oversized transaction blocks its neighbours and retries forever

**How it could be used against you.** Requests are batched and never reduced to single requests, so
one transaction too large to deliver stops several unrelated ones from ever being stored, in a loop.

**The fix.** Fall back to single requests and treat an oversized reply as its own failure.

#### S-7 (MEDIUM): one server can poison your list of servers, permanently

**How it could be used against you.** You connect once to a hostile server. It hands your wallet a
list of further servers, which are added without validation or limit and saved across restarts,
including private and loopback addresses. From then on, the set your wallet chooses future connections
from has been shaped by that one server, long after you stopped using it.

**The fix.** Keep server-supplied hosts out of main-server selection, bound them, and do not persist
them.

#### N-5 (MEDIUM, new): servers are never blacklisted, because the flag is hardcoded off

**How it could be used against you.** A server that misbehaves, serves bad headers or breaks the
handshake is never dropped from selection, so your wallet keeps going back to it. This makes the two
findings above worse than they would otherwise be.

**The fix.** Let the blacklist flag mean what its name says.

#### N-11 (MEDIUM, new): a scanned code can exhaust your machine

**How it could be used against you.** You scan a transaction code someone gives you, which is exactly
what the new animated-code transfer feature invites you to do. Compressed content is expanded with no
size limit and the animated scanner accepts an unbounded number of frames, so a crafted code can
consume your memory or hold the scanner open indefinitely.

**The fix.** Bound the decompressed size and the frame count, and time the scanner out.

#### N-12 (MEDIUM, new): payment links accept negative and absurd amounts

**How it could be used against you.** A crafted payment link carries a negative amount or an
exponent large enough to produce a nonsensical value, which the wallet accepts and then has to display
or act on.

**The fix.** Validate amounts from links within sane bounds.

#### N-17 (MEDIUM, new): a wrong constant corrupts which coins are considered spent

**How it could be used against you.** A piece of the code that filters coins uses the wrong value for
"spent", so lists of your available coins can include coins already spent or omit coins you still
have. What you are shown, and what gets selected for spending, can both be wrong.

**The fix.** Correct the constant and test the filter against known data.

---

### Group H: What is signed is not what is shown

This group matters more than its severity suggests, because the entire purpose of offline signing is
to be the thing that tells the truth when the online machine may be lying.

#### S-19 (MEDIUM): the fee you approve is not the fee you pay

**What it is.** The amounts and fee shown before signing come from the file being signed rather than
from the parent transactions, while the signature commits to the true values. The correction appears
only after signing.

**How it could be used against you.** Your online machine is compromised, or a file is tampered with
in transit. The signing window shows a small, ordinary fee. You approve it. The signature commits to
the real values, and the difference, which can be most of the balance, is paid to miners. By the time
the corrected figure is displayed, you have already signed.

**The fix.** Compute every displayed value from the parent transactions and refuse to sign on any
disagreement.

#### EXT-S19 (MEDIUM): and there is no excessive-fee guard at broadcast

**How it could be used against you.** The same scenario, with the last safety net missing: nothing
checks for an absurd fee at the moment of broadcast, so a user who signs and sends immediately has
nothing standing between the mistake and the chain.

**The fix.** Add an excessive-fee check at broadcast and do not skip checks when an entry is absent.

#### S-20 (MEDIUM): the headline amount can misstate what you are paying, and to whom

**What it is.** The headline amount decides which outputs are yours from a flag inside the file, while
the detailed list resolves the same question from keys the wallet actually derives. The two can
disagree.

**How it could be used against you.** You glance at the top line, as everyone does, and it says you
are paying a small amount, perhaps only a fee. The detailed list, which you did not expand, says
otherwise. You approve a payment of a different size to an address that is not yours.

**The fix.** Decide ownership only from keys the wallet derives, in both places.

---

### Group I: Requests you did not ask for

#### N-6 (MEDIUM, new): payment links fetch remote content without consent, around your proxy, and render it

**What it is.** A payment link containing a URL is fetched automatically, without consent, bypassing
the proxy; an unverified success response is accepted; and error content from the remote host is
rendered as formatted text in the wallet's own dialog.

**How it could be used against you.** You paste or scan a payment link, which is an ordinary thing to
do. Before you approve anything, your wallet has already contacted the address in the link, outside
your proxy, revealing your real network address. The remote side can have your payment marked as
acknowledged when it was not, or redirect where it goes. And because its error text is rendered as
formatted content inside a native wallet dialog, it can present a convincing, clickable message that
appears to come from your wallet rather than from a stranger.

**The fix.** No automatic fetch without consent, everything through the proxy, never render remote
content as formatted text, and never accept an unverified acknowledgement.

---

### Group J: Chain data handling

#### N-9 (MEDIUM, new): a fork can corrupt the stored header file

**How it could be used against you.** Your wallet experiences an ordinary chain fork, or receives
competing headers from the servers it is connected to, and the stored header file is left corrupt.
Local verification then reads wrong data, and on the next start the wallet has to wipe and reload.

**The fix.** Write headers in a way that survives a fork, and check work when connecting a header.

---

### Group K: Bundled and example code

#### N-16 (MEDIUM, new): a prebuilt binary is shipped and run without any check

**What it is.** A prebuilt binary for one platform's code scanner is committed to the repository and
executed without verification of its contents.

**How it could be used against you.** You are on that platform and you scan a code, possibly one
showing a seed or a transaction to sign. The program doing the scanning is a binary nobody rebuilds
and nothing verifies. If it were ever replaced, in the repository or on your disk, nothing would
notice, and it sits in the path of your most sensitive material.

**The fix.** Verify bundled binaries against a published hash, or build them as part of the release.

#### N-18 (LOW, new) and N-19 (LOW, new): example code and policy gaps

**What they are.** A regtest-only example contains a path-traversal flaw and a hardcoded test key, and
is the kind of code people copy into production. Separately: no minimum password length, a search-path
precedence issue, a default host for the local interface, a lockfile race, and unused custom
cryptography still in the tree.

**How it could be used against you.** The password policy gap is the one that touches ordinary users,
because it is what makes N-1 worse: nothing stops you choosing a password that the weak key derivation
will give up quickly.

**The fix.** Remove or clearly mark the example, set a minimum password length, and delete the dead
cryptography.

---

## 5. What was confirmed to be good

Both reviewers were asked to check this as carefully as the rest.

The published checksums verify, and the signature over them verifies. The header file shipped with the
release checked out clean. The block header side of the proof check is sound. Paged history for very
large wallets, the watch-only workflow, animated code transfer between devices, and support for an
alternative server implementation are real work that users asked for, and the release notes are
accurate about what was added.

None of the 45 items suggests bad faith. They are the defects of a large codebase carried forward by
very few hands, and keeping a desktop wallet alive for this ecosystem is difficult and largely
unrewarded work.

---

## 6. What happens next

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

## 7. If you want this to reach the people it should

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

## 8. Method and its limits

The source of tag v0.3.0 at the released commit was read and compared with v0.2.0. The wallet was not
run, the tests were not run, no live network testing was done and no exploit code was written. Where a
consequence depends on what a running server presents, on exact timing, or on the version of a bundled
library, it is marked as not established by reading, both here and in the detailed report.

The independent reviewers worked from the same released commit and verified the scope before reviewing
anything. Both worked by source inspection only, with no live testing and no exploit code, and both
recorded explicitly what they could not verify in their environment.

The scenarios in section 4 describe what a finding makes possible. They are written from the reading,
not from observation: no scenario in this document was carried out against a running wallet, and none
should be read as a report of something that has happened to a real user.

More than one careful reading of the same source, by people with no stake in the first reader's
conclusions, is the part of this exercise worth the most, and the reason the review was done rather
than simply publishing.
