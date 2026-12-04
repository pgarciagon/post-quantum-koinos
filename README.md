# Post-Quantum Koinos

Research and design workspace for a staged migration of Koinos to post-quantum cryptography. Protecting account authorization is the first workstream; securing Proof-of-Burn (PoB) and migrating the wider ecosystem are separate workstreams.

The [full migration implementation plan](docs/FULL-MIGRATION-PLAN.md) covers accounts, producer signing, PoB randomness, governance, ecosystem integration and the conditions for retiring classical authority. The [Sparán review](docs/M0-SPARAN-REVIEW.md) records the source evidence for the first account pilot.

For the upgrade decision, see [Does Koinos need a hard fork?](docs/FULL-MIGRATION-PLAN.md#does-koinos-need-a-hard-fork).

## First milestone: M0 feasibility plan

Define how to evaluate a single ML-DSA account on an isolated local test network. Compare a WebAssembly (WASM) verifier with a native verifier as alternatives; do not assume either is viable until tested. Record every authorization path, compatibility constraint and resource measurement needed for a decision. M0 is a design and test-plan milestone: no implementation or network deployment is implied.

First task: [Define the ML-DSA account pilot](docs/M0-PILOT-BRIEF.md).

## Later milestones

1. **M1 — Account pilot.** After scope approval, exercise the selected design in isolation with public known-answer vectors and disposable test keys. Measure verification time, serialized size, and Mana/resource use. Check the transaction pool, wallet and SDK paths end to end.
2. **M2 — Migration design.** Specify key enrollment and rotation, recovery, upgrade authorization, legacy-account policy, interoperability, and retirement of classical-only authorization. Plan independent review before making a security claim.
3. **M3 — Consensus feasibility.** Inventory producer signing, key registration, and the PoB verifiable random function (VRF). Evaluate substitutes and activation separately from account signatures; a signature scheme alone does not replace a VRF.

## Research scope

The [reviewed baseline and open questions](docs/BASELINE.md) identify what the public sources establish. This repository contains research and planning. Implementation, network testing, deployment and governance actions each require separate authorization.
