# Evidence baseline — 2026-12-03

This note carries forward the public-source feasibility review. The references are pinned upstream source or official standards. No build, live-chain inspection, or active deployment verification was carried out for this baseline.

## What the sources establish

| Layer | Source evidence | Design implication |
| --- | --- | --- |
| Account authorization | [`check_authority`](https://github.com/koinos/koinos-chain/blob/0ae99eced8b585c4145424e9c2a28f667796cc66/src/koinos/chain/system_calls.cpp#L1463-L1519) can invoke a contract's `authorize` entry point instead of default secp256k1 recovery. The contract-call, transaction-application and contract-upload hooks are independent. | A PQ verifier in an authorization contract is a candidate, not an already demonstrated capability. Every relevant authorization path needs coverage. |
| Wire format | [The protocol](https://github.com/koinos/koinos-proto/blob/f6dd64e7aff3c37fc155ef35003e0c180f3c6ccc/koinos/protocol/protocol.proto#L77-L82) represents transaction signatures as bytes. The [native ECDSA recovery function](https://github.com/koinos/koinos-chain/blob/0ae99eced8b585c4145424e9c2a28f667796cc66/src/koinos/chain/system_calls.cpp#L1197-L1217) expects 65 bytes. | A larger witness is not ruled out by the field type; admission, mixed signers, SDK parsing and resource limits still need verification. |
| PQ candidate | [NIST FIPS 204, Table 2](https://nvlpubs.nist.gov/nistpubs/fips/NIST.FIPS.204.pdf) specifies a 2,420-byte signature and a 1,312-byte public key for ML-DSA-44. [SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final) is a distinct standardized signature family. | Use ML-DSA as the first benchmark candidate, not a final parameter or scheme decision. These figures are component sizes, not full transaction sizes or verification costs. |
| Consensus | [PoB](https://github.com/koinos/koinos-contracts-as/blob/4fc33bbe0520a77a89619da1e9e6efe98e7c423c/contracts/pob/assembly/Pob.ts#L170-L212) verifies a VRF with a registered producer key. The [native VRF primitive](https://github.com/koinos/koinos-chain/blob/0ae99eced8b585c4145424e9c2a28f667796cc66/src/koinos/chain/system_calls.cpp#L1286-L1305) accepts secp256k1; the [producer](https://github.com/koinos/koinos-block-producer/blob/8896d7aabbe9e0d154a5f7860920e95d17fd8cb4/src/koinos/block_production/pob_producer.cpp#L79-L94) also creates a compact block signature. | Account migration leaves consensus dependencies. A PQ signing scheme alone does not implement verifiable randomness. |
| Governance | [System-call redirection](https://github.com/koinos/koinos-chain/blob/0ae99eced8b585c4145424e9c2a28f667796cc66/src/koinos/chain/system_calls.cpp#L719-L755) has a system-authority path and restrictions. | Contract upgrades can help with staging; they do not install native code in node binaries. Activation requirements must be assessed after selecting a design. |

## Questions for M0

- Can one PQ-authorized account submit, pay for, and execute a transaction without a legacy-only authorization branch? Inventory payer, payee, called contracts, and administrative or recovery routes.
- How will enrollment bind a PQ key to an existing account before the classical key is no longer trustworthy? If a hybrid is considered, how will the policy require the PQ component instead of accepting either signature alone?
- Which maintained verifier can be built deterministically for the relevant WASM runtime? What would justify a native alternative? Specify the versioned format and signed-message boundaries before implementation.
- What measures and pass/fail gates distinguish a useful prototype from an uneconomic one: verification cost, worst-case resource use, serialized bytes, Mana, and compatibility with existing wallets and SDKs?
- Which producer, VRF, transport, and governance surfaces remain out of scope for the account pilot but on the critical path to a network-level claim?

First decision: choose whether to authorize an isolated account pilot, defer pending evidence, or investigate a native path. Do not announce a migration date or production readiness from a design review.
