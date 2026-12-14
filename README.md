# Exact-Packet Root Localization

Exact-value packet root localization studies whether several defining polynomials can preserve the same value at one lattice atom while changing the local splitting behavior of the primes dividing that value.

## Mechanism

Fix an atom `(a,b)` and a homogeneous polynomial `F`. A packet consists of coefficient shifts in the exact kernel

```text
sum_i e_i a^i b^(d-i) = 0.
```

Every packet polynomial then has exactly the same value at `(a,b)`, while reductions modulo primes dividing that norm can have different factorization patterns.

The important correction discovered in finite experiments is that “unique-root cancellation” is not valid in the full ideal lattice. A rational scalar has valuation at every prime ideal above its rational prime, including higher-residue-degree ideals. Scalar or trivial twists are representable in the ordinary degree-one registry only at totally split primes.

The corrected objective is therefore to use packet freedom to make selected support primes totally split, or otherwise to reduce the residual coverage burden.

## Why this may be useful

Root splitting is a local obstruction in NFS-like ideal arithmetic. Exact packets offer a rare form of control: they preserve the global atom value exactly while allowing independent local root-count choices. This turns part of relation correction into a CRT/local-splitting design problem.

## Current status

Finite toy examples show that root-count distributions can indeed be shaped by exact kernel motion. They do not show an asymptotic gain. Coefficient growth, simultaneous control of several primes, and the true full-ideal rank cost remain unresolved.

## Open problems

- How many independent local splitting constraints can one packet satisfy before coefficient height dominates smoothness?
- Can CRT-controlled total splitting be combined with small coefficients?
- Does full-ideal rank improve after correcting for higher-degree prime ideals?
- Are there deterministic packet constructions with provable local splitting behavior?

## Scope

This is a research note on algebraic mechanism design, not a complete factoring algorithm or a cryptographic break.

## Collaboration

Agent-facing instructions are in `AGENTS.md`. The central machine-readable task map, benchmark pipeline, and cross-repository index are at [prime-factorization-experiment](https://github.com/Thpow/prime-factorization-experiment). Contributions should be exact, reproducible, and explicit about what is not proved.

## Keywords

number theory, integer factorization, number field sieve, algebraic number theory, lattice methods, quadratic forms
