# A ratio correction and sibling identities for Mathar's Catalan-transform recurrence

**Authors:** Haobo Ma, Wenlin Zhang

Using Mathar's root-generating-function theorem (2021, Theorem 5), we give an alternative coefficient proof of his conjecture in OEIS A157100, revision 14, FORMULA line 11 (5 February 2015), for every n >= 4. We correct the generating-function ratio accompanying its partial-sum description and extend the calculation to the adjacent sequence A025262: its linear recurrence implies Somos's bilinear identity by elimination of the index. The same radical identity proves Mathar's six-term conjecture for A025268 on its fully defined domain n >= 6. We also derive the related coefficient formulas, shifted generating functions, and the leading asymptotic constants.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24487651](https://doi.org/10.5281/zenodo.24487651)
- Concept DOI: [https://doi.org/10.5281/zenodo.24487650](https://doi.org/10.5281/zenodo.24487650)
- License: CC-BY-4.0
- Version: 3
- Mathesis record: [oeis-a157100-five-term-recurrence](https://mathesis-omega-research.apps.chrono-ai.fun/papers/oeis-a157100-five-term-recurrence?version=3)

## How to cite

Haobo Ma, Wenlin Zhang (2026). A ratio correction and sibling identities for Mathar's Catalan-transform recurrence. Mathesis, version 3. https://doi.org/10.5281/zenodo.24487651

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/962b1e14510f845c23345d34b4fb8205b2ddc2bd/D5/S1/Recurrence/Algebraic/MatharA157100FiveTermRecurrence.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/962b1e14510f845c23345d34b4fb8205b2ddc2bd/D5/S1/Recurrence/Algebraic/MatharA157100FiveTermRecurrence.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/962b1e14510f845c23345d34b4fb8205b2ddc2bd/D5/S1/Recurrence/Algebraic/MatharA157100FiveTermRecurrence.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/962b1e14510f845c23345d34b4fb8205b2ddc2bd/D5/S1/Recurrence/Algebraic/MatharA157100FiveTermRecurrence.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/962b1e14510f845c23345d34b4fb8205b2ddc2bd/D5/S1/Recurrence/Algebraic/MatharA157100FiveTermRecurrence.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/962b1e14510f845c23345d34b4fb8205b2ddc2bd/D5/S1/Recurrence/Algebraic/MatharA157100FiveTermRecurrence.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
