# Math Specification Review — GuardPharma Synthesis

**Reviewer role:** Math Specification Lead
**Document reviewed:** `ideation/synthesis.md`, "New Mathematics Required" (Theorems 1–5)
**Date:** 2025-07-17

---

## Theorem-by-Theorem Verdicts

### Theorem 1: Decidability of PTA Reachability — SUSPICIOUS

**What it claims:** Reachability for PTA with Metzler-matrix ODE dynamics and interval parameters is decidable. The proof strategy: (a) reachable PK states form zonotopes, (b) zonotopes stabilize in finitely many steps via monotonicity + boundedness, (c) reduce to finite-state reachability.

**What is sound:**
- Step (a) is correct. The matrix exponential of a Metzler matrix applied to a zonotope produces a zonotope. Minkowski sums with input zonotopes preserve the zonotope class. So the reachable set at each discrete transition is indeed contained in a zonotope. No issue here.

**Where the gap is:**
- Step (b) — the "stabilization after finitely many steps" — is the crux, and it is **not convincingly argued**. Two problems:

  1. **Zonotope order growth.** Each discrete step that involves a Minkowski sum with an input set adds generators to the zonotope. After k steps, the zonotope has O(k · m) generators (where m is the input dimension). The zonotope *representation* grows without bound. You never get literal repetition of a zonotope, so "stabilization" in the timed-automata sense (where a finite region equivalence class repeats) does not happen without an explicit order-reduction scheme. If you apply order reduction (e.g., reduce to a bounding box or lower-order zonotope), you get an **over-approximation** that may converge, but then you've lost exact decidability — you have a semi-decision procedure (can prove unsafe, cannot always prove safe).

  2. **Asymptotic vs. finite convergence.** The argument is: Metzler monotonicity ⇒ reachable sets grow monotonically ⊂ ℝⁿ, and physiological boundedness ⇒ convergence. This is correct *asymptotically* — the reachable set converges to a limit set as t → ∞ when M is Hurwitz (stable). But asymptotic convergence ≠ finite stabilization. You need an explicit bound N* such that the reachable set at step N* equals the reachable set at step N*+1 (in the zonotope representation). This bound is not provided and is non-trivial to derive. Note: the analogous argument for timed automata works because clock values are bounded by constants appearing in guards, giving a finite region graph. No analogous finiteness argument is given for PK states.

- The document itself acknowledges this risk (Risk #1): "The zonotopic stabilization argument may require additional conditions beyond Metzler (e.g., asymptotic stability of M)." This is an understatement. Even with asymptotic stability, you get convergence in the limit, not finite stabilization of a symbolic representation.

**What would fix it:**
- Prove finite stabilization for a specific zonotope order-reduction scheme (e.g., interval hull). Show that the sequence of interval hulls of reachable sets converges in finitely many steps (this is plausible for stable Metzler systems with a contraction rate bound).
- Alternatively, abandon exact decidability and claim δ-decidability throughout, which is honestly what the system will use.

**Verdict: SUSPICIOUS.** The core stabilization step has an unfilled gap between asymptotic set convergence and finite symbolic stabilization. The result may be salvageable with additional work, but as stated, the proof strategy does not establish decidability.

---

### Theorem 2: MTL Model Checking for PTA — SOUND (but borderline trivial)

**What it claims:** MTL model checking for PTA is PSPACE-complete for bounded-horizon MTL.

**Assessment:**
- The "pharmacokinetic region graph" is a grid discretization of the continuous PK state at clinical thresholds. This yields a finite (enormous) graph. Model checking a finite graph for bounded temporal logic is a known problem.
- PSPACE-hardness follows immediately since PTA generalize timed automata (which have PSPACE-complete MTL model checking). PSPACE membership follows from the finite region graph construction, assuming you can show the regions define a sound bisimulation.
- **Missing detail:** The document does not argue that the threshold-based discretization is a *bisimulation* (or even a sound abstraction) with respect to MTL. This is the hard part. Between two clinical thresholds, the PK dynamics are continuous and the system can cross threshold boundaries at arbitrary times. You need to show that the region graph faithfully captures all possible threshold-crossing sequences and their timing. This is non-trivial and is the actual technical contribution — but the proof strategy says nothing about it.
- The region count of ~10¹⁵ is noted as "aggressively prunable by CEGAR." This is an empirical hope, not a theorem. The theoretical result (PSPACE-completeness) is sound in principle; the practical tractability is entirely dependent on CEGAR, which has no formal guarantees.

**Verdict: SOUND** in its high-level claim, but the actual technical content (showing the region graph is a correct abstraction) is unspecified. The PSPACE-completeness result itself is unsurprising given that PTA subsume timed automata.

---

### Theorem 3: Compositionality for Polypharmacy — LIKELY FALSE

This is the "crown jewel" and requires the most rigorous scrutiny. **It does not survive it.**

**The fundamental monotonicity confusion:**

The statement says φ is "pharmacokinetically monotone": if s satisfies φ and s' ≥ s componentwise, then s' satisfies φ, "capturing the intuition that higher drug concentrations are more dangerous."

But φ is stated as a *safety* property (something you want to hold). If φ means "concentrations are below toxic thresholds" (a safety property), then φ is **downward-closed** (lower concentrations are safer), not upward-closed. The monotonicity condition as stated has the **wrong direction** for safety properties.

If instead φ is a *danger* property ("some concentration exceeds a threshold"), then φ is upward-closed and the monotonicity condition is correct. But then the compositionality claim should be about *danger detection*, not *safety verification*. The statement conflates these, claiming an if-and-only-if reduction that cannot hold with a single monotonicity direction.

**The three-body counterexample:**

Even fixing the monotonicity direction, the pairwise-to-N reduction is **false** for any model that captures real drug-drug interactions. Consider:

- Drugs A, B, C all metabolized by CYP3A4.
- Drug B inhibits CYP3A4, reducing clearance of A. In the A+B system, A's concentration rises but stays below the toxic threshold.
- Drug C also inhibits CYP3A4, reducing clearance of A. In the A+C system, A's concentration rises but stays below the toxic threshold.
- In the B+C system, neither exceeds any threshold.
- In the A+B+C system, **both** B and C inhibit CYP3A4 simultaneously, and A's concentration exceeds the toxic threshold.

All pairwise products are safe. The triple product is unsafe. **Pairwise checking misses the three-body interaction.** This is not a pathological edge case — it is the standard pharmacological scenario of multiple CYP inhibitors compounding.

**The linearity trap:**

The document invokes the Metzler property of linear compartmental PK systems. But here is the dilemma:

1. **If the system is truly linear** (ẋ = Mx + Bu with constant M), then drug-drug interactions are just additive superposition. Compositionality is **trivially true** by linearity — you don't even need pairwise checks, individual checks suffice. The theorem adds nothing. But the model is also **too weak to capture real drug-drug interactions**, because CYP inhibition is fundamentally nonlinear (drug B's concentration modulates drug A's clearance rate: ẋ_A = -(k_A / (1 + x_B/K_i)) · x_A, which contains a bilinear x_A · x_B term).

2. **If the system captures real interactions** (nonlinear terms for CYP inhibition), then M is state-dependent, the Metzler-linear theory does not apply, and the three-body counterexample above shows compositionality fails.

There is no middle ground where the theorem is both non-trivial and correct.

**The corollary is misleading:**

"Verification of N guidelines reduces from exponential to O(N²) pairwise checks." For the linear case where this is true, the N-guideline product is already tractable by superposition (the state space doesn't actually explode because the dynamics decompose). For the nonlinear case where the state explosion is real, the reduction to pairwise checks is unsound.

**Verdict: LIKELY FALSE.** The theorem is either trivially true (linear case, where it's just superposition) or false (nonlinear case, where three-body interactions provide counterexamples). In neither case does it provide the claimed non-trivial compositionality result. This is the single most critical flaw in the mathematical specification.

---

### Theorem 4: Counterexample Minimality — SOUND (trivially true)

**What it claims:** Shortest counterexample in polynomial time (× model-checking complexity).

**Assessment:** Once you have a finite region graph (from Theorem 2), finding the shortest violating path is BFS — a textbook algorithm. This is not a theorem; it is an observation. Claiming it as "New Mathematics Required" inflates the contribution count.

**Verdict: SOUND but trivially true.** Should not be listed as a mathematical contribution. Remove from the "New Mathematics" section and mention it as a system feature.

---

### Theorem 5: Conservative Abstraction for Nonlinear PK — SOUND (standard technique)

**What it claims:** Linearization-based over-approximation of nonlinear PK dynamics preserves safety; conservatism gap bounded by O(ε · vol(Φ)).

**Assessment:**
- The approach (linearize nonlinear ODE, prove the linear system over-approximates, derive error bounds) is a **standard technique** in verified ODE integration and hybrid system abstraction. It appears in Althoff's CORA toolbox, Chen et al.'s Flow*, and many others.
- The bound O(ε · vol(Φ)) is stated informally. What measure is "conservatism gap"? Volume of the spuriously-flagged parameter set? Probability measure? This needs precise definition.
- The claim that linearization of Michaelis-Menten dynamics yields a Metzler system is plausible (the Jacobian of a positive system at a positive equilibrium is Metzler), but should be stated as a lemma with conditions.

**Verdict: SOUND** in principle but not novel. This is an application of known abstraction techniques to pharmacokinetics. Fine as a technical component; should not be oversold as "new mathematics."

---

## δ-Decidability Fallback

**Assessment:** The δ-decidability approach (dReal-style) is well-established and correctly cited. The specification that δ < minimum pharmacologically meaningful concentration difference is clinically sensible and gives the result practical meaning.

**Concern:** δ-decidability for ODE-augmented hybrid systems is **doubly exponential** in the number of continuous variables in the worst case (Gao et al. 2013). For 5 interacting drugs (5+ ODE variables plus clock variables), the practical runtime may be prohibitive. The document's claim that this runs on a laptop in <60s for 20 guidelines needs empirical validation and should not be assumed.

**Verdict:** Properly specified as a theoretical fallback. Practical feasibility is an open empirical question.

---

## Is the Math Load-Bearing or Decorative?

**Assessment: Mixed — partially load-bearing, partially decorative.**

**Load-bearing components:**
- Decidability/δ-decidability (Theorem 1 + fallback): Without this, the verifier may not terminate. This is genuinely needed for a sound tool.
- The PTA formalism itself: Encoding PK dynamics in automata requires the mathematical framework. Without it, you're doing simulation, not verification.

**Decorative components:**
- Theorem 3 (compositionality): As argued above, this is either trivially true or likely false. The system will in practice rely on CEGAR-based monolithic verification for interesting cases. The "O(N²) speedup" will not materialize for interactions that actually matter.
- Theorem 4 (counterexample minimality): BFS on a graph. Not mathematics.
- Theorem 5 (conservative abstraction): Standard technique, not novel math.

**The honest picture:** The system's practical power comes from (a) the engineering of the CQL→PTA pipeline, (b) CEGAR heuristics for managing state explosion, (c) the clinical significance filter using existing databases, and (d) the δ-decidability fallback for soundness. The "novel theorems" (especially Theorem 3) are the weakest part, not the strongest. The system would work essentially as well with δ-decidability + CEGAR + clinical heuristics, without the claimed exact decidability or compositionality results.

---

## Summary Table

| Theorem | Verdict | Key Issue |
|---------|---------|-----------|
| Thm 1 (Decidability) | **SUSPICIOUS** | Zonotope stabilization gap: asymptotic convergence ≠ finite stabilization |
| Thm 2 (MTL PSPACE) | **SOUND** | Correct but unsurprising; bisimulation proof unspecified |
| Thm 3 (Compositionality) | **LIKELY FALSE** | Wrong monotonicity direction; three-body counterexample; linearity trap |
| Thm 4 (Counterexample) | **SOUND** | Trivially true (BFS); not a contribution |
| Thm 5 (Abstraction) | **SOUND** | Standard technique; not novel |
| δ-decidability | **SOUND** | Properly specified; practical runtime is open |

---

## Decision: REQUEST CHANGES

### Required changes before approval:

1. **Theorem 3 must be withdrawn or fundamentally reworked.** The pairwise compositionality claim fails for three-body interactions under any model expressive enough to capture real drug-drug interactions (CYP inhibition). Either:
   - (a) Restrict the theorem to truly linear systems and acknowledge it is superposition (trivial), OR
   - (b) Reformulate: prove a *bounded compositionality* result where the N-guideline worst case is bounded by a function of pairwise worst cases plus an explicit three-body (and higher) interaction error term, OR
   - (c) Replace with a different scalability strategy (e.g., assume-guarantee reasoning, abstraction-based compositional verification à la Henzinger et al.) that does not make false pairwise-sufficiency claims.

2. **Theorem 1's stabilization argument must be completed or downgraded.** Either:
   - (a) Provide an explicit zonotope order-reduction scheme and prove it converges in finitely many steps for stable Metzler systems, with a constructive bound on the number of steps, OR
   - (b) State the result as δ-decidability (not exact decidability) for the Metzler case, which is still a meaningful contribution and avoids the stabilization gap.

3. **Theorem 4 must be removed from "New Mathematics Required."** It is BFS on a finite graph. Mention it as a system feature in the implementation section.

4. **Fix the monotonicity direction in the Theorem 3 statement** (if the theorem is retained in some form). Safety properties are downward-closed in concentration, not upward-closed.

5. **Honestly characterize the linearity limitation.** The Metzler-linear PK model cannot capture the drug-drug interactions (CYP inhibition, enzyme induction) that are the whole point of the system. The nonlinear PK models where interesting interactions live are outside the scope of the exact decidability and compositionality results. The paper must not claim that the linear-case theorems apply to the nonlinear interactions that drive the clinical value.

6. **Add a precise statement of when δ-decidability is the actual verification path** (answer: almost always for interesting drug interactions) and give worst-case complexity bounds for the expected problem sizes.

### Advisory (non-blocking):

- Theorem 5 should be presented as "application of known abstraction techniques" rather than "new mathematics."
- The CEGAR termination claim ("CEGAR must be proven terminating" in subsystem 8) is almost certainly false in general — CEGAR for hybrid systems does not always terminate. Be precise about when termination is guaranteed vs. when it is a heuristic.
- The evaluation target of "20 guidelines in <60s" (E5) should be flagged as aspirational until the compositionality question is resolved, since without Theorem 3 the scalability story changes fundamentally.
