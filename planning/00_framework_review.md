# PatientTriage.ai — Detailed Business Proposal
## Framework Review (Pre-Drafting Deliverable)

**Prepared for:** Accenture Innovation Challenge 2026, Problem Track 2
**Status:** Framework review only — no chapter content has been drafted yet.
**Purpose of this document:** critique the originally proposed 21-section framework, resolve
overlaps and gaps, and lock a final Table of Contents + section blueprint before writing begins.

---

## 1. Critical Review of the Proposed Framework

### 1.1 Overall assessment

The original 21-section outline covers the right *territory* — it maps cleanly onto the
hackathon's required elements (problem framing, solution design, target users, business case,
roadmap, risks) and layers in the strategically valuable extras (SWOT, techno-economic,
adoption, commercialization). The narrative spine (Problem → Gap → Solution → Usage →
Adoption → Value → Feasibility → Strategy → Evidence → Roadmap → Risk → Close) is sound and
should be kept.

The issues are not about *what* to cover — it's about **section count, page discipline, and
overlap**. Twenty-one numbered sections plus five appendices, each nominally worth 1–2 pages,
does not fit inside a 20–24 page executive-friendly document once cover, TOC, and executive
summary are counted. Several sections would also inevitably restate the same three or four
ideas (the safety floor, the RBAC/role model, the architecture, the "not clinically validated"
disclaimer) under different headings, which is exactly the "wall of repetition" the brief warns
against. The framework needs to be **tightened to ~18 core sections**, with two pairs merged
and several sections given an explicit, narrow mandate so they stop drifting into each other's
territory.

### 1.2 Redundancy risks identified in the original outline

| Risk | Sections involved | Resolution |
|---|---|---|
| Two "what is the product" chapters | 5 (Introducing PatientTriage.ai) and 6 (The Living Queue) | Keep both, but split the job cleanly: §5 = scope boundary (what it is / is not, who it serves); §6 = the mechanism only (the safety-floor + reordering idea), told once, with the hero diagram. Neither repeats the other's content. |
| Two governance chapters | 7 (Safety, Uncertainty, Clinical Governance) and 20 (Governance, Data Protection, Responsible Deployment) | Keep §7 scoped to **product-level** safety design (what the algorithm does). Merge former §20 into the risk chapter as an explicit subsection on **organizational** governance (oversight, data protection, change control). One safety story, told at two altitudes, never twice at the same altitude. |
| Three "value/impact/cost" chapters | 11 (Value Proposition), 12 (Impact & Success Measurement), 15 (Techno-Economic) | Keep all three but assign each a single question no other section answers: §9 = *why would each stakeholder care* (qualitative). §10 = *what would we measure to find out if that's true* (hypotheses framed as TO VALIDATE). §13 = *what would it cost to build/run/pilot* (cost, not price). Business model (§11 in the refined TOC) separately owns *who pays and how* (price/revenue logic). |
| Architecture repeated | 8 (Product and Workflow Design), 14 (Technical Scalability), 17 (Current Prototype and Evidence), Appendix A | Only Appendix A owns the architecture diagram/detail. §8 shows *workflow*, not architecture. §14 shows *the benchmark chart and feasibility narrative*, not the stack. §15 (former 17) is a *checklist/evidence table*, not a re-explanation of how it works. |
| Safety disclaimer repeated | Would otherwise appear in 2, 5, 7, 12, 17, 20 | State the "synthetic prototype, not clinically validated" fact **once**, prominently, in the Executive Summary's evidence legend, and once more as the header of the Current Prototype & Evidence section. Every other section may use the `[DEMONSTRATED]/[PROPOSED]/[TO VALIDATE]` tags instead of restating the disclaimer in prose. |

### 1.3 Ordering / flow assessment

The original ordering is logically sound and is kept almost unchanged. One adjustment: the
**"who would adopt/buy this"** question is best answered *before* the deep business-case
chapters (value/impact/business model), because a reader can't evaluate a value proposition
without first knowing whose value is being proposed. The original outline already does this
correctly (Part III before Part IV) — no change needed there, this is confirmed as correct, not
a fix.

### 1.4 Page-budget reality check

Twenty-one sections at an average of 1.5 pages each is already ~31.5 pages before cover,
executive summary, or appendices are added — roughly 40+ pages once appendices are included.
That is a thesis, not a proposal. The refined structure below targets:

- **Core narrative (cover → conclusion): ~24–25 pages**
- **Appendices (optional depth for technical/financial reviewers): ~4–5 pages**
- **Total physical document: ~29–30 pages**, of which the **first 24–25 pages are a complete,
  self-contained, skimmable proposal** — a reader never has to open the appendices to
  understand the pitch. Appendices exist only for someone who wants to audit the numbers.

This is the honest way to hit "approximately 20–24 pages" without either cutting required
content (techno-economic, SWOT, roadmap, risk are all explicitly requested) or padding — see
§4 for the page-by-page ledger.

### 1.5 Sections recommended for removal or merge

- **Merge Section 20 (Governance, Data Protection, Responsible Deployment) into Section 19
  (Key Risks and Mitigation)** as two clearly labeled subsections under one chapter,
  "Risk, Governance, and Responsible Deployment." Both chapters are fundamentally about *how
  we control for things going wrong*; splitting them into two top-level chapters forces an
  artificial line between "risk" and "the mechanisms that mitigate risk."
- **No section should simply be deleted outright** — SWOT, techno-economic, adoption strategy,
  and business model are all explicitly requested and each answers a question the others don't.
  The fix is scope discipline and merging near-duplicates, not deletion of substance.

### 1.6 Missing sections that would strengthen credibility

1. **Evidence-status legend** (not a full section — a half-page box inside the Executive
   Summary). Defines `[DEMONSTRATED]` / `[PROPOSED]` / `[TO VALIDATE]` once, up front, so every
   tag used later in the document is self-explanatory without re-defining it each time.
2. **"About this proposal" / team & execution-capability note** (not a full section — a short
   closing paragraph in the Executive Summary or Conclusion). A hospital innovation team or
   judge will ask "who built this and can they execute?" The strongest evidence available is
   the prototype itself (159 passing tests, 96% coverage, full RBAC + audit chain built to a
   working standard) — this should be stated plainly as a credibility signal, alongside an
   honest note on what expertise the project still needs to bring in (a clinical/ED advisory
   partner, a regulatory consultant) before a real pilot.
3. **Positioning vs. alternatives** (not a full section — a subsection inside Value
   Proposition). Judges and hospital buyers will ask "why not just use the EHR's existing ED
   module, or the whiteboard/paper tracking board, or a static early-warning score (e.g.
   NEWS2)?" A short, honest comparison closes an obvious gap without adding a new chapter.
4. **Optional glossary** (Appendix F). A hospital leadership reader should never have to guess
   what "CDM," "RBAC," or "safety floor" means — define each once, in one place, so body text
   never has to re-explain terms.

### 1.7 Overlap risk map (sections to keep an eye on while drafting)

| Watch this pair | Why they could bleed into each other | Guardrail |
|---|---|---|
| §6 Product & Workflow Design ↔ §15 Current Prototype & Evidence | Both could show the same dashboard screenshots | §6 shows screenshots *in the context of a workflow story* ("here is what a nurse sees and does"). §15 shows a *capability checklist table*, not screenshots. |
| §8 Adoption & Deployment Strategy ↔ §16 Phased Roadmap | Both are "how do we get from here to there" | §8 = organizational/change-management lens (staff trust, training, workflow integration). §16 = product/delivery lens (build milestones, technical exit criteria per phase). Explicitly cross-reference rather than repeat. |
| §9 Value Proposition ↔ §10 Impact & Success Measurement | Both talk about benefits | §9 is *qualitative and stakeholder-framed* ("why would a nurse/CMIO/CFO care"). §10 is *a measurement framework* ("what specific metric, what baseline, what pilot design would tell us if §9's hypotheses are true"). §9 never states a number; §10 owns all numbers-to-be-measured. |
| §12 Technical Scalability ↔ Appendix A/B | Both touch the architecture/benchmarks | §12 shows the *benchmark chart and a one-paragraph feasibility narrative* for a business reader. Appendix A/B hold the architecture diagram detail and benchmark methodology for a technical reviewer. |

---

## 2. Refined Table of Contents

**Front Matter**
- Cover Page
- Table of Contents
- Executive Summary *(includes the Evidence-Status Legend and a short "About This Proposal" credibility note)*

**Part I — Problem and Opportunity**
1. The Emergency Department Prioritization Challenge
2. The Operational Gap: Why Static Triage Alone Is Not Enough

**Part II — The Solution**
3. Introducing PatientTriage.ai
4. The Living Queue: "The Score Does Not Move. The Queue Does."
5. Safety, Uncertainty, and Clinical Governance (Product-Level Design)
6. Product and Workflow Design

**Part III — Users, Customers, and Adoption**
7. Target Users, Customers, and Stakeholders
8. Adoption and Deployment Strategy

**Part IV — Business Case and Impact**
9. Value Proposition *(includes Positioning vs. Alternatives)*
10. Impact Hypotheses and Success Measurement Framework
11. Business Model and Commercialization Strategy

**Part V — Techno-Economic and Strategic Analysis**
12. Technical Scalability and Deployment Feasibility
13. Techno-Economic Analysis
14. SWOT Analysis and Strategic Position

**Part VI — Execution**
15. Current Prototype and Evidence
16. Phased Product and Implementation Roadmap

**Part VII — Risk and Governance**
17. Key Risks, Governance, and Responsible Deployment
18. Conclusion: The Case for Moving Forward

**Appendices**
- A. Prototype Architecture
- B. Benchmark Methodology
- C. Cost Assumptions and Exclusions
- D. Regulatory Planning Assumptions *(US HIPAA/FDA framed as the primary jurisdiction; UK/EU noted as a portability path, consistent with this project's earlier positioning decision)*
- E. References
- F. Glossary of Terms *(optional)*

18 core sections (down from 21), 6 appendices (up from 5, all optional depth).

---

## 3. Section-by-Section Blueprint

Evidence Status legend: **D** = Demonstrated, **P** = Proposed, **V** = To Validate, **C** = Combination, **Ctx** = Context/industry framing (cite sources, no internal evidence tag applies).

| # | Section | Purpose | Reader Question It Answers | Key Content | Avoid / Repetition | Evidence Status | Recommended Visual | Pages |
|---|---|---|---|---|---|---|---|---|
| — | Cover Page | Identify the proposal, program, and team | "What am I holding?" | Title, tagline, Accenture Innovation Challenge 2026 / Track 2, author(s), date | No claims, no stats | — | Illustration (clean title treatment) | 1 |
| — | Executive Summary | Let a reader who reads nothing else still get the pitch | "Should I keep reading?" | Problem in 2–3 sentences; solution one-liner with tagline; evidence-status legend; 3–4 headline evidence stats; the ask; one-line roadmap; short credibility note | No new claims not covered later; no feature list | C | Callout / at-a-glance stat band | 2 |
| 1 | The ED Prioritization Challenge | Establish the industry-level problem | "Why does this matter at all?" | Time pressure, incomplete information, asymmetric cost of under-triage, why this is a persistent structural problem, not a one-hospital issue | No product mention yet; no invented statistics — cite Appendix E or omit | Ctx | No visual, or a simple concept illustration | 1 |
| 2 | The Operational Gap | Narrow from industry problem to the specific workflow failure this product targets | "Why doesn't the current process already handle this?" | Static, point-in-time triage vs. a continuously changing ED; what changes after the initial assessment (deterioration, new arrivals, wait time, incomplete info) | No solution detail yet — end on the gap, not the fix | Ctx | Diagram: timeline of a fixed initial score vs. evolving patient/ED state | 1.25 |
| 3 | Introducing PatientTriage.ai | Define scope precisely | "What exactly is this, and what is it not?" | Positioning statement, explicit in/out-of-scope list (not diagnostic, not ERP, not billing/procurement), the clinician-remains-decision-maker principle | No mechanism detail (belongs in §4); no screenshots (belongs in §6) | C | Diagram: scope-boundary box (in-scope / out-of-scope) | 1.25 |
| 4 | The Living Queue | Explain the one mechanism the whole product is built around | "What actually makes this different?" | Safety floors never move; CDM reorders only within a safe acuity band; new information triggers recomputation, not re-scoring of the floor | No feature list; no UI; single hero diagram carries the idea | D | Diagram: the hero mechanism diagram (floor + dynamic reordering) | 1.5 |
| 5 | Safety, Uncertainty, and Clinical Governance | Show the product-level safety design | "How do you keep this from being dangerous?" | Hard safety floors, escalation bias under uncertainty, visible confidence, missing-information surfacing, fail-safe/limited-mode behavior | No org-level governance (that's §17); state the "not clinically validated" fact once here in full, then just tag elsewhere | D | Table: safety mechanism → what it guarantees | 1.25 |
| 6 | Product and Workflow Design | Show how each role actually uses it day to day | "What does a shift with this tool look like?" | Walk through nurse / doctor / pharmacy / blood bank / admin dashboards; 1–2 real screenshots from the built prototype; override-with-reason workflow | No architecture; no permission-matrix legalese (light table only) | D | Table (role × sees/does) + screenshots | 1.75 |
| 7 | Target Users, Customers, and Stakeholders | Separate who uses it from who buys it | "Who is this actually for?" | User personas (nurse/doctor/pharmacy/blood bank/admin) vs. buyer personas (CMIO, ED director, digital transformation lead, procurement) vs. influencers (clinical safety officer, IT security) | No adoption process detail (that's §8); no value claims (that's §9) | C | Matrix: user vs. buyer vs. influencer | 1.25 |
| 8 | Adoption and Deployment Strategy | Explain how a hospital would actually take this on | "How would we roll this out without disrupting care?" | Shadow mode → assisted mode → embedded mode; training and trust-building; workflow integration points; who owns change management | No build/technical milestones (that's §16) | P | Timeline: adoption phases | 1.25 |
| 9 | Value Proposition | Make the case for why each stakeholder should care | "What's in it for me?" | Per-stakeholder value hypotheses (nurse, doctor, ED director, CFO, patient safety officer); Positioning vs. Alternatives subsection (EHR ED modules, paper/whiteboard boards, static early-warning scores) | No numbers/metrics (that's §10); no pricing (that's §11) | C | Table: stakeholder × value hypothesis × evidence status | 1.5 |
| 10 | Impact Hypotheses and Success Measurement Framework | Turn banned outcome claims into a rigorous validation plan | "How would we know if it actually works?" | Explicit hypotheses (e.g., time-to-first-review, missed-escalation rate, left-without-being-seen rate) each tagged TO VALIDATE, with proposed baseline and measurement method for a future pilot | No claim stated as already true; this section is the discipline anchor of the whole document | V | Table: hypothesis × metric × baseline needed × how measured | 1.5 |
| 11 | Business Model and Commercialization Strategy | Explain who pays, how, and why that's sustainable | "How does this become a real, funded product?" | Licensing/pricing logic options (per-bed, per-site, tiered SaaS), target buyer, sales motion (pilot → shadow → paid), path to a second and third hospital | No cost-to-deliver detail (that's §13 — this section is price/revenue, not cost) | P | Table or simple diagram: revenue model options | 1.5 |
| 12 | Technical Scalability and Deployment Feasibility | Show the system holds up computationally | "Can this actually run in a real ED?" | The three benchmark data points (20/60/180 patients, mean/P95 latency) framed explicitly as local prototype ranking benchmarks, not SLAs; brief production-scaling narrative | No architecture deep-dive (Appendix A); no cost figures (§13) | C | Chart: latency vs. patient count (mean + P95) | 1.25 |
| 13 | Techno-Economic Analysis | Show the cost picture is grounded, not hand-waved | "What would this cost to run and pilot?" | Shadow environment (~$180–650/mo), production HA (~$900–2,800/mo), 12-week pilot (~₹28–62 lakh), each explicitly labeled illustrative planning assumptions, not quotations; pointer to Appendix C for exclusions | No revenue/pricing (§11); no repeated exclusions list (state once, point to Appendix C after) | P | Table: cost tier × range × basis | 1.5 |
| 14 | SWOT Analysis and Strategic Position | Synthesize, don't introduce new claims | "What's the honest strategic picture?" | Four short bullet lists pulling only from evidence already established in §§3–13 | No new facts introduced here — pure synthesis; keep to bullets, no paragraphs | C | Matrix: 2×2 SWOT grid | 0.75 |
| 15 | Current Prototype and Evidence | Give a skeptical reader a verifiable checklist | "What has actually been built, right now?" | Capability matrix (feature × status), the "not clinically validated" statement restated in full (its second and last full statement in the document), test count (159) and coverage (96.19%), scenario/dataset description | No re-explanation of *why* each feature matters (that's §§4–6) — this is a checklist, not a narrative | D | Table: capability checklist + callout: test/coverage stats | 1.5 |
| 16 | Phased Product and Implementation Roadmap | Show a credible path from prototype to deployed product | "What happens next, and when?" | Phase 0 (current prototype) → Phase 1 (shadow pilot, one site) → Phase 2 (assisted deployment) → Phase 3 (scaled/embedded); milestones and exit criteria per phase | No change-management detail (that's §8) — this is build/delivery milestones only | P | Timeline: phased roadmap | 1.5 |
| 17 | Key Risks, Governance, and Responsible Deployment | Show the team has thought honestly about what could go wrong | "What could go wrong, and what stops it?" | Risk matrix (clinical safety, algorithmic bias, automation complacency, integration, adoption, regulatory, data privacy) each with a named mitigation; governance subsection (human-in-the-loop, RBAC, tamper-evident audit chain, model change control, incident review); jurisdiction stance (US/HIPAA + FDA CDS primary, UK/EU as portability note) with pointer to Appendix D | No re-derivation of the safety mechanism from §5 — cross-reference it | C | Table: risk × likelihood × impact × mitigation | 1.75 |
| 18 | Conclusion: The Case for Moving Forward | Close with the ask, restated plainly | "What do you want from me, specifically?" | Restate the core idea in one line, restate current evidence in one line, state the specific ask (pilot partnership / advisory support / judging outcome), contact | No new content | C | Callout: the ask | 0.75 |

**Appendices** (optional depth, not required for a first read)

| App. | Title | Content | Visual | Pages |
|---|---|---|---|---|
| A | Prototype Architecture | Service/component diagram, data flow, RBAC enforcement point | Diagram | 1.25 |
| B | Benchmark Methodology | How the 20/60/180-patient benchmarks were run, environment, caveats | Table | 0.75 |
| C | Cost Assumptions and Exclusions | Full cost basis and the explicit exclusion list (EHR integration fees, legal, taxes, devices, 24×7 staffing) | Table | 1 |
| D | Regulatory Planning Assumptions | US HIPAA Security Rule + FDA CDS guidance as primary; UK GDPR/MHRA and EU GDPR/MDR noted as a portability path, not parallel primary claims | Table | 1 |
| E | References | Any external/industry statistic used in §§1–2, properly cited | List | 0.5 |
| F | Glossary of Terms (optional) | CDM, RBAC, safety floor, acuity, confidence score, etc., defined once | List | 0.5 |

---

## 4. Final Page Allocation

| Block | Pages |
|---|---|
| Cover | 1 |
| Executive Summary | 2 |
| Part I (§§1–2) | 2.25 |
| Part II (§§3–6) | 5.75 |
| Part III (§§7–8) | 2.5 |
| Part IV (§§9–11) | 4.5 |
| Part V (§§12–14) | 3.5 |
| Part VI (§§15–16) | 3 |
| Part VII (§§17–18) | 2.5 |
| **Core narrative subtotal** | **~27** |
| Appendices A–F | ~5 |
| **Total physical document** | **~32 pages** |

**Reconciling with the "20–24 page" target:** the core narrative above (cover through
conclusion) runs to ~27 pages at the *generous* end of each section's range; tightening prose
during drafting (most 1.25–1.75 page allocations are ceilings, not targets — several sections,
especially §§1, 2, 3, 14, 18, will likely land at 0.75–1 page in practice once written tightly)
should bring the **core narrative to the requested ~24 pages**. The appendices (~5 pages) are
explicitly supplementary — a complete, self-contained proposal exists without them, and they
should be positioned that way in the document (e.g., "see Appendix C for full assumptions")
rather than as required reading. **Target: ~24 pages core + ~5 pages appendix = ~29 pages
total**, with every section written toward the low end of its range, not the high end.

---

## 5. Principles We Must Follow When Writing Each Section

1. Every benefit, outcome, or impact claim carries an explicit tag —
   `[DEMONSTRATED]` / `[PROPOSED]` / `[TO VALIDATE]`. No untagged claims about safety, outcomes,
   or savings survive a draft.
2. State the prototype's synthetic-data, not-clinically-validated status **exactly twice** in
   the whole document — once in the Executive Summary's evidence legend, once in full in
   §15 (Current Prototype and Evidence) — and use the tags everywhere else instead of restating
   it in prose.
3. No fabricated external statistics. Any industry number about EDs in general must be cited in
   Appendix E; if it can't be sourced, cut it rather than approximate it.
4. Never state as fact: clinical accuracy, reduced mortality, reduced wait time, improved
   outcomes, cost savings, ROI, regulatory compliance, clinical safety, or clinical
   effectiveness. These are only ever framed as hypotheses to validate (§10) or planning
   assumptions (§13), never as accomplished results.
5. Every cost figure is introduced once per section as an "illustrative planning assumption,
   not a quotation," and every subsequent mention in that section can drop the qualifier and
   just cite the figure — don't re-qualify every single number.
6. Every screenshot, diagram, or metric must come from the real, built prototype (the five-role
   dashboard, the real benchmark numbers, the real test/coverage counts) — never a mockup
   presented as if it were the current system.
7. Each section's first one or two sentences answer that section's designated reader question
   directly — a reader skimming just the opening lines of every section should still get the
   whole story.
8. The safety-floor mechanism, the RBAC/role model, and the system architecture are each
   explained fully in exactly one section (§4/§6, §6, Appendix A respectively) — every other
   section that touches them uses a one-line cross-reference, never a re-explanation.
9. Prefer tables over paragraphs wherever the content is enumerable (roles, risks, costs,
   hypotheses, capabilities) — reserve prose for motivation and narrative sections only
   (§§1–2, 4, 18).
10. Every risk listed in §17 pairs with a named, specific mitigation — no risk is left
    unanswered.
11. Terminology stays fixed across the whole document: always "safety floor" (never "safety
    threshold" or "hard rule"), always "CDM" (defined once, at first use, in §4), always
    "acuity" (not "severity" interchangeably).
12. No AI-hype language — "revolutionary," "game-changing," "cutting-edge," "state-of-the-art"
    are all disallowed. Credibility comes from specificity (real numbers, real screenshots,
    honest scope boundaries), not adjectives.
13. Every time adoption, users, or the business model is discussed, explicitly distinguish the
    **user** (nurse/doctor/pharmacy/blood bank/admin who operates it) from the **customer/buyer**
    (hospital leadership/procurement who funds it) — never conflate the two.
14. The regulatory jurisdiction stance is fixed and not reopened per section: **US HIPAA
    Security Rule + FDA Clinical Decision Support guidance as the primary regulatory frame**,
    with UK and EU frameworks noted once (Appendix D) as a future portability path — consistent
    with this project's existing positioning decision.

---

## Next Step

This framework is ready for approval. Once approved (as-is or with adjustments), chapters will
be drafted **one section at a time**, in the order of the refined Table of Contents (§2), with
each section's `.tex` file added under `sections/` and reviewed before being wired into
`main.tex`.
