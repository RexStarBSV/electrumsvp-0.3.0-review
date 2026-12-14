# A reading of ElectrumSVP v0.3.0

By RexStarBSV (RexStarBSV@protonmail.com)

**The issue on the ElectrumSVP repository: https://github.com/TruthMachine/ElectrumSVP/issues/44**

---

## For people who use ElectrumSVP: the short version

**Thank you first.** Keeping a BSV desktop wallet alive is hard and mostly thankless work. TruthMachine has kept ElectrumSVP shipping since 2025, and v0.3.0 carries real effort: support for the ElectrumR server, paged history for very large wallets, a watch-only workflow, animated QR transfer between devices, signed checksums that do verify, and a shipped header file that checked out clean. I want this project to succeed. Nothing below is a judgment on the person who builds it.

**My recommendation: do not rely on v0.3.0 or v0.2.0 for large funds yet.** I read the v0.3.0 source, and what changed since v0.2.0, and found a long list of security problems: 21 that I rate high or medium, four of them high. Going back to v0.2.0 is not a fix. v0.2.0 is affected by most of the serious problems, and v0.3.0 also contains real improvements over it. If you already run either version, please treat it as software still under repair:

- Do not move large amounts into it, and do not rely on it alone for savings.
- Do not switch on the experimental decoy subscription privacy option. As built, I believe it can leave you with less privacy than with the option off, and it does not yet do what it sets out to do.
- Do not treat a large incoming payment as final just because this wallet shows it as confirmed: the History tab can show a payment as confirmed on the server's word alone (see "The settlement rule is real" below). Before you release goods or rely on it, check it with a second, independent source.
- Keep the recovery words of any wallet that matters on paper, and prefer keeping large balances in a wallet whose keys never touch an online computer.
- Check every download against `SHA256SUMS`, and check `SHA256SUMS` against its signature `SHA256SUMS.asc`, both from the project page, before you run it.
- Do not change the wallet password on a wallet that holds imported private keys, or on a multisig account from an earlier version, until a fixed release says it is safe.

I am not aware of anyone having lost funds because of these problems, and I am not claiming that anyone has. I am saying that the risk is real enough that waiting for the fixes is the cautious choice.

**Where things stand.** A detailed report exists: each finding with where it is, who could use it, how to confirm it and a suggested fix. It has not been delivered yet, because the project has no private way to receive it: GitHub private vulnerability reporting is off, and there is no security policy, advisory or contact address (the evidence is in Part 1). On 7 December 2026 I posted an issue asking the maintainer to open one: https://github.com/TruthMachine/ElectrumSVP/issues/44. The issue is the only notice I can give; the report itself goes only to a private channel the maintainer opens or names, the moment one exists.

**The deadline is seven days, for all of the security findings whatever their severity, counted from the moment I posted the issue and ending at 14 December 2026, 17:10 UTC.** The clock runs from the time the issue was posted whether or not a channel has been opened, and the issue is where to follow it: https://github.com/TruthMachine/ElectrumSVP/issues/44. The design questions in this page carry no deadline; answers are welcome whenever the maintainer has time. On that date, or earlier if fixes ship, I will publish Part 2 of this page, which says what each problem is and how it was or can be fixed. For anything still unfixed it will leave out locations and reproduction steps. If fixes land sooner I will say so here, credit them, and happily retest.

**What is in this page.** I have not published the specific findings. Part 1 covers design choices, build and release facts, behaviour the maintainer has already discussed in public (the TLS default, the side request path and the sweep path's certificate handling), a few lower-severity design points, and what users need now to protect themselves (why to leave the decoy option off, including what it contacts; why not to rely on "confirmed" alone). It then asks the maintainer direct questions. Part 2 is not on this page yet.

---

Source read: tag `v0.3.0`, commit `4230c6de66e7c63adb248174e880d8877bb29351`, released 2026-12-07, compared with v0.2.0. Every factual claim points at a file and line in the v0.3.0 tree, quotes the release article or the maintainer exactly, or names the GitHub record it comes from. Paths are relative to the `electrumsv/` package unless they start with `scripts/`, `contrib/`, `.github/`, `pubkeys/`, `README.rst`, `RELEASE-NOTES` or `pyproject.toml`.

I did not run ElectrumSVP or its tests; everything here comes from reading the source, the release page and the repository's public records. Where I say what a test would show, that is the result I expect from reading, not one I observed. Anything that depends on what a running server presents, or on exact timing, is labelled "not established by reading".

---

# PART 1

## What the release claims

The release article (by TruthMachine, dated December 7, 2026) lists: ElectrumR server support with "a new networking protocol", paginated history, a transaction-count method, "improved batching and concurrency", "enhanced TLS verification", a watch-only workflow with imported-address unsigned-transaction construction and a "new signing protocol", "an animated QR transfer protocol", "experimental subscription privacy using dummy subscriptions", BREAD proof-handling changes (proof required before a transaction is treated as settled; proofs cached only on explicit check or export), coinbase handling, a multisig password-change fix, and this sentence:

> "Using the new networking protocol and ElectrumR APIs, ElectrumSVP has demonstrated support for wallets containing approximately 100,000 transactions, representing a major improvement in large-wallet synchronization compared with previous versions."

## What the maintainer has already said in public

Several things on this page have been discussed in the project's issue tracker before. It would be unfair to write as if they had not, so here is what the maintainer said, quoted exactly, and my answer on the facts.

The issues, so you can read them in full:
- Issue #22, "A private channel to share a description of BREAD?" (opened by me, 2026-10-30): https://github.com/TruthMachine/ElectrumSVP/issues/22
- Issue #21, "Coordinated security disclosure" (2026-10-29): https://github.com/TruthMachine/ElectrumSVP/issues/21
- Issue #19, "Security review of v0.2.0 ..." (2026-10-09): https://github.com/TruthMachine/ElectrumSVP/issues/19
- Issue #15, "Sweep: ship deterministic-nonce fix to master + make TLS verification ..." (2026-09-12): https://github.com/TruthMachine/ElectrumSVP/issues/15
- Pull request #14 (the sweep path, 2026-09-11): https://github.com/TruthMachine/ElectrumSVP/pull/14
- Issue #4, "Request: Publish GPG Public Key for Release Verification" (2026-03-10): https://github.com/TruthMachine/ElectrumSVP/issues/4

**The TLS default (issue #21, the maintainer's reply of 2026-10-31).** The maintainer announced the new option before the release and said how it would ship: "This option will initially be disabled by default." The reasons given: "A large number of Electrum servers in the BSV ecosystem use self-signed certificates. In many cases, the hostname does not match the certificate name, and some otherwise trusted servers have expired certificates." On trust on first use: "Trusting a certificate on first connection creates a potential opportunity for an attacker to intercept that initial connection and establish trust in a fraudulent certificate." And: "As the server ecosystem matures, changing the default may become appropriate."

My answer. The default was announced and explained, and I do not suggest it was hidden. The compatibility problem is real. Three facts sit beside it. First, the release already ships certificate files for its default hosts (`gui/qt/pemcerts/`, ten files), and the sweep path already loads them (`gui/qt/sweep_helper.py:133-137`); pinning exactly those certificates in the main connection needs no trust on first use, so the objection to that approach does not apply to it. In issue #19 the maintainer wrote that certificate pinning "is one approach I'd like to investigate". Second, with the default as shipped the main connection accepts any certificate for any name (`network.py:305-312`), so everything the maintainer says a malicious server can do ("disrupt wallet functionality by providing unreliable service, withholding information, or returning misleading responses") can also be done by anyone on the network path between the wallet and the server. Third, the article heading "Enhanced TLS Verification and Connection Security" does not say that the option is off by default.

**Server-reported heights (issue #21).** The maintainer wrote that a server-reported height "is not itself proof of confirmation", and described the change that became the v0.3.0 settlement rule: "The wallet checks the transaction's verified state rather than relying solely on the reported height when determining whether funds should be treated as confirmed."

My answer. v0.3.0 does what that reply describes for the confirmed balance (`wallet.py:961`), and that is a real improvement over v0.2.0. The History tab does not yet follow the same rule: it still shows confirmations from the server-reported height (`wallet.py:3033`).

**Spending unconfirmed coins (issue #21).** "Importantly, this does not impose a blanket confirmation requirement on ordinary transactions. ElectrumSVP intentionally supports spending unconfirmed transaction outputs, and that functionality remains intact."

My answer. Accepted as a design choice. I do not criticise default spending of unproven coins below; my narrower point is the History display.

**The side request path (issue #21).** "I agree that the current implementation in `verification_utils.py` uses an unverified TLS context." The reply added that it "queries a number of Electrum servers and returns the first successful response".

My answer. The point stands. The path also ignores the new verification option, the user's chosen server and one-server mode, and sends each lookup to seven hosts at once (`verification_utils.py:31-43`, `:395-609`, context at `:494`).

**The sweep path (pull request #14, issue #15, issue #21).** The maintainer described it as using "certificate-based trust with bundled PEM certificates for its trusted servers", agreed in pull request #14 that "disabling hostname verification weakens TLS security", and explained that `sv2.satoshi.io` "currently presents a self-signed certificate for CN=electrumr with no SAN for sv2.satoshi.io", so removing the flag alone "would therefore break some existing configured servers".

My answer. That is an accurate description of the constraint. The remaining point, already made in issue #15, is that the hostname check is switched off while the public roots stay trusted (`gui/qt/sweep_helper.py:123-141`); trusting only the pinned certificate for those hosts would keep them working and close the gap.

**Decoy subscriptions (issue #21).** The maintainer raised the idea there, with the right caution: it "would require careful design to ensure that the additional queries create meaningful ambiguity rather than simply exposing a larger collection of scripts."

My answer. I agree with that test, and my questions about the shipped feature apply it.

**BREAD (issue #22, opened by me: https://github.com/TruthMachine/ElectrumSVP/issues/22).** On 2026-10-30 I asked for a private channel to share a description I had written of the BREAD format. The answer was: "You can just post it here if you want." I posted it. On 2026-11-11 the maintainer wrote: "I don't agree with the summary of BREAD above, there are a lot of inaccuracies so I prefer that this is not used anywhere as some authoritative report on what BREAD is." The same comment explained why the project chose its own format over BEEF, and ended the collaboration.

My answer. I have honoured the first request: nothing on this page relies on that summary, and I describe BREAD only by what the v0.3.0 code emits. I take the choice of an own format as settled and do not ask for it to be justified again; I ask one roadmap question. Nothing here depends on what anyone thinks of BEEF: every point is about what the released code does, with file and line.

**Earlier fixes.** The maintainer's closing paragraph in issue #21 says: "While I don't agree with every interpretation or severity assessment in the report, I appreciate the detailed investigation and have used it to identify and address several areas for improvement." The code bears the second half out, and I list those improvements under "What is genuinely good".

## There is no private way to report a vulnerability

I state this plainly and without blame. As of 7 December 2026:

- GitHub private vulnerability reporting is disabled on the repository (GitHub's API for `TruthMachine/ElectrumSVP` answers `{"enabled":false}`).
- There is no `SECURITY.md` in the v0.3.0 tree, GitHub lists no security policy for the repository, and there is no published security advisory.
- The issue templates are a bug report and a feature request (`.github/ISSUE_TEMPLATE/bug_report.md`, `feature_request.md`), blank issues are disabled (`.github/ISSUE_TEMPLATE/config.yml`: `blank_issues_enabled: false`), and Discussions are off. Every route is public.
- I found no contact address for the project. `README.rst:117-134` ("Reporting Bugs") points to the public issue tracker. The only address in the project metadata belongs to the upstream ElectrumSV author (`pyproject.toml:27`). The maintainer's commits carry a GitHub no-reply address, and the maintainer's GitHub profile lists no email.
- The "Reporting Problems" section of the release article asks only for ordinary bug reports ("users are encouraged to report crashes, transaction problems, verification failures, synchronization issues, or other unexpected behavior") and says "Please do not publish wallet seeds, private keys, passwords, or other sensitive wallet information when reporting an issue."

Two earlier attempts show the same gap. The one earlier attempt at a coordinated disclosure that I can find (issue #21, 2026-10-29) was posted in a public issue as a block encrypted to the maintainer's key. About 84 minutes later its reporter posted the full text and closed the issue, writing: "The maintainer no longer considers a process of coordinated disclosure to be necessary." I do not know what passed between them, so I draw nothing from that beyond the absence of a channel. And when I asked for a private channel in issue #22, for a document that was not about security, the answer was "You can just post it here if you want." That was a reasonable answer for that document. A vulnerability report is different.

What I have asked the maintainer to do, in the issue on the ElectrumSVP repository (https://github.com/TruthMachine/ElectrumSVP/issues/44): enable GitHub private vulnerability reporting (repository Settings, Security, Private vulnerability reporting) or publish a security contact, as soon as possible. I will deliver the full report privately to whichever channel the maintainer opens or names. The seven day clock runs from the time the issue was posted until 14 December 2026, 17:10 UTC either way, so the sooner a channel exists, the more of the seven days the maintainer has with the detail in hand. Any reply will appear in that issue: https://github.com/TruthMachine/ElectrumSVP/issues/44

## What the code shows

A few load-bearing facts, each checkable in the tree.

**Most of the release is one commit.** The range from v0.2.0 is four commits. One of them, "Release ElectrumSVP 0.3.0", touches 127 files and carries about 88 percent of the changed lines (10,355 added and 959 removed, against 988 and 527 in the next largest). No pull request was merged in the range (one contributor's changes were taken in by hand: "I've accepted the changes in your PR, with one small modification", issue #19). Nine third-party pull requests opened on 2026-11-16 (arm64 and universal macOS builds, coinbase checks and others) are open. Anyone can see the end state, but not the steps that led to it.

**The settlement rule is real, and the History tab does not follow it yet.** The article says: "The wallet now ensures that the required proof data is present before treating a transaction as settled and allocating its value to the wallet balance." In code, a Merkle-verified proof now gates the confirmed balance bucket and coinbase use (`wallet.py:961`). Default coin selection still spends unproven coins unless "confirmed only" is set (`wallet.py:923`), which the maintainer has said is intentional (issue #21). The History tab still marks a transaction final from the server-reported height alone, without checking the proof (`wallet.py:3033`). So a transaction can read as confirmed in the history while not being proof-verified.

**"Enhanced TLS verification" is an opt-in checkbox, off by default.** `SVServer._sslc` (`network.py:305-312`) builds a verifying context only when `verify_tls_certificates` is true. The default is false in both the config read (`network.py:309`) and the checkbox (`gui/qt/preferences.py:593-596`), and nothing sets it. With it false the context has no certificate or hostname check, the same default behaviour as v0.2.0. The maintainer announced this choice in advance in issue #21 (2026-10-31), citing self-signed and mismatched certificates across the server network and concerns about trust on first use. The README line "Support for verified TLS connections to compatible Electrum servers" (`README.rst:83`) describes the change accurately; the article's "Enhanced TLS Verification and Connection Security" heading and the README line "Improved TLS certificate verification and server connection security" (`README.rst:82`) do not say that the option is off by default.

**The "new networking protocol" builds on the Electrum JSON-RPC protocol.** The negotiated version range is still 1.4 to 1.4.2 (`version.py:4-5`). ElectrumR support is extra methods switched on when `server.features` reports a truthy `history_pages` extension (`network.py:826-848`).

**The proof format is the project's own JSON.** The verification code emits an object tagged `{"format": "BREAD", "version": 2, ...}` (`verification_utils.py:2009-2016`), with the Merkle branch carried as a `"merkle"` entry (`verification_utils.py:1949`). The functions are named `build_beef` (`verification_utils.py:1651`), but the output is this structure, not the BRC-62 binary BEEF format. That is by design: the release notes say the previous BEEF implementation was "Replaced ... with BREAD" (`RELEASE-NOTES:83`, the 0.1.0 entry), and the maintainer has explained why (issue #22, described above).

**Standards.** The wallet implements the BIP270 payment protocol inherited from ElectrumSV (`paymentrequest.py:65`) and no BRC standards (no BRC-100 wallet interface, no BRC-29 payment flow, no BSV-21 token handling); that is a scope choice, not a defect. The only "Paymail" reference is an identity-system enum value in the contacts module (`contacts.py:45`, `:50`). The animated QR carrier is a new text format with the literal prefix `ESVPQR1` (`qrtransport.py:36`), not an existing multipart-QR scheme.

**I could not find evidence for the 100,000 figure in the release.** A search of the source, tests and docs finds no benchmark, fixture wallet, timing log or large-wallet artefact. The largest-scale test is `test_subscribe_to_triples_batches_at_10000` (`tests/test_network.py:78`), which checks batch sizing for 10,001 subscriptions against stubs. (As an aside, that test asserts batch sizes `[10000, 1]` at `tests/test_network.py:94`, while the code's largest batch is 500 at `network.py:1781-1783`, so by my reading (I did not run the tests) the recorded sizes would be 500s and then 1, and the test as written would not pass.) The in-repository release notes say "tens of thousands of addresses and transactions" (`RELEASE-NOTES:42`). The 100,000 figure may be true; it cannot be checked from what was released.

**I could not find a way to reproduce the published build from the repository.** These build files are unchanged since v0.2.0. `scripts/make_appimage.sh` hard-codes an AppImage name from the upstream ElectrumSV 1.3.16 release (`ElectrumSV-1.3.16-x86_64.AppImage`, line 10), installs `contrib/requirements/requirements.txt` (unpinned, line 37) plus `bip38 ecdsa pycryptodomex pysocks pyzbar` (unpinned, line 40) with no `--require-hashes`, and copies `libssl.so.1.1` from the build host (line 108). The pinned `contrib/deterministic-build/*` files are older upstream copies (for example `bitcoinx==0.2.4`, `contrib/deterministic-build/linux-py3.9-requirements-electrumsv.txt:60`) that contradict the live requirement (`bitcoinX>=0.9.0`, `contrib/requirements/requirements.txt:4`), so they cannot be what the binaries were built from. I found no arm64 recipe under `scripts/` or `contrib/`, although an arm64 dmg is published, and `contrib/osx/make_osx` is unchanged. A universal Mach-O QR helper binary is committed to the tree next to its source (`contrib/osx/CalinsQRReader/CalinsQRReader-universal`), while the in-repository recipe builds the helper from source (`contrib/osx/make_osx:103-107`).

**Interoperability.** The wallet speaks Electrum JSON-RPC to Electrum-family servers and understands the ElectrumR `history_pages` and `get_history_count` extensions (`network.py:841-844`, `:3324`). It implements the BIP270 merchant payment protocol (`paymentrequest.py:65`), but no BRC wallet-to-wallet standard and no token handling. Its unsigned-transaction carrier and its proof JSON are project-specific, and its animated QR format is its own.

## What is genuinely good

Credit where it is earned, from reading the code:

- **The shipped headers file checks out.** It is an append-only extension of the v0.2.0 file; my own check of the file found correct genesis and linkage, no proof-of-work failures across all transitions, the difficulty rule holding (including the 2017 emergency window and the DAA), and the known block hashes and the hard-coded checkpoint matching (`resources/headersloaded/headers`, checkpoint in `networks_mainnet.py`).
- **Release artefacts are signed and checksummed.** Every artefact has a detached PGP signature from the same key as v0.2.0, `SHA256SUMS` is signed and verifies, and its four hashes match the digests GitHub publishes for the assets. The signing fingerprint is printed in the README and the release body.
- **The imported-address signing helper is sound.** It verifies each parent by hash and output index before touching anything, signs over the value and script from the verified parent with a fixed fork-id sighash, and refuses if a parent is missing (`imported_address_signing.py:77-143`).
- **Earlier reports were acted on.** The settlement rule and the coinbase gating answer the server-height concern raised in issue #21 (`wallet.py:961`, `:975-984`, `:1646-1658`, with tests at `tests/test_account.py:198-308`). The side request path now honours the configured proxy (`verification_utils.py:372`, `:434`), as promised in issue #21. The multisig password-change fix from issue #19 is in (`keystore.py:843-844`).
- **Real plumbing improvements.** Fetched transactions are now checked against the requested id in the sync path (`network.py:2626-2634`); a stored proof is tied to the currently selected chain; the unverified-proof scan rotates so a block of bad entries cannot starve the rest (`wallet_database/cache.py:39`, `:682-702`); several GUI bug fixes landed (action dispatch at `gui/qt/transaction_list.py:499-501`, a length check at `:598-600`); payment-request GET is now https-only with a timeout and a certifi bundle (`paymentrequest.py:432-435`); the import-time copy of headers into a path outside the chosen data directory was removed (it was at `main.py:52-85` in v0.2.0 and is gone in v0.3.0).
- **The privacy feature is honestly hedged.** The article says it is experimental and "should not be considered a complete privacy solution", and the in-app tooltip says it "does not guarantee anonymity" (`gui/qt/preferences.py:629-633`). That hedge is accurate.
- **The proof cache is no longer written during normal sync** (`wallet.py:3241-3269`, commented out), matching the article.

None of this is undone by the criticisms. It is why the criticisms are worth making.

## Questions for the maintainer

Each question is tied to a fact above. All of them concern an already-public default, a design choice, provenance, standards, or something users need to know now. Questions that would reveal an unfixed detail are held for Part 2. I would value direct answers.

### Standards and interoperability

1. You have explained in issue #22 why BREAD is its own format, and I am not asking you to justify that again. The export functions are still named `build_beef` (`verification_utils.py:1651`, `:2136`). Beyond BIP270 invoices (`paymentrequest.py:65`) and plain addresses, is any of these on the roadmap, or are they out of scope: an additional BRC-62 BEEF export, a BRC-100 wallet interface, a BRC-29 payment flow?
2. The animated QR carrier is a new format, `ESVPQR1|message_id|frame_number|total_frames|checksum|payload` (`qrtransport.py:11`, `:36`). Every frame repeats a 64-character checksum (`qrtransport.py:52-57`) and a 16-character id (`qrtransport.py:60-63`), and uses `|` and lower-case hex, which fall outside the QR alphanumeric set. Was an existing multipart-QR scheme that other wallets already read and write considered, and was the per-frame overhead a deliberate trade?
3. The receiver accepts numbered frames in any order (`qrtransport.py:349-361`), but a missed frame can only be recovered when the sender's loop shows it again, and the number of parts is checked only for being positive (`qrtransport.py:244`). Were erasure coding and a part limit considered?
4. The "new networking protocol" is Electrum JSON-RPC 1.4 to 1.4.2 (`version.py:4-5`) with two extra methods. Would "the existing protocol plus ElectrumR extensions" be the more accurate description?
5. ElectrumR support keys off a `history_pages` flag in `server.features` (`network.py:826-848`) that any server can set. Is there any way for the wallet to tell that a server really is ElectrumR?
6. An unsigned-transaction export embeds the account extended public key for each input and change output (`transaction.py:808-835`), as upstream ElectrumSV did (the inherited code is at `transaction.py:177-187`). Would a per-input fingerprint and path be enough for your signer, so exports reveal less?

### Privacy design

7. The decoy collector contacts `bananablocks.com` directly (`decoy_collector.py:462-464`) and does not use the configured proxy, even when Electrum sessions do (`network.py:314-320`). Exchange-rate lookups to the same host already bypass the proxy (`exchange_rate.py:205`, `:374`). Will both be routed through the proxy?
8. The collector sends `User-Agent: ElectrumSVP-Decoy-Collector/1.0` (`decoy_collector.py:13`), which tells the explorer the privacy option is on. Was that intended?
9. Neither the article, the README nor the setting's tooltip (`gui/qt/preferences.py:629-633`) names the explorer the feature contacts. Would you name it in the setting's text?
10. Decoy candidates are accepted from the explorer after shape checks only, with no proof against the wallet's own headers (`decoy_collector.py:251-436`). Could cover candidates come from data the wallet can check against its own headers, and not from an outside service?
11. Would you consider hiding or disabling the decoy option until it does what it sets out to do?

### TLS and trust

12. In issue #21 you explained why verification is off by default. The release already ships certificate files for its default hosts (`gui/qt/pemcerts/`), used today only by the sweep path. Would pinning exactly those shipped certificates in the main connection, which needs no first-use trust, meet the concerns you described?
13. Would you publish which server behaviours the default configuration is designed to withstand (for example false history, withheld proofs, false heights), so users can weigh the TLS default against them and others can test against a stated list?
14. The certificates shipped for the ElectrumR hosts are self-signed with subject `CN=electrumr` and no SAN (`gui/qt/pemcerts/sv.electrumr.sv.pem`, `sv2.electrumr.sv.pem`, `sv2.satoshi.io.pem`, `sv3.satoshi.io.pem`). The checkbox tooltip itself says "Self-signed certificates will not be accepted" (`gui/qt/preferences.py:600-605`), and you wrote in pull request #14 that `sv2.satoshi.io` "currently presents a self-signed certificate for CN=electrumr". If verification is turned on, do the ElectrumR servers still connect? (Not established by reading: I did not connect to any live host. The answer decides whether the new option and the new servers can be used together.)
15. The verification and proof side path uses an unverified context unconditionally (`verification_utils.py:494`), ignores the verification setting and the chosen server, and queries seven hosts at once (`verification_utils.py:31-43`). Will it honour the user's server choice, one-server mode and the verification option?
16. You described the sweep path as using "certificate-based trust with bundled PEM certificates for its trusted servers" (issue #21). The code loads the host's certificate file and then switches the hostname check off while the public roots stay trusted (`gui/qt/sweep_helper.py:123-141`), as issue #15 pointed out. Would you trust only the pinned certificate for those hosts, so the pin narrows trust?

### Proof handling

17. You said in issue #21 that spending unconfirmed outputs is intentional, so I am not asking about spending. The History tab still shows a transaction as confirmed from the server-reported height alone (`wallet.py:3033`). Should History say "unverified" until the proof is stored?
18. Stored and preloaded headers are loaded without a proof-of-work recheck (`headers_storage.py:45`, `connect_many` with its default `check_work=False`). Would you recheck work when loading a persisted file, at least above the last checkpoint?

### Signing and watch-only

19. A watch-only (imported-address) account shows an active Sign button that opens an unmasked box asking for WIF keys, on any machine (`gui/qt/transaction_dialog.py:453-462`, `gui/qt/main_window.py:1791-1873`). Would you warn, or disable Sign, when the wallet is online, so the separation the watch-only workflow exists for is kept?
20. The watch-only page stores no derivation path for an imported extended key (`gui/qt/account_wizard.py:742-762`), and the keys view then shows the default `m/44'/0'/0'` (`keystore.py:431`, `gui/qt/keys_view.py:94-131`). Could the page ask for the real path and fingerprint?

### Release engineering

21. The tag and all four commits are unsigned. Will you sign tags, given the release already signs the artefacts?
22. Most of the release is one 127-file commit with no merged pull requests. Is there a way for others to look at changes before a release?
23. The build scripts (unchanged since v0.2.0) install unpinned dependencies with no hash checking (`scripts/make_appimage.sh:37`, `:40`), the deterministic-build pins contradict the live requirements, and `pyproject.toml` still carries the upstream project's name and author and points `license` at `LICENSE` while the file is `LICENCE` (`pyproject.toml:23-32`). Can the published binaries be tied to the tagged source, and if so how?
24. I found no arm64 build recipe in the tree, yet an arm64 dmg is shipped and signed (`ElectrumSVP-0.3.0-macOS-arm64.dmg`). What produced it?
25. A universal Mach-O QR helper binary is committed next to its source (`contrib/osx/CalinsQRReader/CalinsQRReader-universal`), while the in-repository recipe builds the helper from source (`contrib/osx/make_osx:103-107`). Which one do the shipped dmgs run, and can the committed binary be rebuilt from source?
26. The article lists "Additional compatibility fixes for Linux distributions, including Arch-based systems". I found no source change aimed at Linux packaging, and `scripts/make_appimage.sh` is unchanged since v0.2.0. Where does that work live?

### Governance and process

27. Would you turn on GitHub private vulnerability reporting (currently off) or publish a security contact?
28. Every push in the repository's activity log is from one account, and no pull request has been merged. Does anyone else look at changes before a release, and would you welcome that?
29. The signing key is on the release page, in your article and in another repository (issue #4), but not in `pubkeys/`, which holds only the two upstream developer keys (`pubkeys/kyuupichan.asc`, `pubkeys/rt121212121.asc`). Would you also commit it, so it can be checked against history?

### Testing and claims

30. The in-repository notes say "tens of thousands of addresses and transactions" (`RELEASE-NOTES:42`) and the article says "approximately 100,000 transactions". Which wallet, server, sync time and memory figure is the measurement behind each, and can a benchmark, fixture wallet or log be published?
31. The largest-scale test uses stubs for 10,001 subscriptions (`tests/test_network.py:78`) and asserts batch sizes `[10000, 1]` (`tests/test_network.py:94`), while the largest batch in the code is 500 (`network.py:1781-1783`). As I read it, that test cannot pass against the shipped code. Do the new tests pass in your environment?
32. The settled-balance and coinbase rules have tests (`tests/test_account.py:198-308`). I found no tests for most of the new surface (QR transport, the watch-only page, the TLS context). Is test coverage for the new surface planned?

---

