# Byron-Shelley Bridge High-Level Roadmap

The tasks detailed in the following sections are broadly prioritized.

- :hammer: [Validate Valid Generated Chains against Full Specification](#validate-valid-generated-chains-against-full-specification)
- :hammer: [Validate Invalid Generated Chains against Full Specification](#validate-invalid-generated-chains-against-full-specification)
- :hammer: [Multiple Validation Modes](#multiple-validation-modes)
- :hammer: [Finish work on Byron executable specs](#finish-work-on-byron-executable-specs)
- :construction: [Audit Executable Spec against Formal Spec](#audit-executable-spec-against-formal-spec)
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
| Update     | :construction:     | :construction:     | :construction:     | :construction: |
| UTxO       | :hammer:           | :heavy_check_mark: | :hammer:           | :construction: |


These issues belong to this task:

- [Add coverage information in the delegation spec tests](https://github.com/input-output-hk/cardano-ledger-specs/issues/297)

## Validate Invalid Generated Chains against Full Specification

This task extends our conformance tests to cover the case of invalid chains. Here we want to check that the executable specification and concrete implementation agree on when the validation should fail.

## Multiple Validation Modes
_Related to [input-output-hk/ouroboros-network#440](https://github.com/input-output-hk/ouroboros-network/issues/440)_

- We need to be able to run validation with a signal that may have been previously applied
- There should be three scenarios: NewSignal/NewState, OldSignal/NewState, OldSignal/OldState
- We should customise which predicates should be run depending on the situation

## Finish work on Byron executable specs

- [Fix HasTypeReps instances for `Tx` and `TxWits`](https://github.com/input-output-hk/cardano-ledger-specs/issues/523)
- Sync the formal and executable specs
- Revisit how to specify initial rules, and how to encode them in our executable specs
- Think how to specify global constants in the STS formalism, so that we can test with different values (e.g. test with different values of `k`).

## Formulate and Implement Properties for our Operational Rules

To make sure our rules are sound we should test them against some desirable
properties.

- [formulate properties for the different transition systems](https://github.com/input-output-hk/cardano-ledger-specs/issues/481)
- [delegation certificates cannot be replayed](https://github.com/input-output-hk/cardano-ledger-specs/issues/511)
- [every valid protocol update allows to produce new blocks](https://github.com/input-output-hk/cardano-ledger-specs/issues/287)
- [utxo and transaction outputs must be disjoint](https://github.com/input-output-hk/cardano-ledger-specs/issues/284)
- [no double spending and utxo is inputs minus outputs](https://github.com/input-output-hk/cardano-ledger-specs/issues/263)


## Audit Executable Specification against Formal Specification

We should check that the executable specification matches its formal
counterpart.

- Audit Delegation rules
- Audit Update rules
- Audit UTXO rules


## Performance Optimisation

- Profile chain validation and identify performance hot-spots
  - Audit memory-use during a bulk validation (ensure there aren’t any leaks)
  - Ensure that the ledger state does not contain any thunks at each step after applying state update rules

# Work proposals

This section contains proposals for future work in cardano ledger, which arise while working on our biweekly springs and can refer to:

- improvements (e.g. re-design or refactoring)
- new features

The proposals described in this section need to be analyzed and prioritized (triaged), so that they can be placed in our high level backlog. Once in this backlog, a proposal can be made part of our milestones.

## Reorganize the Byron ledger rules

Each of the chain ledger rules are separated in modules, this allow us to get a
nice dependency graph of the rules using `graphmod`:

<img src=https://i.imgur.com/PZpuDGY.png width=400/>

By having such a dependency graph we can quickly visualize the dependency among
the rules, which helps breaking down work that affects a large portion of the
rules, for instance writing properties for them, or syncing formal and
executable specs.

This task involves reorganizing the ledger rules so that each rule is in its
own module, like they are in the chain executable spec.

## Classify the chain and delegation traces

The Byron executable specs do not check the kind of traces that are generated when testing the `CHAIN` and `DELEG` STS's. We should add classification and inspect that we cover the interesting cases.

## Improve the transaction generators

We need to take fees into account in the generators. This means that the generators should take into account the minimum fee, determined via the protocol parameters `a` and `b`. The transaction generators must produce transactions that can cover the minimum fee. This in turn requires that the UTxO has a balance high enough to allow the production of transactions that can cover the minimum fee.

## Select which tests to run

As our tests grow larger, while developing we do not want to run all the tests in a test suite. Use the functionality provided by `tasty` to select which tests to run via command line arguments. See [this PR](https://github.com/input-output-hk/cardano-ledger/pull/518) for inspiration :smiling_imp:

## Allow an additional state in the trace generator

In the UTXOW trace generator we need a set of addresses to generate:

- an initial UTxO
- transactions

At the moment this set of addresses is hardcoded. However it'd be sensible to allow the `initEnvGen` and `sigGen` to take an additional state that allows to pass information that is related to the trace generation algorithm but unrelated to the STS (such as the set of addresses above).

## Investigate how we can specify initial states outside our operational rules

This requires:

- coming up with notation for specifying the initial states of the system
- adapt the STS framework accordingly

For background see [this thread](https://input-output-rnd.slack.com/archives/CCRB7BU8Y/p1558346452097200) and [this thread](https://input-output-rnd.slack.com/archives/CCRB7BU8Y/p1558431425131800).

## Create a stylish Haskell configuration and instructions on how to use it

In order to have consistent formatting of language extensions declarations and module imports we should use stylish Haskell. We can use as inspiration the [configuration used in `cardano-sl`](https://github.com/input-output-hk/cardano-sl/blob/develop/.stylish-haskell.yaml).

## Classify the generators in the Byron executable specs

We have a lot of generators now for environment, states, and signals. We should classify them to make sure we're covering all the interesting cases. We should add tests that use [`cover`](http://hackage.haskell.org/package/hedgehog-1.0/docs/Hedgehog.html#v:cover) to make sure we get the desired coverage for our generated data. This desired coverage depends on the use case of course.

## Make executable specs more robust

### Add tests to the Relation instances

In the STS rules we rely heavily on the `Relation` instances in `byron/ledger/executable-spec/src/Ledger/Core.hs`. These should be tested so that we can detect potential errors as soon as possible.

### Add more tests for the `typeReps` and `abstracSize` functions

We currently don't check that these functions are correctly defined for the types defined in the executable specs. We should add them.
