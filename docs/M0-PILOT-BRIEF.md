# M0 task: Define the ML-DSA account pilot

The [M0 decision memo](M0-SPARAN-REVIEW.md) records the completed source review. The proposed independent pilot remains pending.

**Question:** Can a Koinos account verify an ML-DSA authorization in WASM within its execution and resource limits, or is a native verifier needed? The task is to specify how to find out, not to assert feasibility.

Use the [source baseline](BASELINE.md) and [research scope](../README.md#research-scope). Compare both paths using the same representative transaction and an unchanged classical baseline. Identify the supported client, transport, VM, and node versions the pilot would cover. Keep the PoB producer/VRF assessment separate.

Deliver a short decision memo with:

- An authorization matrix for transaction application, contract calls, uploads/upgrades, key rotation, and recovery. Mark where classical compatibility may remain and where PQ authorization must be mandatory.
- An isolated test plan using public known-answer vectors and disposable fixtures. Define checks for successful authorization, rejection of invalid input, and consistent decisions across clients and nodes. Include both library-level and transaction-level evidence.
- A measurement plan for serialized transaction bytes, verification latency and memory, charged Mana, and end-to-end admission. Specify the test environment and give a reason for each proposed usability limit. Record unknowns rather than guessing limits or timings.
- A recommendation to approve a WASM pilot, investigate native integration, or defer. List the uncertainties and independent review needed before migration or any network-wide claim.

Stop after the memo. Starting the pilot, contacting maintainers, or activating changes is outside M0.
