# Byron-Shelley Bridge High-Level Roadmap

The tasks detailed in the following sections are broadly prioritized.

- :hammer: [Validate Valid Generated Chains against Full Specification](#validate-valid-generated-chains-against-full-specification)
- :hammer: [Validate Invalid Generated Chains against Full Specification](#validate-invalid-generated-chains-against-full-specification)
- :hammer: [Multiple Validation Modes](#multiple-validation-modes)
- :hammer: [Improve the Byron Executable Specifications](#improve-the-byron-executable-specifications)
- :hammer: [Formulate and Implement Properties for our Operational Rules](#formulate-and-implement-properties-for-our-operational-rules)
- :construction: [Performance Optimisation](#performance-optimisation)

## Validate Valid Generated Chains against Full Specification

This task is about testing that the
[`cardano-ledger`](https://github.com/input-output-hk/cardano-ledger)
implementation actually conforms to the
[specifications](https://github.com/input-output-hk/cardano-ledger-specs/tree/master/byron).

For carrying out this validation, the idea is to generate random chains of
blocks according to our [formal
specification](https://hydra.iohk.io/job/Cardano/cardano-ledger-specs/byronChainSpec/latest/download-by-type/doc-pdf/blockchain-spec).
These blocks are then elaborated into concrete blocks, and the *actual* ledger
validation is run on those blocks to check that the generated valid blocks are
also valid according to the concrete implementation.


This task can be broken down into the following sub-tasks:

- Make a generator for (valid) abstract blocks
- Elaboration abstract blocks into concrete blocks
- Audit the generators and tests to make sure we cover all the important cases

The following table shows the progress of the work in this area, where the
symbols have the following meaning:

- :construction:: not started yet
- :hammer:: work in progress
- :heavy_check_mark:: done


|            | Generators         | Elaborators        | Tests              | Audit          |
|------------|--------------------|--------------------|--------------------|----------------|
| Delegation | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :construction: |
| Update     | :hammer:           | :construction:     | :construction:     | :construction: |
| UTxO       | :hammer:           | :heavy_check_mark: | :hammer:           | :construction: |


## Validate Invalid Generated Chains against Full Specification

This task extends our conformance tests to cover the case of invalid chains.
Here we want to check that the executable specification and concrete
implementation agree on when the validation should fail.

|            | Invalid Generators | Tests          | Audit          |
|------------|--------------------|----------------|----------------|
| Delegation | :construction:     | :construction: | :construction: |
| Update     | :construction:     | :construction: | :construction: |
| UTxO       | :construction:     | :construction: | :construction: |

## Multiple Validation Modes
_Related to [input-output-hk/ouroboros-network#440](https://github.com/input-output-hk/ouroboros-network/issues/440)_

- We need to be able to run validation with a signal that may have been previously applied
- There should be three scenarios: NewSignal/NewState, OldSignal/NewState, OldSignal/OldState
- We should customise which predicates should be run depending on the situation

## Improve the Byron Executable Specifications

This task is about improvements in the Byron executable specifications. Unplanned tasks include:

### Align formal and executable specifications

Since the formal and executable specifications were developed in parallel, we
need to check that the latter conforms to the former. An initial break down of
this task can be done per rule type:

- [ ] Chain rules
- [ ] Ledger rules
  - [ ] UTxO
  - [ ] Delegation
  - [ ] Update

### Investigate how we can specify initial states outside our operational rules

This requires:

- coming up with notation for specifying the initial states of the system
- adapt the STS framework accordingly

For background see [this
thread](https://input-output-rnd.slack.com/archives/CCRB7BU8Y/p1558346452097200)
and [this
thread](https://input-output-rnd.slack.com/archives/CCRB7BU8Y/p1558431425131800).

### Think how to specify global constants in the STS formalism

We need to specify global constants in such a way that we can test with
different values (e.g. test with different values of `k`).

## Formulate and Implement Properties for our Operational Rules

To make sure our rules are sound we should test them against some desirable
properties.

- Delegation:
  - [~delegation certificates cannot be replayed~](https://github.com/input-output-hk/cardano-ledger-specs/issues/511)
  - genesis keys can delegate at most once per-epoch
- Update
  - [every valid protocol update allows to produce new blocks](https://github.com/input-output-hk/cardano-ledger-specs/issues/287)
- UTxO
  - [utxo and transaction outputs must be disjoint](https://github.com/input-output-hk/cardano-ledger-specs/issues/284)
  - [no double spending and utxo is inputs minus outputs](https://github.com/input-output-hk/cardano-ledger-specs/issues/263)

## Performance Optimisation

- Profile chain validation and identify performance hot-spots
  - Audit memory-use during a bulk validation (ensure there aren’t any leaks)
  - Ensure that the ledger state does not contain any thunks at each step after applying state update rules
