# Prior Art Audit — GuardPharma Synthesis

**Reviewer role:** Prior Art Auditor
**Document under review:** `ideation/synthesis.md`
**Date:** 2025-07-18

---

## 1. Positioning Against Named Prior Art (TMR, GLARE, UPPAAL, CAREPATH)

### TMR (Zamborlini et al.)

The synthesis's characterization is **accurate but incomplete**. TMR is correctly described as atemporal and pairwise. However, the 2024 update (Grgurić et al., "Evaluating the TMR Model for Multimorbidity Decision Support," Springer 2024) provides the first independent validation of TMR for multimorbidity and explicitly acknowledges TMR's weakness in temporal and dosage reasoning — which strengthens GuardPharma's positioning. A further 2024 extension (Ranking Transition-Based Medical Recommendations using argumentation frameworks) adds severity ranking to TMR, partially overlapping with GuardPharma's Stage 4 clinical significance filter. **The synthesis should acknowledge this TMR ranking extension** to avoid a reviewer catching it.

### GLARE/META-GLARE (Terenziani et al.)

Characterization is **fair**. GLARE does single-path execution, not exhaustive verification. No correction needed.

### UPPAAL-based studies

Characterization is **fair**. These are hand-modeled, one-off case studies. No automated parsing or composition from standard CIG formats exists.

### CAREPATH

Characterization is **fair**. CAREPATH transforms CPGs into FHIR/CDS Hooks for execution, with no verification. No correction needed.

### Missing Prior Art — CRITICAL GAPS

The synthesis **omits several systems that a knowledgeable reviewer will know**:

1. **MitPlan** (Wilk et al., Artificial Intelligence in Medicine 2021) — A planning-based approach that models clinical actions as durative planning operators to detect and mitigate concurrent guideline conflicts. MitPlan explicitly handles N-guideline interaction (not just pairwise), models action durations, and performs optimization. It is closer to GuardPharma than TMR in scope. **Must be cited and positioned against.**

2. **Asbru** (Shahar et al.) — A well-known guideline representation language with temporal and hierarchical decomposition of clinical procedures. Asbru supports formal reasoning about overlapping treatments. While old, it is canonical prior art in the CIG comparison studies and reviewers will expect to see it.

3. **PROforma** (Fox et al.) — Task-network model for encoding clinical guidelines with decision logic. Supports reasoning about conflicting recommendations.

4. **COMET / CIG comparison studies** — The CIG Comparison Study (sites.google.com/view/cigcomparisonstudy) compares Asbru, PROforma, GLARE, and others on standardized benchmarks. A reviewer who knows this literature will flag the omission.

5. **Litchfield et al., "Automated conflict resolution between multiple clinical pathways"** (Journal of Innovation in Health Informatics) — Directly addresses multi-pathway conflict resolution.

**Verdict on positioning: INCOMPLETE.** The four named systems are fairly characterized, but MitPlan and the CIG comparison ecosystem are significant omissions that a health informatics reviewer will catch.

---

## 2. PTA Formalism — Novelty Assessment

### Claim: "Timed automata with linear compartmental ODE state variables do not exist in the literature."

**Verdict: GENUINELY NOVEL (with caveats)**

The research confirms that no decidable hybrid automaton subclass in the literature specifically covers Metzler-matrix linear ODEs with interval parameters. The landscape is:

- **Timed automata (Alur-Dill):** Clocks only (ẋ = 1), reset to zero. Does not cover ODEs.
- **Rectangular/initialized rectangular automata (Henzinger et al.):** Variables evolve at constant rates per location (ẋ ∈ [a,b]). Does not cover matrix-coupled ODEs like ẋ = Mx + Bu.
- **Singular automata:** Variables evolve with state-dependent constant vectors. Undecidable for 2+ variables with non-trivial resets.
- **Weak singular hybrid automata (WSHA):** Very restricted subclass. Decidable but does not cover coupled ODE dynamics.
- **Linear hybrid automata (general ẋ = Ax + b):** Reachability is **undecidable in general**.
- **o-minimal hybrid automata:** Decidable but require o-minimal flow maps. Linear compartmental ODEs with interval parameters may not fall cleanly into this class.
- **Polyhedral hybrid automata (PHAVer, HyTech):** Use over-approximation, not exact decidability.

The Metzler restriction (all off-diagonal entries ≥ 0) is a **genuinely novel structural condition** not previously identified as a decidability boundary in the hybrid automata literature. The claim that the Metzler property plus physiological boundedness yields decidability via zonotopic stabilization is new.

**HOWEVER — major caveat:** The CORA toolbox (Althoff, TU Munich) already performs zonotopic reachability analysis for positive/Metzler linear systems within hybrid automata frameworks. CORA computes **over-approximations** (not exact decidability), but a reviewer who knows CORA will ask: "How is your zonotopic reachable-set construction different from Althoff's?" The synthesis does not mention CORA, SpaceEx, or any reachability analysis tool. **This is a significant omission.** The distinction (exact decidability theorem vs. sound over-approximation tool) must be made explicit.

Additionally, Gao et al.'s dReal work (LNCS 8803, "Model Checking Hybrid Systems") already demonstrates δ-decidability applied to biomedical/pharmacokinetic models. The synthesis acknowledges dReal as a fallback, but the δ-decidability extension for PK is **less novel than claimed** — it is an application of an existing technique to a new domain, not a new technique.

---

## 3. Compositionality Theorem — Novelty Assessment

### Claim: "Compositional verification reducing N-guideline checking to O(N²) pairwise checks under pharmacokinetic monotonicity is a new theorem."

**Verdict: INCREMENTAL (novel application of known principles)**

Compositional model checking via assume-guarantee reasoning is a well-established technique (Pnueli 1985; Clarke et al. 1989; Cobleigh et al. 2003; Giannakopoulou et al. 2005). The specific ingredients used here:

- **Monotonicity of positive/Metzler systems** enabling compositional decomposition is a known property in the control theory literature. Compositional inductive invariant inference via assume-guarantee reasoning for monotone systems has been explored (e.g., arxiv 2509.06250, 2025).
- **Assume/guarantee contracts for dynamical systems** are well-studied (Saoud et al., IFAC 2021; Pacti framework).
- The **reduction from N-ary to pairwise checking under monotonicity** is a standard consequence of the lattice structure of monotone systems — if the system preserves a componentwise order, pairwise domination implies global domination.

What is genuinely novel is the **specific instantiation** for pharmacokinetic systems: proving that Metzler PK dynamics satisfy the monotonicity condition, that clinical safety properties of interest are indeed monotone ("higher concentrations are more dangerous"), and that this enables the specific O(N²) reduction for the clinical guideline verification problem. The domain application is new; the mathematical technique is not.

A formal methods reviewer will recognize the assume-guarantee pattern and push back on claims of a "crown jewel" theorem. **The synthesis should be more honest that this is a novel application of compositional reasoning to a domain where the structural properties happen to hold, not a fundamentally new compositional verification technique.**

---

## 4. CQL Parser Claim — Novelty Assessment

### Claim: "The automated CQL-to-PTA compilation pipeline, producing verifiable formal models from standard clinical artifacts, has no precedent."

**Verdict: The CQL parser itself ALREADY EXISTS. The CQL-to-PTA compilation is GENUINELY NOVEL.**

This is a critical distinction the synthesis gets wrong or at least dangerously conflates.

**A full CQL parser already exists:**
- `cqframework/clinical_quality_language` (GitHub) — The HL7 reference implementation. Java/Kotlin, ANTLR-based. Parses CQL to ELM (Expression Logical Model). Apache 2.0 licensed. This is a production-grade, maintained parser with complete CQL 1.5 coverage.
- `cqframework/cql-execution` — JavaScript CQL execution engine.
- `cqframework/cql-engine` (merged into main repo) — Java evaluation engine.
- The CQL-to-ELM translator is available on Maven Central (`info.cqframework:cql-to-elm`).

The synthesis lists "CQL Parser & Type Checker" as Subsystem 1 (~22K LoC) and describes building it from scratch with ANTLR. **Building a new CQL parser from scratch is unnecessary and will be challenged by reviewers.** The reference implementation already exists and is the canonical tool.

**What IS novel:** Compiling CQL/ELM semantics into PTA transitions — i.e., the semantic translation from clinical decision logic to a hybrid automaton formalism. No such compilation exists. This is the actual contribution, not the parser.

**The synthesis must clearly distinguish:** (a) parsing CQL (already solved — use the reference implementation), and (b) CQL-to-PTA semantic compilation (genuinely new). Claiming the parser as a contribution will draw immediate "already exists" objections.

---

## 5. Additional Prior Art Risks

### Risk 1: CORA / SpaceEx / HyPro toolchains
These are mature, actively maintained tools for zonotopic/polyhedral reachability analysis of hybrid systems, including positive linear systems. A reviewer from the hybrid systems community will immediately ask how GuardPharma's reachability engine differs from or improves upon CORA. **Not mentioning these tools is the single biggest prior art risk in the paper.**

### Risk 2: dReal already applied to pharmacokinetics
Gao, Kong, and Clarke (LNCS 8803, 2014) explicitly demonstrate model checking of hybrid systems in biomedical applications, including drug dosing models. The δ-decidability fallback claimed as "Theorem 5" is very close to applying dReal to PK models, which has been done. The novel contribution must be sharply distinguished as exact decidability for the Metzler subclass, not δ-decidability for PK.

### Risk 3: MitPlan handles N-guideline interaction with temporal reasoning
MitPlan (Wilk et al., 2021) explicitly models action durations and mitigates N-guideline conflicts, which directly challenges the claim that "no existing system" handles N-guideline composition with temporal reasoning. MitPlan does not use formal verification (it uses AI planning), but the capability gap claimed in §2 is overstated without acknowledging it.

### Risk 4: DrugBank interaction checkers already exist commercially
Systems like Lexicomp, Clinical Pharmacology, and Micromedex already perform comprehensive drug-drug interaction checking. While these do not use formal verification of guidelines, the practical impact claim ("finds dangerous interactions nobody knew about") must be carefully scoped to distinguish formal guideline conflicts from pharmacological DDI checks.

### Risk 5: Decidability proof may not hold
The synthesis acknowledges this in Risk 1 but underestimates the technical difficulty. The claim that reachable-set zonotopes "stabilize after finitely many steps" for Metzler systems with switching (guideline transitions can reset or change medication regimens) is non-trivial. Resets that violate the Metzler monotonicity (e.g., stopping a drug, setting concentration to 0) may break the stabilization argument. The synthesis should more carefully distinguish between systems with monotone resets and systems with arbitrary resets.

---

## Novelty Verdict Summary

| # | Claim | Verdict | Explanation |
|---|-------|---------|-------------|
| 1 | PTA formalism (timed automata + Metzler ODEs) | **GENUINELY NOVEL** | No existing decidable hybrid automaton subclass covers this. But must cite CORA/SpaceEx as existing over-approximation tools for the same dynamics class. |
| 2 | Decidability of PTA reachability (Theorem 1) | **GENUINELY NOVEL (if proof holds)** | No existing decidability result for Metzler hybrid automata. High-risk: proof may require stronger conditions than stated. |
| 3 | MTL model checking for PTA (Theorem 2) | **INCREMENTAL** | Region-based MTL model checking is standard (Ouaknine-Worrell). The PK region construction is a domain-specific adaptation, not a fundamental advance. |
| 4 | Compositionality theorem (Theorem 3) | **INCREMENTAL** | Assume-guarantee reasoning + monotone systems = compositional decomposition. This is known. The domain instantiation (PK + clinical guidelines) is novel; the technique is not. |
| 5 | δ-decidability for nonlinear PK (Theorem 5) | **ALREADY EXISTS (application)** | dReal already handles nonlinear hybrid systems including biomedical models. This is applying an existing tool to PK, not a new result. |
| 6 | CQL parser | **ALREADY EXISTS** | Reference implementation at cqframework/clinical_quality_language. Do not claim as contribution. |
| 7 | CQL-to-PTA compilation pipeline | **GENUINELY NOVEL** | No tool compiles CQL/FHIR PlanDefinition into hybrid automata. This is a genuine systems contribution. |
| 8 | End-to-end system (parse → compose → verify → report) | **GENUINELY NOVEL** | No existing system combines all four stages. This is the main systems novelty. |
| 9 | Clinical significance filter | **INCREMENTAL** | Engineering integration of existing databases (DrugBank, FAERS, Beers). Useful but not novel methodology. TMR 2024 extension also adds ranking. |

---

## Decision

### **REQUEST CHANGES**

The synthesis describes a genuinely valuable and novel research program, but has prior art gaps that will cause problems at review. Required changes before approval:

### Required Changes

1. **Add MitPlan, Asbru, PROforma to the prior art positioning (§2).** MitPlan in particular handles N-guideline temporal conflict mitigation via AI planning. The capability matrix must include these systems. Explain why formal verification (exhaustive, sound) is needed beyond planning-based mitigation (heuristic, incomplete).

2. **Add CORA, SpaceEx, and HyPro to the formal methods positioning.** These tools perform zonotopic reachability for positive/Metzler systems in hybrid automata. Explain the distinction: these compute over-approximations; GuardPharma proves exact decidability for the Metzler subclass. If the decidability proof fails, the fallback is essentially what CORA already does — acknowledge this.

3. **Do not claim a CQL parser as a contribution.** Use the existing cqframework/clinical_quality_language reference implementation (Java, ANTLR, Apache 2.0). Reframe Subsystem 1 as "CQL-to-PTA Semantic Compiler" that consumes ELM (the output of the existing parser) and produces PTA transitions. Adjust LoC estimate accordingly (~22K → ~8-12K for semantic compilation only).

4. **Downgrade Theorem 5 (δ-decidability for nonlinear PK) from "novel theorem" to "novel application."** dReal's δ-decidability framework already covers this class. The contribution is the domain-specific encoding and the clinical interpretation of δ, not the decidability result itself.

5. **Temper the "crown jewel" language for the compositionality theorem (Theorem 3).** Acknowledge that assume-guarantee reasoning for monotone systems is known in the control verification literature. The novelty is the domain instantiation: proving PK dynamics satisfy the conditions and that clinical safety properties are monotone. This is genuinely valuable but should not be positioned as a new compositional verification technique.

6. **Address the reset problem in the decidability proof sketch.** Drug discontinuation (concentration → 0) is a non-monotone reset. The stabilization argument must explicitly handle this. If it cannot, the decidability result is weaker than claimed.

7. **Acknowledge the TMR 2024 ranking extension** to avoid the appearance of cherry-picking an older version of a competitor system.

### Optional Improvements

- Mention Pacti (contract-based compositional reasoning framework) as related work in the formal methods space.
- Discuss how the 200K LoC estimate changes if the CQL parser is replaced by the existing reference implementation.
- Consider whether HAPI FHIR Clinical Reasoning module could replace some of Subsystem 2 (FHIR PlanDefinition parsing).
