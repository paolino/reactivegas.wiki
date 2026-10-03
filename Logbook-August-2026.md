> **Week of Monday 24th** — The week reframes the repository around a Lean specification. The legacy implementation is declared dead, a Lean state machine of the economic laws replaces it as the source of truth, and a vote machine for the KelGroups governance rules is added beside it. In parallel an interactive economics simulator is built so the laws can be taught and checked by hand, and a first provisional release pipeline ships. Next is composing the economic and vote machines into one model.

## Tuesday 25th

### Legacy declared dead, Lean state machine added (PV)

The old implementation is marked as dead in the docs, so the project no longer pretends it is the reference. In its place a Lean state machine lands with types, state, a step function and predicates, followed by proofs of the law invariants and an enforced solvency rule. Each law is tied to a user story and the specification is now built in CI. A design record names the Lean predicates behind each law. Merged [#44][44] and [#46][46].

## Wednesday 26th

### Provisional release and first simulator (PV)

The first provisional release pipeline is published ([#52][52]). Two versions of an interactive economics simulator appear, one with direct manipulation. On the Lean side the solvency preservation claim is narrowed to reachable states, comments on the premise are corrected, and a definitions-only surface is added for comune, donations, back-donations, departures and stalls. Unmodelled governance outcomes are marked as such rather than left implicit.

## Thursday 27th

### Vote machine and simulator vocabulary (PV)

The KelGroups vote machine is introduced as the first slice of two ([#55][55]). The simulator is reshaped around tasks and hats, and leaked internal vocabulary and untranslated diagnostics are removed from its interface.

## Saturday 29th

### Economic and vote events composed (PV)

The main work is composing the economic machine with the required vote machine ([#60][60]). The vote machine was first specified from a set of rulings, written as a RED version with unproved obligations, then discharged with invariants over the vote fold and repaired through several audit rounds. Vote events are now validated structurally ([#58][58]), conservation, solvency and authorization are proved, and Lean emits versioned conformance traces. The simulator core is extracted with scenarios, and every claim the simulator makes is bound to a Lean proof with a derived three-state proof status.

## Sunday 30th

### One membership model, toolchain pin, simulator polish (PV)

Membership state, previously split, is unified into one transition system with a canonical group view and a production root, through a specification freeze, a RED proof bundle and audit fixes. Comune donation events are implemented. The declared and running Lean toolchains are aligned with a contract check against drift ([#63][63]), and release artifacts must now match their exact identity ([#56][56]). The simulator gets many interaction fixes: purchases can be dragged around the ring, amounts show in euro, members appear by username, and teaching hints fire only when their conditions apply.

> **Week of Monday 31st** — The one-membership refactor closes and attention moves to coverage gates for the Lean model: inversions, proof axioms and trace corpora are checked mechanically rather than trusted. A rule is added that a proposer's signature is not an assent, and money custody is designed.

## Monday 31st

### Corpus gate wired into CI (PV)

The shipped corpus evaluator gate is wired into tracked CI after first being shown failing, and duplicate-state and serialized-trace gaps in the Lean traces are closed. Merged the unified membership and role state ([#64][64]).

[44]: https://github.com/paolino/reactivegas/pull/44
[46]: https://github.com/paolino/reactivegas/pull/46
[52]: https://github.com/paolino/reactivegas/pull/52
[55]: https://github.com/paolino/reactivegas/pull/55
[56]: https://github.com/paolino/reactivegas/pull/56
[58]: https://github.com/paolino/reactivegas/pull/58
[60]: https://github.com/paolino/reactivegas/pull/60
[63]: https://github.com/paolino/reactivegas/pull/63
[64]: https://github.com/paolino/reactivegas/pull/64
