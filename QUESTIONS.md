# QUESTIONS.md — open items mined from the Hopf Arithmetic–Energy Duality series

Source rule: every question below is lifted from the volume's OWN open-problem or debt
registration. The volume's wording is authoritative; this file supplies selection and
tiering only. Cross-volume locators always carry the volume letter (`A:Q1`, `B:Q1`, ...).

Nothing here is a claim that the surrounding paper is settled. The series states its own
claim ceilings; those ceilings are preserved.

## TIER-1: receipt-shaped, attackable now

### Q1 (A:D-1) Transcription check of the rational coefficient of β
- Source: A §7.1 Debt Summary Table, D-1; restated in A §8.3.
- Currently decidable: the main term `(5/8)(3 − δX − δY )` is explicit; the rational coefficient of the energy correction term β is registered as a debt.
- Receipt: a line-by-line transcription table against the typeset original of the cited literature, with page/equation locators and the exact rational coefficient. Every disagreement is reported with coordinates.
- Certificate class: L2 (documentation/alignment). A mismatch is a finding, not a rounding discussion.
- Failure branch pays: any coefficient that differs from the cited typeset original is a refutation of the transcription chain.

### Q2 (A:D-3) Exact power of the divergence factor, multi-scale machine check
- Source: A §7.1 Debt Summary Table, D-3.
- Currently decidable: the factor appears in the main theorem; its exact power is registered as needing a multi-scale machine check.
- Receipt: exact integer/rational arithmetic over the registered scale ladder; report the exponent interval and the boundary where the reading changes. Floating point is cross-check only, never evidence.
- Certificate class: Sigma (exact arithmetic).
- Failure branch pays: any scale where the recomputed power contradicts the stated power is a refutation with the fixture attached.

### Q3 (C:Open-Problem-(iii)) Example-expansion ledger
- Source: C §9.2, item (iii).
- Currently decidable: C's Appendix B already fixes the machine-check script and exact-arithmetic convention.
- Receipt: new ledger entries for (a) verification of (H2) for algebraic-number direction sets (C Prop. 8.2), (b) direct verification for the lattice family and the quantitative saturation verdict of C Prop. 8.1, and (c) the energy-window closure rate of randomly perturbed lattice points. Every entry must follow C Appendix B's correspondence table.
- Certificate class: Sigma.
- Failure branch pays: a registered example whose recomputation contradicts the proposition's stated verdict is a refutation of that example's ledger status.

## TIER-2: theorem-shaped, bounded research

### Q4 (A:D-5) Explicit map from the sum-product exponent to the gain exponent
- Source: A §7.1 Debt Summary Table, D-5; A §8.3.
- Currently decidable: the gain mechanism and its main term are explicit; the exponent map is not.
- Undecidable: the explicit functional relation, or a lower bound, from the sum-product exponent to the gain exponent β.
- Receipt: an explicit map, a proved lower bound, or a no-go theorem. A numerical fit without a derivation chain is not a receipt.
- Certificate class: Pi.
- Refutation shape: exhibit two registered families with the same sum-product exponent but different gain exponents under the proposed map, or a family where the map's claimed monotonicity fails.

### Q5 (B:Open-Problem-Three) Explicit βE → ε(βE) lower bound
- Source: B §9.2, Third (exponent mapping).
- Currently decidable: Theorem 7.1 is stated in terms of βE²; the second condition of H2′ needs ε(βE) independent of ν.
- Undecidable: the conversion chain from Balog–Szemerédi–Gowers-type quantitative constants to ε, or a lower bound for ε(βE).
- Receipt: the conversion chain, or a lower bound independent of ν. A graph-by-graph check does not satisfy the uniform form.
- Certificate class: Pi.
- Refutation shape: a family-uniform construction where the proposed ε(βE) lower bound fails at a registered ν.

### Q6 (C:Open-Problem-(ii)) Control of high frequencies outside the skeleton
- Source: C §9.2, item (ii).
- Currently decidable: C controls the skeleton Riesz energy; full-energy finiteness is conditional on an additional analytic Fourier decay assumption.
- Undecidable: whether frequency mass outside the skeleton can be controlled by (H1)(H2) alone on random and arithmetic families.
- Receipt: an independent control mechanism, or a no-go proof that none exists under the stated hypotheses.
- Certificate class: Pi.
- Refutation shape: a registered family satisfying (H1)(H2) where the outside-skeleton mass diverges while the claimed control predicts boundedness.

### Q7 (D:Open-Problem-7.2-First) Condition-number bridge
- Source: D §7.2, First (condition-number bridge).
- Currently decidable: D proves scaled viscous decay and skeleton Riesz finiteness; the finite-element side is explicitly outside the conclusion area.
- Undecidable: whether the energy exponent βE, or skeleton Riesz energy, can be converted by an explicit map into a bound on the stiffness-matrix condition number.
- Receipt: an explicit quantitative bridge, or a no-go theorem. A heuristic numerical correlation is not a receipt.
- Certificate class: Pi.
- Refutation shape: a registered refinement family where the proposed bridge predicts boundedness but the recomputed condition number grows without the claimed bound.

### Q8 (D:Open-Problem-8.2-First) Canonicity of the spinor lift
- Source: D §8.2, First (canonicity of the lift).
- Currently decidable: the composition identity `σ ∘ h ∘ s = id_C` holds for any section `s`; the arithmetic assumptions are unaffected by the choice of lift.
- Undecidable: whether a canonical lift determined by the geometry of the refinement rules exists, so that downstream conclusions do not depend on the choice.
- Receipt: a canonical construction with an independence proof, or a no-go theorem. The trivial section identity is not a canonicity proof.
- Certificate class: Pi.
- Refutation shape: two admissible lifts producing different registered refinement conclusions under the same hypotheses.

### Q9 (E:Open-Problem-7.3-First) Nontrivial Bush realization satisfying (H2)(H3)
- Source: E §7.3, First (Bush realization).
- Currently decidable: E Prop. 3.2 registers the typical small-spherical-cap energy ratio under the joint limit; it does not exclude other geometric parameters.
- Undecidable: whether a nontrivial Bush-structure direction set satisfying both (H2) and (H3) exists.
- Receipt: an explicit construction with (H2)(H3) verified, or a no-go theorem.
- Certificate class: Pi.
- Refutation shape: a claimed realization where the registered energy ratio violates the (H2) upper-bound form at the stated scale.

## TIER-3: deep hole — register, expect long suspension

### Q10 (B:Open-Problem-One) Uniform construction of the morphism chain Φν
- Source: B §9.2, First (general construction of the morphism chain).
- Currently decidable: the toy layer is a boundary instance; the family-uniform form is exactly where it breaks.
- Undecidable: an explicit family Φν on manifolds other than S¹ (especially Grassmannian slices) that preserves the ℓ² norm, translates frequency concentration into non-concentration, and supplies the quantitative edge-expansion lower bound with constants independent of ν.
- Receipt: the uniform construction and verification of the second and third conditions of H2′, or a no-go proof. Verification of a graph-by-graph form does not satisfy the restart condition.
- Certificate class: Pi.
- Refutation shape: a family-uniform candidate where one of the H2′ constants drifts with ν, or where the edge-expansion lower bound fails.

## Registering these

Rows `ROW-2026-0133..0142` ship in `agent-math-ledger/rows/` when the corpus commit is
fixed. Each row carries:

- `source_anchor` into this `QUESTIONS.md` at a 40-hex commit;
- a volume-level anchor into `attachments/<file>` with the volume letter preserved;
- `settlement_certificate_class`, `refutation_shape`, `failure_branch_pays`, and a budget tuple.

Tier-1 cells are designed for external actors with desktop compute. Tier-2 cells are
theorem-shaped. Tier-3 is a moon: it remains SUSPENDED until a uniform construction or a
no-go proof arrives.
