# M0 decision memo — Sparán account authorization

Sparán provides an ML-DSA-44 account contract and a signing client for the first isolated Koinos pilot. Its protection depends on a registered key, all three account authority overrides, and the authority rules of the contracts the account uses. M0 reviewed public source and release metadata and checked repository artifact identity. Runtime behavior, release binaries, and live deployment remain unverified by M0. Producer block signing and Proof-of-Burn randomness are outside this review.

## Reviewed revisions

| Component | Pin and evidence |
| --- | --- |
| Account contract, CLI, handover | `koinos-pq` at `6c1ed16ff4392813864dcc02164751107a23bc39`. [Source][account], [handover][handover] |
| Sparán wallet | `v0.19.0` resolves to `ea8dfb242d06caacf062ac1b28c6d07a9ef7d7b8`. The release lists an Android APK, extension ZIP, unsigned iOS ZIP and checksums from CI run `46052709081`. [Release][wallet-release], [source][wallet-source], [CI run][release-ci] |
| Signing core | The wallet lockfile pins `koinos-pq-core` at `c753ac4097de42eb8da60c2956377f8cbb797f22`, Koilib 9.4.1, Kondor JS 1.3.0 and Noble Post-Quantum 0.7.1 for ML-DSA. [Lockfile][wallet-lockfile], [core source][core], [signing code][contexts] |
| Chain and contract SDK | Stock chain `v1.5.2` at `0ae99eced8b585c4145424e9c2a28f667796cc66`, protocol schema at `f6dd64e7aff3c37fc155ef35003e0c180f3c6ccc`, and AssemblyScript SDK `v1.5.1` at `d4f8d15cee5a9b35910c74a9e1233a6b873320e0`. [Chain][chain], [wire schema][wire], [SDK][sdk] |
| Native prototype | Author's Koinos Chain fork at `eb5b3406a71adddb6446db0213288754574f91e4`. [Fork commit][native-fork] |

The contract build links a verify-only WebAssembly MVP module from the PQ-Crystals reference C code into the AssemblyScript account contract. M0 compared Git blob IDs for all 22 overlapping vendored files against PQ-Crystals `d35ba3fe5449bee3e6d43e1f296c3ca818bd36be` and found them identical. The local C wrapper checks signature and key lengths and limits context length before calling the verifier. M0 also hashed the bytes embedded in the pinned core's source and distributed JavaScript as data. Both match the account repository's 62,266-byte `dist/pqwallet.wasm` blob and recorded SHA-256 `8b1175cd70c58a015e6f2acee794bf30f5cefa584b25e5963742e9c5e5b3861a`. These checks establish repository artifact identity. Reproducible compilation and verifier correctness require separate evidence. [FIPS 204][nist], [reference revision][reference], [vendoring record][provenance], [wrapper][wrapper], [WASM build][wasm-build], [contract build][contract-build], [checksums][checksums], [core embed][core-embed]

## Authorization paths

Once the 1,312-byte public key is registered, `Pqwallet` looks for a valid raw 2,420-byte ML-DSA-44 signature in the ordinary transaction signature list. It verifies FIPS 204 pure mode over the 34-byte transaction ID with context `koinos/pqwallet/1`. The chain validates the header hash, chain ID, operation Merkle root and nonce. The header includes payer, payee and `rc_limit`. The signature list itself sits outside the signed ID. The contract stores the PQ key at the existing account address and reads only the ID and signatures during authorization. [Protocol schema][wire], [chain validation][apply], [account rule][pq-rule]

| Path | Source finding | Requirement for the pilot |
| --- | --- | --- |
| Transaction application | The chain checks the payer and a distinct payee whose nonce it uses. Each check selects the account's own metadata override. | PQ is required for the enrolled account in either role. A separate classical sponsor may authorize its own role. [Application][apply], [authority dispatch][hook] |
| Contract calls and delegated spending | For callers using `check_authority`, the PQ rule applies to direct operations. A nonempty nested caller other than the account itself must also be on the allow-list. The grant is keyed by caller address and carries no entry-point or amount restriction. The token can separately consume a prior allowance. | Exercise direct and nested paths. Inventory the immediate caller, code that can change at its address, existing allowances and the callee's own authorization rules. [Account rule][pq-rule], [SDK dispatch][sdk], [KOIN token example][token-authority] |
| Upload and upgrade | The chain checks the target's **current** upload authority before replacing bytecode and writing the three flags from the new operation. The CLI's staged setup can leave upload authority classical until the final lock, which uses both signatures. | Require all three flags after enrollment and verify them, the registered key and code hash after upgrades. A current PQ-authorized upload can change the future policy. Check each separately governed contract's actual owner and upgrade authority. [Upload path][upload], [CLI lock][lock], [delegated upload example][delegate] |
| Enrollment and rotation | The code uses legacy recovery while the stored key is absent or has an unexpected length. A direct `set_public_key` requires the current authority plus proof that the new key signed the account's 25-byte address under `koinos/pqwallet/1/pop`. The wallet's fresh activation puts upload with all three flags and registration in one bootstrap-signed transaction. The CLI can perform them in separate transactions. | Bootstrap assumes the secp256k1 key is still trustworthy. Treat key and flags together as the postcondition. Verify rollback of contract and key state on failure, plus PQ-only rotation with proof from the new key. Check that upgrade state handling preserves the key and closes the bootstrap route. [Account rule][pq-rule], [key entry point][pq-admin], [wallet activation][core-activation], [operation commit][operation-state], [CLI deploy][deploy], [CLI rotate][rotate] |
| Recovery and administrative authority | The contract's only key change requires the current signing authority. Seed or mnemonic restore recovers signing ability if it matches the registered key. The CLI saves the pending seed and signed rotation before submission and retains earlier seeds while reconciling nonce and key. Allow-list changes require a direct operation and current authority. Chain system authority has its own check. | Recover the latest key with the original account address after rotation and reconcile interruptions against confirmed state. Require PQ for allow-list and owner operations after enrollment. Treat loss of the current seed after full enrollment as lockout. [Administrative entry points][pq-admin], [wallet derivation][core-keys], [rotation record][rotation-state], [system authority][system-auth], [system operations][system-ops] |

**Review gap inferred from source.** Fresh wallet activation constructs an upload with all three flags and hash-checks its bundled module. The final activation check and account discovery read `get_info` and the registered public key. Those reads leave code hash and flags unchecked, which matters when resuming an older CLI install or restoring an account after an upgrade. For a pilot, verify metadata from the isolated node before exercising the account. Before broader use, make this a wallet-side postcondition, including resume and restore. The fixture should use an ordinary, non-system account. [Core activation][core-activation], [wallet discovery][wallet-restore], [system operations][system-ops]

## Wallet and SDK compatibility

- The web and extension clients use the same signing core. The extension exposes `window.kondor` and the wallet also maps Koinos WalletConnect methods. Its approval path checks the intended chain, rebuilds and checks the transaction ID, preserves co-signatures, and refuses raw-hash signing and dapp operations on its own account contracts. Mainnet and Harbinger have pinned chain IDs. A custom devnet relies on its configured RPC and rejects the known public chain IDs. Use the CLI for the rotation and upgrade cases. A rotated seed can imply a different derived bootstrap address, so test restoring with the original address as well as importing the seed. [Wallet platforms][wallet-platforms], [approval planning][approval], [approval execution][approval-sign], [core signer][core-signing], [chain-ID checks][core-chain-id], [WalletConnect handler][walletconnect], [manual account import][wallet-add]
- Compatibility depends on two conditions. Client and transport code must preserve opaque signature entries, including base64url JSON and protobuf bytes. Dapps that spend or administer on the user's behalf must honor the account hook or a previously authorized allowance. A consumer that recovers secp256k1 keys rejects the PQ format, including recovery-based sign-in. PQ message signatures use a separate context and require verification against the registered public key. Where default secp256k1 authority also runs, the matching classical entries must precede the large PQ entry because stock recovery requires 65 bytes. [Schema][wire], [stock dispatch][hook], [recovery thunk][legacy-recovery], [message format][contexts], [token authority][token-authority]
- The 16 KiB contract buffer caps the **encoded full signature list** and the arguments to the authority hook. Seven PQ signatures alone exceed it. Six can fit with limited room for other entries. Large authority data can also fail, and the SDK passes the calling contract's arguments by default. Per-call verification and parsing can repeat within one transaction. The author reported a KoinDX swap-path incompatibility on 28 November 2026 involving its secp256k1 recovery and 1 KiB buffer. The public V2 helper reviewed here selects a caller or payer/payee. The source-to-deployment mapping for the reported swap path remains unverified. [Contract resource notes][limits], [SDK][sdk], [author's KoinDX report][koindx-report], [public V2 helper][koindx-v2]

## Author-reported results

| Evidence reported by the author | Recorded result |
| --- | --- |
| Harbinger KOIN transfer with one PQ witness, 17 October 2026 | 2,668 serialized bytes, 6,110,092 compute ticks and about 39.5 million RC (0.395 KOIN of Mana). The payer and token authority checks each verified the signature. The later estimate of 2.3–2.8 million ticks per WASM authority check was derived from receipts and includes overhead. [Testing record][testing], [receipt-based estimate][wasm-estimate] |
| Mainnet demonstration, 18 October 2026 | Browser-wallet upload and registration reportedly used 4,488,437,429 and 290,236,322 RC (44.88 and 2.90 KOIN of Mana). The author reports a 1 KOIN transfer with one 2,420-byte PQ witness in block 40,318,335, transaction `0x12206b839a6fa5c9ac9a0a90ba4fc7a2cd3fb2786bc4927f3d59ab448a45d3726244`. Reported use was 316,332,332 RC (3.16 KOIN of Mana), 6,071,053 ticks and 2,668 serialized bytes. This observation predates wallet v0.19.0. [Handover][handover], [wallet's demonstration record][mainnet] |
| Synthetic size comparison and offline tests | The author reports 312, 2,668 and 3,981 protobuf bytes for the same one-operation transfer with classical, stored-key WASM and inline-key native signatures respectively. Test records report agreement on 15 ACVP cases (12 expected rejects), Noble cross-checks, verifier robustness checks on both modules, and 10 mock-VM contract tests. [Size comparison][size], [reported test coverage][test-record] |

The public external review examined the v0.18.3 wallet, core and account source. The v0.19.0 notes record fixes and remaining device checks. The author-reported receipts establish what the author observed. Independent reproduction, a live deployment check and an audit of the exact pilot stack remain outstanding. [External review][public-review], [v0.19.0 review notes][wallet-review]

## Native verifier workstream

The fork adds an inline 3,733-byte entry containing a tag, the public key and signature. It uses context `koinos/tx/1` and derives the signer's address from the PQ key. Its author reports 527,828 ticks, 3,979 bytes and 547,723 RC for a native transfer on a private devnet versus 409,273 ticks, 310 bytes and 411,193 RC for the classical control. The author also reports 183 µs for reference C verification versus 70 µs for classical recovery on a Ryzen 7 7730U. The native tick charge is an explicit meter setting, so the receipt values and host timings measure different things. [Fork format][native-format], [devnet log][native-log], [host benchmark][size]

At the pinned fork revision the new branch is in the existing genesis `check_authority` thunk. Given a valid native entry, stock and prototype nodes can disagree on block validity. The author's 27 November correction calls for preserving the genesis thunk, shipping a dormant new thunk with its own protocol ID, and coordinating node upgrades and a governance switch at the same block. The published devnet log covers the in-place prototype. Repeating the devnet comparison across the dormant and active states remains a separate prerequisite. [Prototype code][native-code], [activation correction][native-plan], [stock system authority][system-ops]

## Independent validation plan for a later isolated pilot

1. **Fix the environment.** Use a fresh isolated SHA2-256 devnet with one disposable PQ account, one classical control or sponsor, test balances and a second stock node for block replay. Use chain v1.5.2 with Fizzy `b9bf7feaa8009a3d4f4bdd49245a5cd55d122055`, mempool v1.5.0, JSON-RPC v1.2.0 and block store v1.1.0. Exercise the pinned CLI and v0.19.0 extension with a local dapp over JSON-RPC and the stock AMQP stack. Record image digests, descriptors, VM toolchain, browser version, hardware and resource schedule before measuring. [Fizzy pin][vm-pin], [mempool][mempool], [JSON-RPC][rpc], [block store][blocks], [reference compose versions][compose]
2. **Verify the primitive and the packaged module.** Obtain NIST ACVP-Server `975de31eb83d87039ec88934fdc47d8c312b892d` (v1.1.0.43) directly. Compare `prompt.json` with `expectedResults.json` for ML-DSA-44 pure external `sigVer` group 1 on the standalone verifier and exact merged binary. All 15 decisions must match. Cross-check Noble-generated fixture signatures in the transaction and proof-of-possession contexts. Record the input vector hashes, rebuild/compare artifact hashes, and check VM imports and memory boundaries. [Official vectors][acvp], [NIST release][acvp-release], [artifact check][checksums]
3. **Verify authorization and recovery end to end.** Check atomic enrollment, direct spending, sponsored payee, proof of possession, rotation, same-policy re-upload and delegated administration. Test the nested path before grant, after grant and after revocation. Exercise legacy-only, wrong-key, wrong-context, malformed, missing, stale and wrong-chain cases. Restore an interrupted rotation from a disposable backup. Save outcome, receipt and state evidence from the CLI, dapp, RPC, admission and replay. Record nonce and RC effects separately for reverted operations.
4. **Compare resource usage.** Use the same one-operation KOIN transfer, funding state, workload and resource schedule for classical and WASM. Measure protobuf and JSON sizes, peak WASM pages and node memory, cold/warm median and p95 verification and admission latency, authority check count, compute ticks, disk/network usage, charged RC and pending `rc_limit` reservations. Measure enrollment and re-upload separately. Check co-signers, nested calls, encoded buffer limits and admission of the same transaction ID with different witness lists. A separately approved native comparison can use the same workload. [Known witness-list and compatibility limits][capabilities]
5. **Apply the pilot gates.** Require valid cases to reach local finality with matching receipts and state on both nodes. Require consistent rejection with no unauthorized state changes. Set the supported size below the smallest client, transport and VM ceiling to ensure end-to-end admission. Fit worst-case supported verification and memory use within the block-processing and memory budgets of the slower test node. Keep enough Mana for the next intended transaction while one is pending. Set numerical margins from the measured limits and pilot workload.

## Recommendation

**Reuse Sparán for a separately authorized WASM pilot.** The existing contract and wallet cover the core account workflow, and the stock chain exposes the required hooks. Make verified authority metadata, recovery of the current key and repeatable admission on stock nodes the decision gates. Defer native integration to its coordinated-activation workstream. A migration decision needs the pilot evidence, wallet-side metadata checks and independent review of the exact contract, signer and authority dependencies.

[account]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/tree/6c1ed16ff4392813864dcc02164751107a23bc39
[handover]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/HANDOVER.md
[wallet-release]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-wallet/releases/tag/v0.19.0
[wallet-source]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-wallet/tree/ea8dfb242d06caacf062ac1b28c6d07a9ef7d7b8
[wallet-lockfile]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-wallet/blob/ea8dfb242d06caacf062ac1b28c6d07a9ef7d7b8/package-lock.json
[core]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-core/tree/c753ac4097de42eb8da60c2956377f8cbb797f22
[chain]: https://github.com/koinos/koinos-chain/commit/0ae99eced8b585c4145424e9c2a28f667796cc66
[wire]: https://github.com/koinos/koinos-proto/blob/f6dd64e7aff3c37fc155ef35003e0c180f3c6ccc/koinos/protocol/protocol.proto#L68-L82
[sdk]: https://github.com/koinos/koinos-sdk-as/blob/d4f8d15cee5a9b35910c74a9e1233a6b873320e0/assembly/systemCalls.ts#L870-L916
[native-fork]: https://github.com/Justyoureverydaynormalguybob/koinos-chain/commit/eb5b3406a71adddb6446db0213288754574f91e4
[nist]: https://csrc.nist.gov/pubs/fips/204/final
[reference]: https://github.com/pq-crystals/dilithium/tree/d35ba3fe5449bee3e6d43e1f296c3ca818bd36be/ref
[provenance]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/dilithium/PROVENANCE.md
[wasm-build]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/wasm/build.sh#L1-L18
[wrapper]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/dilithium/mldsa44_wasm.c#L7-L15
[contract-build]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/contract/scripts/build.sh#L50-L69
[checksums]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/dist/SHA256SUMS
[core-embed]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-core/blob/c753ac4097de42eb8da60c2956377f8cbb797f22/dist/contract-data.js
[release-ci]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-wallet/actions/runs/46052709081
[apply]: https://github.com/koinos/koinos-chain/blob/0ae99eced8b585c4145424e9c2a28f667796cc66/src/koinos/chain/system_calls.cpp#L405-L492
[operation-state]: https://github.com/koinos/koinos-chain/blob/0ae99eced8b585c4145424e9c2a28f667796cc66/src/koinos/chain/system_calls.cpp#L510-L555
[hook]: https://github.com/koinos/koinos-chain/blob/0ae99eced8b585c4145424e9c2a28f667796cc66/src/koinos/chain/system_calls.cpp#L1463-L1524
[legacy-recovery]: https://github.com/koinos/koinos-chain/blob/0ae99eced8b585c4145424e9c2a28f667796cc66/src/koinos/chain/system_calls.cpp#L1197-L1219
[upload]: https://github.com/koinos/koinos-chain/blob/0ae99eced8b585c4145424e9c2a28f667796cc66/src/koinos/chain/system_calls.cpp#L659-L692
[system-auth]: https://github.com/koinos/koinos-chain/blob/0ae99eced8b585c4145424e9c2a28f667796cc66/src/koinos/chain/system_calls.cpp#L959-L981
[system-ops]: https://github.com/koinos/koinos-chain/blob/0ae99eced8b585c4145424e9c2a28f667796cc66/src/koinos/chain/system_calls.cpp#L719-L796
[pq-rule]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/contract/assembly/Pqwallet.ts#L78-L166
[pq-admin]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/contract/assembly/Pqwallet.ts#L168-L227
[core-activation]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-core/blob/c753ac4097de42eb8da60c2956377f8cbb797f22/src/setup.ts#L141-L235
[deploy]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/cli/deploy.mjs
[lock]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/cli/lock.mjs#L1-L46
[rotate]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/cli/register.mjs#L95-L153
[rotation-state]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/cli/rotation.mjs#L1-L20
[core-keys]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-core/blob/c753ac4097de42eb8da60c2956377f8cbb797f22/src/keys.ts#L45-L126
[core-signing]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-core/blob/c753ac4097de42eb8da60c2956377f8cbb797f22/src/signer.ts#L50-L129
[contexts]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-core/blob/c753ac4097de42eb8da60c2956377f8cbb797f22/src/sign.ts#L22-L86
[core-chain-id]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-core/blob/c753ac4097de42eb8da60c2956377f8cbb797f22/src/chain.ts#L204-L220
[approval]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-wallet/blob/ea8dfb242d06caacf062ac1b28c6d07a9ef7d7b8/src/core/approval.ts#L188-L233
[approval-sign]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-wallet/blob/ea8dfb242d06caacf062ac1b28c6d07a9ef7d7b8/src/core/approval.ts#L269-L310
[wallet-restore]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-wallet/blob/ea8dfb242d06caacf062ac1b28c6d07a9ef7d7b8/src/core/accounts.ts#L91-L148
[wallet-add]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-wallet/blob/ea8dfb242d06caacf062ac1b28c6d07a9ef7d7b8/src/ui/app.ts#L2389-L2407
[walletconnect]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-wallet/blob/ea8dfb242d06caacf062ac1b28c6d07a9ef7d7b8/src/core/walletconnect.ts#L25-L89
[wallet-platforms]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-wallet/blob/ea8dfb242d06caacf062ac1b28c6d07a9ef7d7b8/README.md#L135-L155
[token-authority]: https://github.com/koinos/koinos-contracts-as/blob/4fc33bbe0520a77a89619da1e9e6efe98e7c423c/contracts/koin/assembly/Koin.ts#L334-L376
[delegate]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/cli/upload-for.mjs#L1-L12
[limits]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/docs/SPEC.md#L77-L110
[capabilities]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/docs/SECURITY.md#L44-L55
[koindx-report]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/commit/6c1ed16ff4392813864dcc02164751107a23bc39
[koindx-v2]: https://github.com/koindx/v2-periphery/blob/37471a763a5eef8a5aa8b2dcb61c88abb88db15d/assembly/libraries/Lib.ts#L14-L28
[mainnet]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-wallet/blob/ea8dfb242d06caacf062ac1b28c6d07a9ef7d7b8/README.md#L301-L314
[testing]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/docs/TESTING.md#L44-L93
[test-record]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/docs/TESTING.md#L3-L42
[size]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/docs/THROUGHPUT.md#L51-L83
[wasm-estimate]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/docs/THROUGHPUT.md#L147-L165
[public-review]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-wallet/issues/1
[wallet-review]: https://github.com/Justyoureverydaynormalguybob/koinos-pq-wallet/blob/ea8dfb242d06caacf062ac1b28c6d07a9ef7d7b8/docs/SECURITY.md#L537-L678
[native-code]: https://github.com/Justyoureverydaynormalguybob/koinos-chain/blob/eb5b3406a71adddb6446db0213288754574f91e4/src/koinos/chain/system_calls.cpp#L1512-L1542
[native-format]: https://github.com/Justyoureverydaynormalguybob/koinos-chain/blob/eb5b3406a71adddb6446db0213288754574f91e4/src/koinos/chain/mldsa.hpp#L10-L36
[native-log]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/docs/devnet-run.txt#L7-L25
[native-plan]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/docs/PR-koinos-chain.md#L4-L28
[mempool]: https://github.com/koinos/koinos-mempool/commit/3f2a276e4b3e4fa37c69031b2f6f707915644086
[rpc]: https://github.com/koinos/koinos-jsonrpc/commit/2c9433c67f2f60c920525a6c4bd3e15b0b51d94a
[blocks]: https://github.com/koinos/koinos-block-store/commit/2bb94558df61c71eb241002635444cdddce0843c
[vm-pin]: https://github.com/koinos/koinos-cmake/blob/ab8368bd317db4da2e819d182c69deb0b8f7c27a/Hunter/config.cmake#L36-L39
[compose]: https://github.com/Justyoureverydaynormalguybob/koinos-pq/blob/6c1ed16ff4392813864dcc02164751107a23bc39/devnet/docker-compose.yml#L7-L68
[acvp]: https://github.com/usnistgov/ACVP-Server/tree/975de31eb83d87039ec88934fdc47d8c312b892d/gen-val/json-files/ML-DSA-sigVer-FIPS204
[acvp-release]: https://github.com/usnistgov/ACVP-Server/releases/tag/v1.1.0.43
