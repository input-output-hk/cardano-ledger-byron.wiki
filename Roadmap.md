## Milestones

:hammer: [Consensus/Ledger Integration Finished](https://github.com/input-output-hk/cardano-ledger/milestone/12)

:hammer: [Valid Chain Generation with UTxO and Delgation](https://github.com/input-output-hk/cardano-ledger/milestone/10)

:hammer: [Invalid Chain Generation Clearly Planned](https://github.com/input-output-hk/cardano-ledger/milestone/9)

:hammer: [Technical Debt 20/05/19](https://github.com/input-output-hk/cardano-ledger/milestone/11)

:hammer: [Byron 2019-05-31](https://github.com/input-output-hk/cardano-ledger-specs/milestone/9)

## Byron-Shelley Bridge High-Level Backlog

### Validate Valid Generated Chains against Full Spec

- Generator for (valid) full chain
  - Implement generator for complete blocks 

- Elaboration of full abstract chain

### Finish work on Byron executable specs

- Sync the formal and executable specs
- Revisit how to specify initial rules, and how to encode them in our executable specs
- Think how to specify global constants in the STS formalism, so that we can test with different values (e.g. test with different values of `k`).
- [Formulate and implement properties for STSes](https://github.com/input-output-hk/cardano-ledger-specs/issues/481)
- [Add coverage information in the delegation spec tests](https://github.com/input-output-hk/cardano-ledger-specs/issues/297)
- [Check property: every valid protocol update allows to produce new blocks](https://github.com/input-output-hk/cardano-ledger-specs/issues/287)
- [Add property test: utxo and transaction outputs must be disjoint](https://github.com/input-output-hk/cardano-ledger-specs/issues/284)
- [Identify the transition systems that need properties and write issues for it](https://github.com/input-output-hk/cardano-ledger-specs/issues/268)
- [Add property tests for UTxO: no double spending and utxo is inputs minus outputs](https://github.com/input-output-hk/cardano-ledger-specs/issues/263)

### Audit Executable Spec against Formal Spec

We should wait until the executable spec is fully implemented to do a full audit

### Performance Optimisation

- Profile chain validation and identify performance hot-spots
  - Audit memory-use during a bulk validation (ensure there aren’t any leaks)
  - Ensure that the ledger state does not contain any thunks at each step after applying state update rules