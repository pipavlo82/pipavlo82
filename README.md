# Pavlo Tvardovskyi

**[ERC-8404](https://eips.ethereum.org/EIPS/eip-8404) author · [ERC-8373](https://eips.ethereum.org/EIPS/eip-8373) co-author · [ReceiptOS](https://re4ctor.com/) creator**

I build tools that let people check an AI agent’s work. A receipt may carry a valid signature and still leave two questions open. Can someone else reproduce the result? Did the agent have permission to act at that moment?

## Ethereum standards

- **[ERC-8404 · Recomputable Verification Receipts](https://eips.ethereum.org/EIPS/eip-8404) — Author, Draft.** I designed the six-field RVR format so another verifier can identify the claim, evidence, rules and result. [Reference implementation and tests](https://github.com/pipavlo82/recomputable-verification-receipts)
- **[ERC-8373 · Post-Quantum Anchored Key-Binding](https://eips.ethereum.org/EIPS/eip-8373) — Co-author, Draft.** We specify how to bind a classical key to a post-quantum key and check when that binding was anchored.
- **[ERC-8309 companion specification](https://github.com/damonzwicker/erc8309-companion-drafts/blob/f5f36778e7cbf6c26fd61a7d66b70b9108447746/8309-vantage-authority-companion-v0.3.9.md#L17) — Co-author.** My work on *Vantage-Authority Resolution Profiles* covered how verifiers identify the exact bytes they evaluated.
- **[Agent-Service Consultation Flow](https://ethereum-magicians.org/t/28833/1) — Author of [Step 5](https://ethereum-magicians.org/t/28833/4).** The ReceiptOS step asks whether verified evidence is eligible for the decision at hand.

<details>
<summary><strong>Research using ERC-8404 and ReceiptOS</strong></summary>

These are separate experiments and collaborations.

- [ERC-8378 and ERC-8183](https://github.com/pipavlo82/recomputable-verification-receipts/pull/10) · I drafted a settlement adapter that requires the designated verifier to sign before payment can proceed.
- [ERC-8281](https://github.com/pipavlo82/recomputable-verification-receipts/pull/12) · I replayed an observation commitment from a fixed Base Sepolia block and checked the receipt against it.
- [ERC-8523](https://github.com/pipavlo82/recomputable-verification-receipts/pull/13) · I proposed a way to record which policy, statements and point in time informed a completeness decision.
- [BeTrueCore × ReceiptOS](https://github.com/Dede-Qorqud/BeTrueCore/blob/1f2e557487bb226022d9c5c7f11c40331d9cee4c/WHITEPAPER.md#L341) · I helped define how ReceiptOS supplies evidence references while BeTrueCore handles scoring.

</details>

## Tools and research

| Project | What you can check |
| --- | --- |
| [ReceiptOS Verify](https://github.com/pipavlo82/receiptos-verify) | Can a second reader reproduce a receipt’s result from the supplied evidence? |
| [Transformation-Stable Evidence Interoperability](https://github.com/pipavlo82/crystal-receipt/blob/main/docs/TRANSFORMATION_STABLE_EVIDENCE_INTEROPERABILITY_V0.md) (TSEI) | Which properties survive a change in data format? |
| [Protected Relation Fixtures](https://github.com/pipavlo82/protected-relation-fixtures) (PRF) | Do the tests catch a changed relationship when each field still looks valid? |
| [Trustless Guardian](https://github.com/pipavlo82/trustless-guardian) | What does an execution history establish about an agent’s actions? [Recorded experiments](https://re4ctor.com/guardian/history) |
| [Gas per Secure Bit](https://github.com/pipavlo82/gas-per-secure-bit) | How do proposed post-quantum signature schemes compare under stated benchmark assumptions? |

**Papers** · [ReceiptOS v0.8](https://doi.org/10.5281/zenodo.21895219) · [TSEI v0](https://doi.org/10.5281/zenodo.22119516)

**My Ethereum Magicians posts** · [Portable execution proofs](https://ethereum-magicians.org/t/28900/1) · [Comparing post-quantum benchmarks](https://ethereum-magicians.org/t/27408/1) · [Domain separation for hybrid signatures](https://ethereum-magicians.org/t/27451/1)

## Reviews you can rerun

My [EIP-8051 ML-DSA review](https://github.com/pipavlo82/eip-8051-independent-review/releases/tag/v1.0.0) covers 400 valid and 76 invalid inputs. OpenSSL and dilithium-py agreed on all 460 full-length cases. The 16 length errors raise a separate EVM question. Should a client return a zero word or signal a failed call?

<details>
<summary><strong>More Ethereum reviews and post-quantum experiments</strong></summary>

- [ERC-8528](https://github.com/pipavlo82/erc8373-independent-review/tree/main/erc8528-editorial-support-20261212) · Can a state transition supply its own authorization?
- [ERC-8547](https://github.com/pipavlo82/erc8373-independent-review/tree/main/erc8547-independent-conformance-20261206) · Post-quantum agent attestations.
- [ERC-8553 × ERC-8373](https://github.com/pipavlo82/erc8373-independent-review/tree/main/erc8553-erc8373-cross-standard-review-20261212) · One-time keys and recovery across the two proposals.
- [ERC-8004](https://ethereum-magicians.org/t/25098/531) · Replaying a settlement decision when the same authorization arrives with a different receipt ID.
- [ERC-8510 discussion](https://ethereum-magicians.org/t/30464/35) · Inference receipts and [verification across implementations](https://github.com/pipavlo82/recomputable-verification-receipts/pull/18).
- [DEILS](https://github.com/pipavlo82/deils-v1-independent-replay) · Reproducing a signed commitment check with two authorized examples.
- [EIP-8052](https://ethereum-magicians.org/t/25860/7) and [EIP-8288](https://ethereum-magicians.org/t/28723/8) · Discussions on Falcon verification and post-quantum transaction frames.
- [pq-orbit and leanXMSS](https://ethereum-magicians.org/t/30718/11) · What verification vectors establish and what remains a signer responsibility.

</details>

## Trustless AI

I contribute to the [Trustless AI](https://trustless-ai.eth.limo/press/index.html) working group. My work includes the [Semantic ABI model](https://github.com/trustless-ai/semantic-abi/pull/1), [permission checks in Recompute Kit](https://github.com/trustless-ai/recompute-kit/pull/47) and an [ERC-8004 test harness](https://github.com/trustless-ai/verifiable-execution-claim-authorization/pull/10).

<details>
<summary><strong>More contributions to shared tools</strong></summary>

- [CCIP Router](https://github.com/trustless-ai/ccip-router/pull/6) · Profile A observation gateway.
- [Agent SDK](https://github.com/trustless-ai/agent-sdk/pull/23) · ERC-8275 test vectors and [ERC-8312 transaction receipts](https://github.com/trustless-ai/agent-sdk/pull/24).
- [Recompute Lens](https://github.com/trustless-ai/recompute-lens/pull/2) · Browser checks for agent actions and anchor proofs.
- [Cross-Reference Console](https://github.com/trustless-ai/cross-reference-console/pull/2) · ReceiptOS recomputation.

</details>

---

**Working on an SDK or verifier?** I’m available for independent release checks and reproducible test suites. A version, a redacted example and the expected result are enough to start a conversation.

[RE4CTOR](https://re4ctor.com/) · [Ethereum Magicians](https://ethereum-magicians.org/u/pipavlo82/activity)
