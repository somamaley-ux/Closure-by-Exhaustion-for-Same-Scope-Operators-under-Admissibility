# Closure by Exhaustion for Same-Scope Operators under Admissibility

Standalone Lean snapshot for the manuscript:

`Closure by Exhaustion for Same-Scope Operators under Admissibility`

## Contents

- `MaleyLean/SameScopeClosureExhaustionPaperStatements.lean`
  hardened paper-facing theorem surface plus deeper audited backend
- `MaleyLean/MathClosurePaperStatements.lean`
  supporting semantic spine reused by the hardened development
- `Checks/Axiom/SameScopeClosureExhaustionAxiomCheck.lean`
  dedicated axiom audit entry point
- `paper/`
  standalone manuscript source tree
- `reports/audits/same_scope_closure_axiom_audit.txt`
  human-readable audit note
- `reports/status/same_scope_closure_status.md`
  human-readable packaging and scope note

## Build

This project uses Lean `v4.28.0` via `lean-toolchain`.

Build the extracted project with:

```text
lake build
```

Build the dedicated axiom check with:

```text
lake env lean Checks\\Axiom\\SameScopeClosureExhaustionAxiomCheck.lean
```

## Scope

This repo packages the hardened Lean formalization for the same-scope closure
paper in standalone form.

It includes:

- the paper-facing theorem inventory
- the audited totalization, registry, interaction, and appendix-certificate layers
- constructive end-to-end closure theorems built from the audited family stack

The strongest constructive closure path in this package is designed to be
axiom-free under the explicit decidability hypotheses stated in the code.

The package does not claim a full object-level mechanization of every possible
worked example or every manuscript-side informal motivation. Its role is to
provide a standalone, buildable, auditable Lean release for the hardened paper.
