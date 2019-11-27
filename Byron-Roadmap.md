# Byron-Shelley Bridge High-Level Roadmap

The tasks detailed in the following sections are broadly prioritized.

- :heavy_check_mark: [Validate Valid Generated Chains against Full Specification](#validate-valid-generated-chains-against-full-specification)
- :heavy_check_mark: [Validate Invalid Generated Chains against Full Specification](#validate-invalid-generated-chains-against-full-specification)
- :heavy_check_mark: [Multiple Validation Modes](#multiple-validation-modes)
- :heavy_check_mark: [Formulate and Implement Properties for our Operational Rules](#formulate-and-implement-properties-for-our-operational-rules)
- :heavy_check_mark: [Performance Optimisation](#performance-optimisation)

## :heavy_check_mark: Validate Valid Generated Chains against Full Specification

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


|            | Generators         | Elaborators        | Tests              |
|------------|--------------------|--------------------|--------------------|
| Delegation | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Update     | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| UTxO       | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |


## :heavy_check_mark: Validate Invalid Generated Chains against Full Specification

This task extends our conformance tests to cover the case of invalid chains.
Here we want to check that the executable specification and concrete
implementation agree on when the validation should fail.

|               | Manual invalid generators | Goblins generators | Tests with manual generators | Tests with Goblins |
|---------------|---------------------------|--------------------|------------------------------|--------------------|
| Delegation    | :heavy_check_mark:        | :heavy_check_mark: | :heavy_check_mark:           | :heavy_check_mark: |
| Update        | :heavy_check_mark:        | :heavy_check_mark: | :heavy_check_mark:           | :heavy_check_mark: |
| UTxO          | :heavy_minus_sign:        | :heavy_check_mark: | :heavy_minus_sign:           | :heavy_check_mark: |
| Block headers | :heavy_check_mark:        | :heavy_minus_sign: | :heavy_check_mark:           | :heavy_minus_sign: |

Note that goblins generators are **complementary** to manual invalid-chain
generators. Since the work on goblins took place in parallel with the work on
manual invalid generators, some tests make use of only one of these.

For instance, since we have goblins generators for UTxO, we skipped conformance
testing with manually written generators. Having both generators (manual and
goblins) is a nice to have, but by no means required for completing this task.
By only having one kind of generators we might be exploring less test cases,
but it is difficult to know whether this is the case and what is the portion of
the state space we're failing to explore.


## :heavy_check_mark: Multiple Validation Modes
_Related to [input-output-hk/ouroboros-network#440](https://github.com/input-output-hk/ouroboros-network/issues/440)_

- We need to be able to run validation with a signal that may have been previously applied
- There should be three scenarios: NewSignal/NewState, OldSignal/NewState, OldSignal/OldState
- We should customise which predicates should be run depending on the situation

## :heavy_check_mark: Formulate and Implement Properties for our Operational Rules

To make sure our rules are sound we should test them against some desirable
properties. Depending on the time left these are some properties we want to
check:

- [~delegation certificates cannot be replayed~](https://github.com/input-output-hk/cardano-ledger-specs/issues/511)
- [~every valid protocol update allows to produce new blocks~](https://github.com/input-output-hk/cardano-ledger-specs/issues/287)
- [~utxo and transaction outputs must be disjoint~](https://github.com/input-output-hk/cardano-ledger-specs/issues/284)
- [~no double spending and utxo is inputs minus outputs~](https://github.com/input-output-hk/cardano-ledger-specs/issues/263)

## :heavy_check_mark: Performance Optimisation

- Profile chain validation and identify performance hot-spots
  - Audit memory-use during a bulk validation (ensure there aren’t any leaks)
  - Ensure that the ledger state does not contain any thunks at each step after applying state update rules
