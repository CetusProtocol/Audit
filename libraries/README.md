# Cetus Libraries Audits

Security audit and formal verification reports for Integer Mate and MoveSTL, the arithmetic and data-structure libraries used by Cetus protocols.

## Audit Reports

| Module | Auditor | Audit Duration or Date | Reviewed Commit | Report |
| --- | --- | --- | --- | --- |
| Integer Mate | MoveBit | 2026-11-03 - 2026-11-19 | [Reviewed: `1fc772f613`](#movebit-integermate-nov-2026) | [PDF](reports/Nov%202026-IntegerMate%20Audit%20by%20MoveBit.pdf) |
| MoveSTL | MoveBit | 2026-11-03 - 2026-11-19 | [Reviewed: `c0b3cdb10e`](#movebit-movestl-nov-2026) | [PDF](reports/Nov%202026-MoveSTL%20Audit%20by%20MoveBit.pdf) |
| Integer Mate | Asymptotic | 2025-09-12 | `1fc772f61355de6b2be43275f909f120812c4bdc` | [Comprehensive Formal Verification](https://cetus.asymptotic.tech/integer-mate/fv-report.html) |
| MoveSTL | Asymptotic | 2025-09-12 | `0681fec63a310ae753d03a06f7c05d3e2925bb09` | [Comprehensive Formal Verification](https://cetus.asymptotic.tech/stl/fv-report.html) |

## Scope and Findings

<a id="movebit-integermate-nov-2026"></a>
### 2026-11-19 - Integer Mate - MoveBit

**Report:** [November 2026 audit](reports/Nov%202026-IntegerMate%20Audit%20by%20MoveBit.pdf)

**Scope:** IntegerMate signed-integer and full-math library for Sui Move, with the eight arithmetic files listed in Files in Scope.

**Code revisions recorded in the report:**
- `1fc772f61355de6b2be43275f909f120812c4bdc`

**Findings:** 1 informational finding acknowledged: inconsistent abort codes in signed multiplication.

**Methodology:** Architecture review, unit testing and manual review.

<a id="movebit-movestl-nov-2026"></a>
### 2026-11-19 - MoveSTL - MoveBit

**Report:** [November 2026 audit](reports/Nov%202026-MoveSTL%20Audit%20by%20MoveBit.pdf)

**Scope:** Bitmap-index migration changes in MoveSTL; the Files in Scope table includes skip-list and supporting library files.

**Code revisions recorded in the report:**
- `9a32ed47c03ce57d1d307785eea1527282e801eb`
- `5b55e3dce21c05cddd369c028a8c6af259f0221c`
- `c0b3cdb10e625514a9c4b339008bce6b207c589b`

**Findings:** 1 minor finding fixed: level-0 skip-list insertion producing an orphan node and blocking bitmap migration.

**Methodology:** Architecture review, unit testing and manual review.

## Scope and Verification

### Integer Mate

**Scope:** Signed integer operations, unsigned wrapping and overflow-aware arithmetic, 256-bit word shifts, and full-width multiply-divide routines with defined rounding behavior.

**Methodology:** Sui Prover 1.5.3, using specifications against an unbounded mathematical integer model.

**Verification:** The report establishes numeric correctness and abort conditions for the covered operations. Consumer protocol logic and test modules are outside scope.

### MoveSTL

**Scope:** Skip lists, linked tables, primitive option wrappers and deterministic pseudorandom utilities used for skip-list level selection.

**Methodology:** Sui Prover 1.5.3, with specification preconditions and postconditions, ghost variables and Lean 4 models.

**Verification:** The report establishes accessor and containment properties. Some functions are modeled structurally or use axiomatized specifications, with their status tracked in the verification dashboard.

These reports apply to their specified revisions and verified properties.
