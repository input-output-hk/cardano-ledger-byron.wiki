## In Progress

:hammer: [Consensus/Ledger Integration Finished](https://github.com/input-output-hk/cardano-ledger/milestone/12)

:hammer: [Valid Chain Generation with UTxO and Delgation](https://github.com/input-output-hk/cardano-ledger/milestone/10)

:hammer: [Invalid Chain Generation Clearly Planned](https://github.com/input-output-hk/cardano-ledger/milestone/9)

:hammer: [Technical Debt 20/05/19](https://github.com/input-output-hk/cardano-ledger/milestone/11)

## Byron-Shelley Bridge High-Level Backlog

### Finish work on Byron spec

- [Document deviation in delegation validation](https://github.com/input-output-hk/cardano-ledger-specs/issues/244)
- [Model accounting identity reserves + sum utxo = constant (45b)](https://github.com/input-output-hk/cardano-ledger-specs/issues/299)
- [~~Federate protocol parameters in the ledger spec~~](https://github.com/input-output-hk/cardano-ledger-specs/issues/344)
- [~~Split protocol parameters into updatable and non-updateable~~](https://github.com/input-output-hk/cardano-ledger-specs/issues/343)
- [~~Specify the abstract size function on the abstract types~~](https://github.com/input-output-hk/cardano-ledger-specs/issues/298) (Moved now from Byron to Shelley)
- [~~Switch to new notation for assignment/equality~~](https://github.com/input-output-hk/cardano-ledger-specs/issues/296)
- [~~Define the minimum amount of environment needed for the update interface rules~~](https://github.com/input-output-hk/cardano-ledger-specs/issues/285)
- [~~Adapt the formal spec to include metadata in the update~~](https://github.com/input-output-hk/cardano-ledger-specs/issues/271)

### Validate Valid Generated Chains against Full Spec


- Generator for (valid) full chain
  - Implement generator for blocks with all stuff

- Elaboration of full abstract chain

- Remove ‘HasTrace’
  - Change existing properties to use hedgehog state machine approach

- Account principle (nice-to-have)
  - Design in LaTeX spec
  - Implement in executable spec
  - Implement in concrete rules

### Finish work on Byron executable specs

- [Formulate and implement properties for STSes](https://github.com/input-output-hk/cardano-ledger-specs/issues/481)
- [~~Implement PBFT rules and any missing dependency STSes in Haskell~~](https://github.com/input-output-hk/cardano-ledger-specs/issues/364)
- [~~Replace Map with Bimap in the delegation state (PR #400)~~](https://github.com/input-output-hk/cardano-ledger-specs/issues/326)
- [Add coverage information in the delegation spec tests](https://github.com/input-output-hk/cardano-ledger-specs/issues/297)
- [Check property: every valid protocol update allows to produce new blocks](https://github.com/input-output-hk/cardano-ledger-specs/issues/287)
- [Add property test: utxo and transaction outputs must be disjoint](https://github.com/input-output-hk/cardano-ledger-specs/issues/284)
- [Identify the transition systems that need properties and write issues for it](https://github.com/input-output-hk/cardano-ledger-specs/issues/268)
- [~~Shrinking takes an enormous amount of time~~](https://github.com/input-output-hk/cardano-ledger-specs/issues/267)
- [~~Bring the chain executable spec in sync with the current chain spec~~](https://github.com/input-output-hk/cardano-ledger-specs/issues/265)
- [~~Remove TODO's from chain and ledger spec~~](https://github.com/input-output-hk/cardano-ledger-specs/issues/264)
- [Add property tests for UTxO: no double spending and utxo is inputs minus outputs](https://github.com/input-output-hk/cardano-ledger-specs/issues/263)
- [~~Define a semigroup instance for `PairSet` (PR #412)~~](https://github.com/input-output-hk/cardano-ledger-specs/issues/262)

### Audit Executable Spec against Formal Spec [3]

We should wait until the executable spec is fully implemented to do a full audit

### Performance Optimisation

- Profile chain validation and identify performance hot-spots
  - Audit memory-use during a bulk validation (ensure there aren’t any leaks)
  - Ensure that the ledger state does not contain any thunks at each step after applying state update rules