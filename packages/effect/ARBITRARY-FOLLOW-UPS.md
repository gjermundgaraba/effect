# Native Arbitrary Follow-ups

This file tracks unfinished work for the native Schema-first Arbitrary implementation. Settled behavior and technical
decisions belong in [ARBITRARY.md](ARBITRARY.md); migration guidance belongs in
[ARBITRARY-MIGRATION.md](ARBITRARY-MIGRATION.md). Remove an item from this file when it is resolved rather than keeping
completed implementation history here.

Every production change must preserve the existing guarantees:

- Schema remains the only catalog of primitive and structural generator constructors;
- discarded roots are bounded by `maxDiscards`;
- inspected shrink candidates, including rejected nodes, are bounded by `maxShrinks`;
- shrinking and replay remain deterministic for supported pure callbacks;
- recursive and mutually recursive Schemas retain their productivity guarantees;
- `Sample`, the shrink carrier, the PRNG, generation budgets, and compiler metadata remain private;
- runtime performance and bundle cost are measured before and after the change.

## Priority 1: Declaration Link service requirements

### Question

`Arbitrary<A>` has no environment parameter, while decoding through a Declaration `Link` can in principle require
services. Determine whether the existing compiler already excludes such Links or whether an environment requirement
can escape into generation implicitly.

### Preferred direction

Keep `Arbitrary<A>` service-free unless a concrete use case justifies widening the public interface. Prefer rejecting
an unsupported service-dependent Link during derivation over adding an environment parameter speculatively.

### Work

1. Construct the smallest Declaration whose generation Link requires a service.
2. Trace its types and runtime behavior through derivation, sampling, shrinking, and replay.
3. Decide where the service-free invariant can be enforced with the least additional interface.
4. Document the supported boundary for third-party Declaration authors.

### Exit gate

- a focused regression test demonstrates the chosen behavior;
- ordinary synchronous and Effectful service-free Links retain their current behavior;
- Declaration decoding, interruption, shrinking, and replay tests pass;
- no environment parameter is added without a separately approved use case;
- runtime and bundle measurements show no unrelated regression.

## Priority 2: Generation and shrinking quality

### Question

The runtime suite measures throughput but does not establish output quality. Audit semantic-class coverage, boundary
frequency, collision and discard rates, entropy, and the quality of shrunk failures across representative Schema
families.

RegExp needs permanent coverage in particular: its constructive compiler is substantial, but its derivation,
generation, and shrinking costs are not protected by the current runtime matrix.

### Work

1. Define deterministic quality probes for numbers, strings, unions, optional properties, recursive Schemas, and
   unique collections.
2. Separate correctness invariants from distribution characteristics that are intentionally non-contractual.
3. Add permanent RegExp scenarios for cold derivation, warm generation, and falsification with shrinking.
4. Change a generation algorithm only when a probe demonstrates a concrete quality or performance defect.

### Exit gate

- every probe states the property it measures and why that property matters;
- permanent tests avoid freezing incidental exact frequencies or seed sequences;
- RegExp generation validates every output and exercises constructive zero-discard paths;
- runtime scenarios distinguish cold derivation from warm generation and shrinking;
- any resulting production change passes the focused tests, package checks, runtime matrix, and bundle comparison.

## Conditional research

These items are intentionally dormant until their trigger is observed.

### Finite-domain metadata

Evaluate private finite-domain metadata only if constructive unique generation demonstrates a real exhaustion or
productivity problem. Do not add public cardinality vocabulary preemptively.

### Decoded collection and Declaration profiling

Profile canonical collection Links and Declaration decoding only when a new runtime baseline identifies a regression.
The current design deliberately keeps Arbitrary-specific machinery out of production Schema bundles.

### Trace-informed shrinking

Compare the current `Sample` tree with private structural spans or trace-informed shrinking only when a reproducible
case shows poor shrunk output or excessive candidate traversal.

### Concrete failing-input persistence

Evaluate persistence and reuse of concrete failing inputs last. After `map` or `flatMap`, an Arbitrary may no longer
have a Schema or codec capable of serializing its output, while the existing opaque replay token remains persistable.

## Verification policy

For every activated item, use the narrowest representative validation and record exact commands and artifacts:

- focused Arbitrary runtime tests and typetests when the public types change;
- package type checking and linting;
- seeded generation, shrinking, and replay characterization relevant to the slice;
- focused warm and cold runtime scenarios;
- focused Arbitrary bundle fixtures plus production Schema bundle sentinels.

Do not update public JSDoc, [ARBITRARY.md](ARBITRARY.md), the migration guide, or the changeset until the corresponding
behavior has passed its semantic, runtime, and bundle gates.
