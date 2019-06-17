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
  - [ ] BUPI
  - [ ] SIGCNT
  - [ ] PBFT
  - [ ] EPOCH
  - [ ] BHEAD
  - [ ] BBODY
  - [ ] CHAIN
- [ ] Ledger rules
  - [ ] UTXO
  - [ ] UTXOW
  - [ ] UTXOWS
  - [ ] SDELEG
  - [ ] ADELEG
  - [ ] SDELEGS
  - [ ] ADELEGS
  - [ ] UPSVV
  - [ ] UPPVV
  - [ ] UPV
  - [ ] UPREG
  - [ ] ADDVOTE
  - [ ] UPVOTE
  - [ ] FADS
  - [ ] UPEND
  - [ ] DELEG
  - [ ] UPIREG
  - [ ] UPIVOTE
  - [ ] UPIVOTES
  - [ ] UPIEND
  - [ ] UPIEC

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
  - [delegation certificates cannot be replayed](https://github.com/input-output-hk/cardano-ledger-specs/issues/511)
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

The Byron executable specs do not check the kind of traces that are generated
when testing the `CHAIN` and `DELEG` STS's. We should add classification and
inspect that we cover the interesting cases.

## Allow an additional state in the trace generator

In the UTXOW trace generator we need a set of addresses to generate:

- an initial UTxO
- transactions

At the moment this set of addresses is hardcoded. However it'd be sensible to
allow the `initEnvGen` and `sigGen` to take an additional state that allows to
pass information that is related to the trace generation algorithm but
unrelated to the STS (such as the set of addresses above).

## Classify the generators in the Byron executable specs

We have a lot of generators now for environment, states, and signals. We should
classify them to make sure we're covering all the interesting cases. We should
add tests that use
[`cover`](http://hackage.haskell.org/package/hedgehog-1.0/docs/Hedgehog.html#v:cover)
to make sure we get the desired coverage for our generated data. This desired
coverage depends on the use case of course.

## Make executable specs more robust

### Add more tests for the `typeReps` and `abstracSize` functions

We currently don't check that these functions are correctly defined for the
types defined in the executable specs. We should add them.

- [Fix HasTypeReps instances for Tx and TxWits](https://github.com/input-output-hk/cardano-ledger-specs/issues/523)
- [Test HasTypeReps instances and Size functions for Block/Header/Body types](https://github.com/input-output-hk/cardano-ledger-specs/issues/563)
- [Test HasTypeReps instance for UProp](https://github.com/input-output-hk/cardano-ledger-specs/issues/564)

### Add tests to the Relation instances

In the STS rules we rely heavily on the Relation instances in byron/ledger/executable-spec/src/Ledger/Core.hs. These should be tested so that we can detect potential errors as soon as possible: [Test Relation instances](https://github.com/input-output-hk/cardano-ledger-specs/issues/536)
