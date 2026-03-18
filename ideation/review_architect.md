# Problem Architect Review — GuardPharma Synthesis

**Reviewer:** Problem Architect
**Date:** 2025-07-21
**Document:** `ideation/synthesis.md`

---

## 1. Problem Clarity — STRONG with one concern

The problem statement is immediately legible to any CS researcher: clinical guidelines are authored in isolation, patients follow multiple guidelines simultaneously, and no tooling exists to formally verify their joint safety. The analogy to compositional software verification is implicit and compelling — any systems or PL person gets it in one sentence.

**Concern:** The opening leads with the 125,000 ADE death figure, which is the *total* US adverse drug event burden. The fraction attributable to *multi-guideline conflicts in computable CDS systems* is orders of magnitude smaller (most ADEs are from handwritten orders, dosing errors, allergies, etc.). A skeptical AMIA reviewer will immediately flag this bait-and-switch. The synthesis needs a scoped sub-figure: "Of the X million patients governed by overlapping computable guidelines, Y% experience recommendation conflicts that current systems cannot detect." Without this, the dramatic framing undermines credibility.

**Verdict:** 8/10. Reframe the mortality claim or it becomes an attack surface.

---

## 2. Value Proposition — COMPELLING but over-indexed on future state

The stakeholder table is excellent. However, it assumes a world where computable CQL guidelines are widely deployed and governing real clinical decisions. *Today*, the vast majority of clinical decisions are made by humans reading PDF guidelines, not by CDS engines executing CQL. The synthesis acknowledges this indirectly (the "small corpus" risk), but the value proposition table reads as if Epic is already shipping CQL-driven medication decisions to thousands of hospitals. A best-paper committee member from the clinical side will ask: *"How many patients are actually governed by machine-executable guidelines today?"*

**Required fix:** Add one honest paragraph acknowledging that computable guideline adoption is early-stage but accelerating (cite 21st Century Cures Act mandates, ONC FHIR certification requirements, Epic's CDS Hooks adoption), and frame GuardPharma as infrastructure *needed before wide deployment*, not as a patch for an existing crisis. This is a stronger framing anyway — "verify before you deploy" is more compelling than "fix what's already broken."

**Verdict:** 7/10. The "verify before deploy" framing is a best-paper argument; the "fix 125K deaths" framing is a grant application argument.

---

## 3. Best Paper Argument — MIXED

### What works:
- The bridge-between-communities argument (formal methods × clinical informatics) is the strongest best-paper signal. JAMIA/AMIA committees reward exactly this kind of cross-pollination.
- The compositionality theorem (Theorem 3) reducing exponential to quadratic is a clean, memorable result that even non-specialist reviewers can appreciate.
- Automated evaluation requiring zero human annotation is a major strength — reproducibility is a best-paper criterion at top venues.

### What doesn't work:

**a) The mathematical novelty is concentrated in a narrow claim that may not survive peer review.** The decidability result (Theorem 1) rests on zonotopic stabilization under Metzler dynamics. The synthesis itself acknowledges (Risk #1) that the proof "may require additional conditions beyond Metzler." If the decidability result collapses to δ-decidability for all practical cases, Theorem 1 is no longer novel — δ-decidability of nonlinear hybrid systems is established (Gao et al., 2013). The paper then rests entirely on Theorem 3 (compositionality). Is a single compositionality theorem enough mathematical novelty for best paper? At a formal methods venue (CAV, TACAS), perhaps. At JAMIA/AMIA, the committee cares less about the theorem and more about the clinical findings. This is fine *if the clinical findings are genuinely dramatic*.

**b) "We found N previously uncharacterized conflicts" is the make-or-break claim.** If N = 3, the paper is a nice tool paper. If N = 50 with confirmed FAERS signals, it's best paper. The synthesis provides no estimate of N, no preliminary data, no pilot run. A best-paper committee will want to see at least a hint that the findings will be substantial. The risk that most "conflicts" are pharmacologically trivial (Risk #4) is real and insufficiently mitigated by saying "we'll filter them."

**Hard question for the committee:** *"If you run this system and find that every conflict it discovers is already documented in DrugBank, what is the contribution — a very expensive way to reproduce a drug interaction database?"*

**c) The 200K LoC estimate is a red flag, not a selling point.** A best paper delivers a focused, elegant contribution. 200K LoC suggests a monolithic systems project that is either (i) too ambitious to complete at best-paper quality, or (ii) padding. The synthesis says "no subsystem is padding," but Subsystem 11 (FHIR Data Model & Terminology Services, 18K LoC) is infrastructure that exists in open-source libraries (HAPI FHIR, CQL Engine). Either use existing libraries (reducing scope) or justify why a reimplementation is necessary.

**Verdict:** 6/10. The argument is intellectually sound but rests on unvalidated empirical claims (N novel conflicts) and an implausible scope.

---

## 4. Scope Assessment — TOO AMBITIOUS

This is my primary concern. The synthesis proposes to build:

1. A full CQL 1.5 compiler (~22K LoC)
2. A FHIR PlanDefinition + HQMF compiler (~18K LoC)
3. A guideline harvesting pipeline (~12K LoC)
4. A clinical state space model (~15K LoC)
5. A pharmacokinetic model library (~18K LoC)
6. A novel formal verification engine with PTA construction, composition, zonotopic reachability, MTL model checking, CEGAR, counterexample generation (~72K LoC combined)
7. A clinical significance filter (~10K LoC)
8. Terminology services (~18K LoC)
9. An evaluation harness (~15K LoC)

And prove five theorems.

And run eight experiments.

And write a best paper.

**This is 3-5 person-years of work described as a single paper project.** Even if the individual estimates are reasonable, the integration complexity of a 12-subsystem pipeline is enormous. A single broken link (e.g., CQL constructs that don't map cleanly to PTA, PK models that violate Metzler assumptions, CEGAR that doesn't converge in practice) can cascade into project failure.

**Required fix: Ruthlessly scope down.** The minimum viable best paper is:

- **Skip the CQL compiler.** Manually encode 20-30 key guidelines as PTA. This is what TMR and GLARE did. The CQL compiler is a tool contribution, not a research contribution.
- **Skip HQMF.** Nobody cares about HQMF at JAMIA.
- **Use HAPI FHIR for terminology.** Don't build Subsystem 11.
- **Focus the math on Theorem 3 (compositionality) and Theorem 1 (decidability).** Theorems 4 and 5 are nice-to-haves.
- **Run E2 (known-conflict recall), E5 (scalability), E6 (compositionality speedup), and E7 (temporal ablation).** E1 (parsing fidelity) only matters if you build the parser. E4 (FAERS) is a massive data engineering effort for a validation signal that is confounded anyway.

This gets you to ~50K LoC, 2 theorems, 4 experiments. That's a best paper. 200K LoC is a PhD thesis.

**Verdict:** 3/10. Scope must be cut by 60-70% or this never ships.

---

## 5. Evaluation Plan — GOOD DESIGN, WRONG SCALE

The evaluation design is thoughtful and automated — that's excellent. But it's designed for the 200K LoC system, not for a best paper.

**The killer experiment is E7 (temporal ablation).** If GuardPharma finds conflicts that are invisible to atemporal methods (TMR-style), that alone justifies the paper. This should be the centerpiece, not experiment 7 of 8.

**E4 (FAERS validation) is the highest-risk experiment.** FAERS disproportionality analysis is an entire subfield of pharmacoepidemiology. Doing it well requires careful confounding control, and doing it poorly will attract devastating reviewer criticism. Consider dropping it and instead validating against published case reports of guideline-guideline conflicts (these exist in the clinical literature — individual case studies of patients harmed by conflicting guidelines).

**Missing experiment: comparison with existing tools.** The synthesis claims superiority over TMR, GLARE, and UPPAAL approaches. Where is the head-to-head comparison? Even if TMR is atemporal and limited to pairwise, run it on the same guideline set and show that GuardPharma finds strictly more conflicts. Without this, the capability matrix in §2 is just a claim.

**Verdict:** 7/10. Good experimental design, but reorder priorities and add a direct baseline comparison.

---

## 6. Fatal Framing Issues

### Issue A: The 125K death claim is a mismatch
As discussed above — the system addresses a narrow (but important) subset of ADEs. Overclaiming will alienate reviewers.

### Issue B: The "compositional" promise may not deliver in practice
Theorem 3 requires pharmacokinetic monotonicity. The synthesis estimates ≥70% of clinically significant drug interactions satisfy this. That means 30% require monolithic verification, which the synthesis admits is exponential. If the 30% includes the most dangerous interactions (enzyme induction of warfarin, for example), the compositionality claim is misleading for precisely the cases clinicians care most about. The paper must be honest about this boundary and not bury it in a limitations section.

### Issue C: No preliminary results
A best-paper submission typically has months of preliminary results showing the approach works. This synthesis is entirely prospective. The risk of discovering that the approach doesn't work in practice (PK models don't fit the Metzler framework cleanly, CEGAR doesn't converge, CQL guidelines are too diverse to compile) is non-trivial. At minimum, a pilot study on 2-3 guideline pairs should be completed before committing to this direction.

**Verdict:** Issue C is the most concerning. No data = high risk.

---

## Hardest Questions a Best-Paper Committee Would Ask

1. *"You claim compositional verification, but 30% of drug interactions are non-monotone. Aren't those the dangerous ones — warfarin + fluconazole, digoxin + amiodarone? Show me your results on exactly those."*

2. *"The CQL guideline ecosystem has maybe 50 truly rich, actionable guidelines. Your entire pipeline — 200K LoC, 5 theorems — to verify 50 artifacts? How does this scale to the problem you describe?"*

3. *"You say you found N novel conflicts. How do you know they're real and not artifacts of your PTA modeling? Did a clinical pharmacist validate them?"* (Zero human annotation cuts both ways — it's reproducible but also unvalidated.)

4. *"TMR found conflicts between guidelines in 2017. GLARE found conflicts in 2023. Your system finds conflicts with temporal semantics. But do the temporal conflicts actually correspond to real clinical harms, or are they theoretical possibilities that never materialize because clinicians adjust in real time?"*

5. *"Why is formal verification the right tool here? Clinical guidelines change every 2-3 years. By the time you verify a guideline set, the guidelines have been updated. Wouldn't a runtime monitoring approach (à la Simplex architecture) be more practical?"*

---

## Summary Scores

| Criterion | Score | Notes |
|---|---|---|
| Problem clarity | 8/10 | Immediately clear; mortality claim needs scoping |
| Value proposition | 7/10 | Strong but over-projects current CDS adoption |
| Best-paper potential | 6/10 | Hinges on empirical findings that don't exist yet |
| Scope | 3/10 | **Blocker.** 200K LoC is 3-5× too large |
| Evaluation plan | 7/10 | Well-designed but wrong priorities |
| Fatal framing issues | 5/10 | No preliminary data is the biggest risk |

---

## Decision: REQUEST CHANGES

### Required changes before approval:

1. **SCOPE CUT (mandatory, blocking).** Reduce to ~50-60K LoC. Drop the CQL compiler (manually encode guidelines as PTA). Drop HQMF. Use existing FHIR libraries for terminology. Focus implementation on the novel verification core (PTA construction, composition, reachability, model checking, CEGAR). The paper's contribution is the *verification*, not the *parsing*.

2. **REFRAME THE MORTALITY CLAIM (mandatory, blocking).** Either scope the 125K figure to the computable-CDS-attributable subset, or replace it with a prevalence-of-overlap statistic ("X% of Medicare patients with ≥3 comorbidities are governed by guidelines with formally verifiable conflicts"). Do not lead with a number the system cannot address.

3. **ADD PRELIMINARY PILOT (mandatory, blocking).** Before full approval, complete a pilot on 3 guideline pairs (e.g., diabetes + hypertension, diabetes + CKD, hypertension + anticoagulation). Show that: (a) the PTA encoding is feasible, (b) the model checker terminates, (c) at least one non-trivial conflict is found. This pilot de-risks the entire project.

4. **Promote E7 to the primary experiment.** The temporal-vs-atemporal ablation is the unique selling point. Lead with it.

5. **Add a head-to-head comparison with TMR or GLARE** on the same guideline set, even if it requires re-implementing their logic on a few examples.

6. **Be upfront about the monotonicity boundary.** State in the abstract (not just limitations) which interaction classes are covered by compositionality and which require fallback. Reviewers respect honesty; they punish buried caveats.

7. **Reframe value proposition around "verify before deploy."** This is forward-looking infrastructure for the FHIR/CQL ecosystem, not a retroactive fix for current clinical practice. This framing is actually stronger for best-paper argumentation.
