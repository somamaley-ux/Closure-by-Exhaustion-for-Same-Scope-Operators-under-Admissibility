# Closure by Exhaustion for Same-Scope Operators under Admissibility

This repository is a standalone Lean package for the manuscript
`Closure by Exhaustion for Same-Scope Operators under Admissibility`.

It is intended to be a buildable, auditable release of the formalization that
accompanies the hardened paper. The package includes the paper-facing theorem
surface, the deeper audited backend used to support that surface, the dedicated
axiom-check entrypoint, and the manuscript source tree.

## Repository layout

- `MaleyLean/SameScopeClosureExhaustionPaperStatements.lean`
  Main formalization for the hardened paper, including the paper-facing
  statements and the deeper audited closure-by-exhaustion backend.
- `MaleyLean/MathClosurePaperStatements.lean`
  Supporting semantic spine reused by the hardened development.
- `Checks/Axiom/SameScopeClosureExhaustionAxiomCheck.lean`
  Dedicated audit target for checking theorem dependencies on axioms.
- `paper/`
  Standalone manuscript source tree for the hardened paper.
- `reports/status/same_scope_closure_status.md`
  Short packaging and status note.
- `reports/status/formalization_scope.md`
  Referee-facing scope note describing what is formalized and what remains out
  of scope.
- `reports/audits/same_scope_closure_axiom_audit.txt`
  Human-readable audit summary.

## Build

This package uses Lean `v4.28.0` via `lean-toolchain`.

Build the package:

```text
lake build
```

Run the dedicated axiom audit:

```text
lake env lean Checks\\Axiom\\SameScopeClosureExhaustionAxiomCheck.lean
```

## What is formalized

The standalone package includes:

- the hardened paper-facing theorem inventory
- audited totalization, registry, and interaction layers
- appendix-backed audits for choice, forcing, and repair
- imported-datum audit infrastructure for the remaining same-scope families
- constructive end-to-end closure theorems built from the audited family stack

The strongest referee-facing path in the package is the constructive closure
route, which is designed to remain axiom-free under the explicit decidability
hypotheses stated in the code and checked through the dedicated audit target.

## Boundary

This repository is substantially deeper than a theorem-surface-only snapshot,
but it is still a manuscript-oriented formalization. It does not claim a full
object-level mechanization of every possible worked example, every informal
motivation in the manuscript, or every variant one could build from the paper's
themes.

Its purpose is narrower and clearer: to provide a standalone Lean release that
captures the paper's formal proof spine in a buildable and auditable form.
