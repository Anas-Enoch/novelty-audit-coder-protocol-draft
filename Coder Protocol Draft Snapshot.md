# Draft Prospective Specification
## External Validation of the Novelty-Audit Instrument
### Draft snapshot — 2026-08-16
### Status: DRAFT SNAPSHOT — NOT FROZEN
### Snapshot time: 2026-08-16T10:04+01:00

This record is deposited only to preserve the state of the external-coder design at this time. It does **not** freeze recruitment terms, compensation, coder eligibility, sampling, operationalizability thresholds, or any other design choice in this document. The bounded Tier-1 stopping rule is frozen separately in its own record.

## 1. Purpose

The proposed second paper will not test the retrospective claim that this project's novelty audit caused the project to contract. That is a case-study fact and cannot fail within the same project.

Instead, the primary instrument claim will be:

> Given a frozen source corpus and a frozen coding manual, independently recruited human coders can operationalize the novelty-audit instrument and reproduce its materially load-bearing occupancy judgments without inventing new rules.

This claim has three primary outcomes:

\[
\boxed{
\text{REPRODUCED}
\quad\text{or}\quad
\text{FAILED}
\quad\text{or}\quad
\text{NOT OPERATIONALIZABLE AS SPECIFIED}
}
\]

The third outcome is not treated as missing data and is not converted into ordinary disagreement after the fact.

## 2. Known protocol-history limitation

The novelty-audit instrument was not fully fixed before all historical coding began.

In particular:

1. the quantitative alias-equivalence tolerance \(\eta_c\) was introduced structurally but no numerical value was fixed at the original freeze;
2. \(\eta_c^{CK}=10^{-7}\) was instantiated only after the CK numerical pair was already known, using the pre-existing reporting resolution rather than the observed pair difference;
3. several amendments were adopted after coding had begun;
4. some later candidate residuals were recognized as post-hoc abstractions of whatever earlier searches had not occupied;
5. the original corpus was constructed by the project author using search terms selected during development rather than by an independent information specialist.

These facts must appear near the beginning of the eventual paper, not only in an amendment table.

The external-coder study therefore tests the reproducibility and operationalizability of the **final declared coding instrument conditional on the frozen corpus**, while separately stress-testing retrieval in one literature area.

No post-freeze parameter or historical coding rule may be represented as prospectively fixed.

## 4. Recruitment feasibility comes before final freeze

Before externally freezing the validation study, confirm that **two qualified human coders** are realistically available and willing to complete the task.

This feasibility check should establish only willingness, independence, eligibility, and a **prospective estimate of the number of hours each coder can commit**. Prospective coders should not inspect the validation corpus, see the author's coding, or help revise the coding rules before the final protocol is deposited.

Minimum eligibility should be specified before recruitment and should include enough statistical/methodological literacy to read the five literature areas represented in the corpus.

If two qualified human coders cannot be recruited, the primary validation study should not be run as specified. A one-coder pilot may be described as a pilot, but it cannot be substituted for the two-coder design.

If either coder withdraws or submits an incomplete coding file after coding has begun, that partial file is **excluded from the primary analysis and quarantined unchanged**. The study does not degrade to a one-coder analysis. Operationally it returns to recruitment/feasibility status until two complete independent coding files are available. If the protocol has already been externally deposited, that deposit remains part of the historical record; any replacement-coder restart must use the same frozen instrument and corpus and be versioned transparently. No primary reliability or occupancy result is computed from the abandoned partial dataset.

A language model or other automated system is **not eligible as either primary independent coder**, because the instrument itself was developed in substantive dialogue with an AI model. Any later automated-coding experiment would constitute a different study and must be labeled as such from the outset.

### Recruitment-feasibility status

Before first invitation, freeze:

- the eligible recruitment pool or sampling frame;
- the maximum number of invitations;
- the recruitment window;
- the compensation offer;
- the validation-set size and estimated time range.

If fewer than two eligible coders accept and can commit to the full task under those frozen conditions, record

\[
\boxed{\text{RECRUITMENT INFEASIBLE UNDER PRESPECIFIED CONDITIONS}}
\]

and do not run the primary validation analysis.

This is **not** coded as FAILED or NOT OPERATIONALIZABLE AS SPECIFIED, because no independent application of the instrument occurred. It is a distinct feasibility result: the instrument was not externally tested under the prespecified workload and incentive conditions.

The recruitment cap is prospectively fixed at **20 eligible invitations** over a maximum **8-week recruitment window**. Exhausting fewer than 20 invitations because the eligible pool itself is smaller must be reported as such rather than described as a 20-invitation test.

The compensation **amount/rate remains UNSET** and must be completed before recruitment. Recruitment may not begin while that field remains open.

## 5. Compensation and authorship policy

The incentive structure must be fixed **before the first recruitment invitation is sent**.

The primary coders are recruited as compensated independent assessors, not as promised co-authors.

For coding work alone:

- each coder receives the same **prespecified hourly rate**, benchmarked to the regional research-consultancy market before recruitment;
- a lump-sum honorarium is not used, because underestimating task size could create an incentive to rush;
- compensation is independent of the coding verdict, agreement with the author, and agreement with the other coder;
- time spent on a later-abandoned partial coding file is still compensated under the same prespecified terms, even though that file is excluded from the primary analysis;
- coders who consent may be acknowledged in the eventual paper;
- no authorship is promised or awarded merely for serving as a blinded coder.

If, **after the primary outcome has been frozen**, a coder makes additional intellectual contributions that independently satisfy the journal's ordinary authorship criteria, authorship may be considered on those later contributions alone. That possibility is not part of the recruitment offer and is not contingent on whether the audit reproduces.

The exact hourly rate is currently **UNSET** because no regional benchmark has yet been documented. It must be fixed from a documented benchmark before any invitation is sent.

For planning purposes, a 100-record sampled component is expected to require approximately **25--35 hours per coder**, including manual reading and coding. The invitation must disclose the actual expected range after the validation set is frozen. The paid-hours cap must be set no lower than the upper end of the disclosed range and must rise prospectively with any verdict-critical census records added beyond the 100-record sampled component. The exact cap formula and hourly rate must be frozen and included in the external registration before recruitment.

Recruitment may not begin while the hourly rate or paid-hours cap remains open.

This prevents escalation of the offer after refusals and prevents a favorable audit result from becoming a route to authorship.

## 6. Prespecified corpus-size and sampling rule

The historical literature audit itself remains a census of the completed Tier-1 search. Validation sampling, if needed, changes only what the external coders are asked to code; it does not shrink the historical search or redefine thoroughness.

The sampling rule is fixed before recruitment difficulty is observed.

Let \(N_{\mathrm{corp}}\) be the number of source records in the frozen substantive coding corpus after deduplication.

### If \(N_{\mathrm{corp}}\le120\)

Both external coders receive the full frozen corpus.

### If \(N_{\mathrm{corp}}>120\)

Use a two-component validation set:

1. **Verdict-critical census.** Include every record that, under the author's already-frozen coding, is capable of changing at least one load-bearing project-level occupancy verdict. The mechanical inclusion rule for this set must be frozen in the coding manual before the sample is drawn.
2. **General reliability sample.** From all remaining records, draw a reproducible stratified random sample of **100 records**.

The 100-record value is a prospective workload convention for this validation study, not a validated reliability standard.

The general reliability sample is stratified by:

- the five frozen literature areas; and
- the terminal screening/exclusion stage recorded in the historical audit.

Use proportional allocation across non-empty strata, with a minimum of two records per non-empty stratum where the stratum size permits. Any residual slots after minimum allocation are distributed proportionally by stratum size. The random seed and complete draw manifest are externally deposited before coder access.

The 100-record probability sample is drawn only from the **non-critical remainder**. Its operationalizability rate therefore characterizes that sampled remainder, not the full historical corpus. Because verdict-critical records are enriched for load-bearing and often borderline cases, removing them before random sampling can make the sampled remainder systematically easier to code and can therefore **understate whole-corpus operationalization difficulty**. The sampled union rate must not be labeled a corpus-wide prevalence estimate.

Verdict-critical records are handled separately as a stress-test census. This is the sharper safeguard on the difficult cases: if either coder marks a verdict-critical record UNCODABLE in a way that prevents the frozen project-level verdict from being derived, the study routes to **NOT OPERATIONALIZABLE AS SPECIFIED** regardless of the probability-sample union rate.

The paper must report the critical-census size, the sampled-remainder size, and the UNCODABLE results for each component separately.

The paper must report both the full historical corpus size and the external validation-set size.

### Task-size disclosure before invitation

No coder is approached until the frozen corpus and, if necessary, the sampled validation set exist.

Every invitation must state:

- the number of records the coder will receive;
- the number of literature areas represented;
- the expected time burden as a range;
- the fixed hourly rate and paid-hours cap;
- the withdrawal rule.

For a 100-record sampled component, the default planning estimate is **25--35 hours per coder**, including manual reading. Any verdict-critical records added beyond that component must increase the disclosed workload estimate before invitations are sent rather than being absorbed into the same nominal burden.

If the frozen validation set is judged too large to recruit against under the already-declared offer, the study does **not** redraw a smaller sample. That is a recruitment-feasibility result under the prespecified design.

## 7. Corpus and instrument freeze

Before either external coder receives substantive material:

- complete the declared Tier-1 search;
- freeze the complete candidate-source corpus, including sources later excluded;
- assign immutable source IDs;
- freeze the full audit protocol and amendment stack;
- freeze the coding manual;
- freeze a separate coder-instruction sheet;
- freeze the author's source-level coding without further changes;
- freeze the exact mapping from source-level codes to project-level occupancy outcomes;
- freeze the source-selection and exclusion-flow counts;
- archive the files and manifests with SHA-256 hashes.

The external coders must not receive only apparent hits. The supplied corpus must include records that survive and fail each screening gate.

## 8. Two independent external coders

The primary validation will use **two independent human coders**, neither of whom is the project author or the AI interlocutor.

Each coder must:

- satisfy the prespecified eligibility criteria;
- not have participated in development of the taxonomy, thresholds, prior-art judgments, or amendment history;
- be blind to the author's item-level coding and final occupancy verdicts;
- be blind to the other external coder's decisions;
- receive the same frozen protocol, amendments, coding manual, coder instructions, and source corpus;
- code independently before any disagreement discussion.

Source order will be randomized independently for each coder.

A short practice set may be used to teach the mechanics of the form. Practice items must not belong to the validation corpus and may not be selected because they mirror known borderline cases.

After coding begins, the author may answer only administrative/interface questions. Substantive classification questions are not answered before the primary coding freeze; instead, they are logged as potential operationalization failures.

## 9. Distinguishing UNRESOLVED from UNCODABLE

The instrument must distinguish two different situations.

### UNRESOLVED

The coding rule is clear, but the inspected source does not contain enough evidence to support a determinate occupancy judgment.

This is an ordinary substantive outcome.

### UNCODABLE

The source presents a situation for which the frozen coding manual does not specify a rule, contains conflicting applicable rules, or requires the coder to invent an interpretation that could affect a load-bearing occupancy judgment.

UNCODABLE is an instrument outcome.

Coders are explicitly instructed that **marking an item UNCODABLE is desired behavior when the manual is insufficient and carries no penalty**. They are not being evaluated on completion rate. Silent improvisation is a protocol violation because it hides a property of the instrument that the study is designed to measure.

Whenever a coder believes an improvised rule would be required, the coder must:

1. mark the item `UNCODABLE`;
2. identify the field(s) affected;
3. describe the missing or conflicting rule;
4. state the improvised decision the coder would have made if improvisation were permitted;
5. state whether that improvised choice would be novelty-favouring, novelty-adverse, bidirectional, or unclear.

The proposed improvised decision is logged but is **not used in the primary coding**.

## 10. Post-coding debrief for unlogged improvisation

Immediately after each coder finishes the corpus, and **before** either coder sees the author's coding, the other coder's coding, agreement statistics, or any adjudication material, conduct a short standardized debrief.

The debrief asks:

- Were there items where you made a judgment not clearly licensed by the manual but did not mark UNCODABLE?
- Were there fields where you chose between two plausible rules?
- Did you avoid asking a substantive question because you thought doing so might count against completion?
- Which items required the most interpretation beyond the written manual?

Any item identified in the debrief as requiring an unlicensed load-bearing judgment is added to that coder's **augmented UNCODABLE set** for the primary operationalizability analysis.

The contemporaneous coding file is preserved unchanged. Debrief additions are stored in a separate file with timestamps.

The debrief is a retrospective self-report and may be asymmetric: a coder who experienced the manual as frustrating may remember more unlogged improvisations than a coder who did not. Because debrief augmentation can only add items to an UNCODABLE set, this bias, if present, is conservative with respect to declaring the instrument operationalizable. The paper must therefore report the operationalizability statistics and the primary three-way outcome **both before and after debrief augmentation** so that readers can see how much work the retrospective augmentation performed.

## 11. Operationalizability statistics

Let \(U_1\) and \(U_2\) be the **augmented UNCODABLE sets** for the two coders after their blinded debriefs.

For coder \(j\),

\[
u_j = \frac{|U_j|}{N},
\]

where \(N\) is the number of source records presented for substantive coding.

The primary statistic is the **union rate**

\[
u_{\cup} = \frac{|U_1\cup U_2|}{N}.
\]

This measures the fraction of the corpus for which at least one independent coder found the written instrument insufficient.

Also report:

\[
u_{\cap} = \frac{|U_1\cap U_2|}{N}
\]

and, when \(U_1\cup U_2\neq\varnothing\), the Jaccard overlap

\[
J_U = \frac{|U_1\cap U_2|}{|U_1\cup U_2|}.
\]

These distinguish a **locatable shared gap** from **scattered coder-specific gaps**.

Examples:

- both coders mark the same 8% of records UNCODABLE: \(u_{\cup}=0.08\), high overlap — a concentrated, identifiable gap;
- each coder marks 8% but the sets are disjoint: \(u_{\cup}=0.16\), \(J_U=0\) — scattered operational failure across a much larger fraction of the corpus.

The overlap statistics are measurements, not compliance documentation.

When the \(N_{\mathrm{corp}}>120\) sampling rule is invoked, the union-rate threshold below applies to the **100-record probability-sampled non-critical component**, while the verdict-critical census has its own direct trigger. The resulting point estimate is intentionally not treated as a precise estimate of a whole-corpus rate.

## 12. Primary operationalizability threshold and sensitivity analysis

Before either external coder is recruited for substantive coding, externally register the primary convention

\[
\boxed{u_{\max}=0.10}.
\]

The primary operationalizability outcome is:

\[
u_{\cup}\ge0.10
\quad\Longrightarrow\quad
\boxed{\text{NOT OPERATIONALIZABLE AS SPECIFIED}}.
\]

The value \(0.10\) is explicitly a **prospectively chosen design convention with no independent validation behind it**. It is not presented as a psychometric standard or a theoretically privileged boundary. It is defined specifically for this **two-coder union-rate design** and is not transferable to a study with a different number of coders, because \(u_{\cup}\) mechanically depends on the number of raters.

Before either coder is recruited for substantive coding, the 10% primary convention and the 5%/15% sensitivity thresholds must be externally deposited with the rest of the protocol.

To show how much this convention affects the conclusion, the paper must report the primary three-way verdict under all three thresholds

\[
\boxed{0.05,\quad 0.10,\quad 0.15}
\]

with \(0.10\) declared in advance as the primary threshold.

Thus:

- if the verdict is unchanged at 5%, 10%, and 15%, the threshold convention did not determine the branch within that range;
- if the branch changes across these thresholds, the dependence is a substantive result and must be reported prominently.

No threshold outside this prespecified sensitivity set may be introduced to rescue the primary interpretation after coding.

## 13. Coding instrument

The external coders will apply the already-declared fields, including where applicable:

### Theoretical occupancy
- A0: theorem does not imply the technical phenomenon.
- A1: entailment occupancy.
- A2: explicit technical + methodological occupancy.
- UNRESOLVED where the evidence is insufficient for a negative verdict.

### Applied/static/directional fields
- F: fixed raw information/data budget.
- R: analyst-selectable representation/artifact family.
- V: same validator/criterion across the family.
- T: fixed external scientific target.
- G_available: validator could operationally guide representation choice.
- G_stated: such guidance is explicitly used.
- S: adverse criterion/target relation.
- E: criterion-favoured endpoint with negligible target status, where applicable.

### Static Track S fields
- S_NNS: necessary-but-not-sufficient structure.
- S_alias_frozen: quantitative aliasing, with the protocol history of \(\eta_c\) retained explicitly.
- S_recoverability: target risk/recoverability quantified, proxied, or absent.
- SEP occupancy: explicit separation between wrong-property/static failure and directional/response failure.

### Target-screen fields
- frozen D-invariant target screen;
- loose extra-representational shadow target screen.

The shadow screen is descriptive only and cannot change the frozen occupancy decision.

## 14. Load-bearing project-level targets

Before external coding begins, freeze the exact mapping from source-level codes to these project-level statuses:

1. static necessary-but-not-sufficient / criterion-target insufficiency;
2. quantitative aliasing;
3. static-versus-directional separation / repair asymmetry;
4. decision-theoretic target risk or recoverability;
5. frozen aggregation candidate;
6. frozen directional anti-calibration;
7. terminal inversion.

The later generalized conjunction

> lossy \(K_D\) + criterion on \(Y_D\) + fixed external target

is exploratory because it was not frozen historically as a single claim. It may be reported but may not support a prospectively claimed novelty null.

## 15. Primary three-way outcome

The registered primary outcome is assigned **after both blinded debriefs and before adjudication**, using the augmented UNCODABLE sets. The paper must also compute the same three-way outcome from the contemporaneous pre-debrief sets \(U^{(0)}_1,U^{(0)}_2\) at the same 5%, 10%, and 15% thresholds. The pre-debrief result is a mandatory sensitivity result and cannot replace the augmented registered primary merely because it is more favorable.

### Outcome A — NOT OPERATIONALIZABLE AS SPECIFIED

Triggered if

\[
u_{\cup}\ge0.10.
\]

No project-level occupancy verdict is promoted to the primary result by filling uncodable cells with improvised rules.

### Outcome B — REPRODUCED

Available only if \(u_{\cup}<0.10\).

REPRODUCED requires:

1. the two external coders reach the same branch of the frozen Outcome I–VI contract;
2. neither external coder differs materially from the author's frozen project-level verdict;
3. no load-bearing target changes between
   - `OCCUPIED`,
   - `PARTIAL / ENTAILMENT-OCCUPIED`,
   - `UNRESOLVED`,
   - `NO OCCUPANCY FOUND`
   in a way that changes whether a substantive novelty claim is permitted.

### Outcome C — FAILED

Available only if \(u_{\cup}<0.10\), but any reproduction requirement above fails.

FAILED includes at least two interpretable subtypes:

- **inter-coder failure**: the two external coders materially disagree with each other;
- **author-result failure**: the external coders agree materially with one another but their consensus differs from the author's frozen verdict.

No post-hoc adjudication may change the primary A/B/C classification.

The same A/B/C rule is also reported at the prespecified 5% and 15% operationalizability thresholds.

## 16. Reliability measurements

The two external coders provide the primary reliability comparison because neither participated in developing the instrument.

Report:

- raw exact agreement for every coding field;
- Cohen's \(\kappa\) for each categorical field where calculable;
- prevalence and marginal distributions alongside \(\kappa\);
- exact agreement on project-level occupancy classifications;
- source-level disagreements by field;
- the number and identity of papers whose occupancy class differs;
- \(u_1,u_2,u_{\cup},u_{\cap},J_U\) for the augmented sets;
- the corresponding \(u_{\cup}^{(0)},u_{\cap}^{(0)},J_U^{(0)}\) values for the contemporaneously logged pre-debrief sets;
- overlap and disjointness of both the raw and augmented UNCODABLE sets;
- the number and identity of records added by each debrief;
- the 95% Wilson interval for the sampled-component union rate when the 100-record sampling rule is invoked.

The author's coding is reported as a separate comparator, not as an independent rater.

No alternative reliability statistic may replace the prespecified reports merely because the observed \(\kappa\) values are inconvenient.

## 17. Adjudication

Only after the following are frozen:

- both external coding files;
- both contemporaneous UNCODABLE logs;
- both blinded debrief files;
- the augmented \(U_1,U_2\) sets;
- the author-versus-coder comparison;
- the external-coder reliability results;
- the primary A/B/C outcome at 5%, 10%, and 15%;

may the human participants review disagreements together.

The adjudicated dataset must preserve all original coding and debrief files unchanged.

For every adjudicated disagreement, classify the reason as:

- source clarification;
- coding-rule ambiguity;
- factual error;
- genuine interpretive disagreement;
- previously missing rule;
- unlogged improvisation identified at debrief.

The adjudicated dataset is for interpretation and revision of future instruments. It does not replace the primary outcome.

## 18. Retrieval is a separate instrument component

The primary external-coder test is **conditional on the author-constructed frozen corpus**.

The paper must say so explicitly.

To probe retrieval dependence rather than silently inherit it, add a separate retrieval challenge in one literature area.

### Predeclared stress-test area

Use the diagnostic-guided preprocessing/discretization area because it is the least canonically bounded of the five historical search areas and therefore provides the strongest stress test of retrieval dependence.

Before external searching begins, externally freeze:

- databases/search systems to be used;
- exact query strings;
- date of search;
- result cutoff rules;
- duplicate-removal rules;
- screening criteria.

At least one external human coder must rerun that frozen search independently and screen the returned records while blinded to which papers were in the author's original corpus.

Report:

\[
\text{original-corpus recall}
=
\frac{
\#\{\text{eligible original records recovered}\}
}{
\#\{\text{eligible original records in the stress-test area}\}
},
\]

the number of newly eligible records absent from the original corpus, and the overlap between original and external eligible sets.

If a newly retrieved paper changes a load-bearing occupancy verdict, report that as a **retrieval failure of the historical audit**, even if the coding instrument itself is reproducible conditional on the original corpus.

This retrieval challenge is prospective validation of a new search specification; it does not retroactively make the original historical search reproducible.

## 19. Rejected-proposal ledger

The audit paper must report not only adopted amendments but also substantive proposals that would have changed the framework or audit and were rejected.

A proposal enters the ledger if it would have altered any of:

- taxonomy or definition;
- occupancy rule;
- source inclusion/exclusion rule;
- numerical threshold or tolerance;
- novelty residual;
- interpretation of a case;
- eligibility of evidence.

For each proposal record:

- timestamp;
- proposal;
- proposer (author / AI interlocutor / external critic / other);
- whether relevant data or literature had already been seen;
- expected direction if adopted:
  - novelty-favouring,
  - novelty-adverse,
  - bidirectional,
  - unclear;
- disposition:
  - adopted,
  - rejected,
  - superseded,
  - unresolved;
- reason for disposition.

Known examples that must not disappear from the denominator include:

- the proposed aliasing \(\supset\) anti-calibration \(\supset\) terminal-inversion hierarchy;
- the invalid inference from an adverse pair in a larger class of channels to existence in the fixed-data post-processing subfamily;
- the claimed monotonic decrease of CK defect under refinement/coarsening;
- the proposed reuse of the Laplace likelihood-ratio statistic as a valid Gaussian control;
- proposed post-freeze distinctions rejected because they would have narrowed occupancy after coding began.

The final paper must report counts of adopted, rejected, superseded, and unresolved proposals, not only the amendment sequence that survived.

## 20. Exclusion accounting

For each Tier-1C batch report:

\[
N_0 \rightarrow N_1 \rightarrow \cdots \rightarrow N_7
\]

with paper IDs and reasons for each removal.

Report separately:

\[
r_F = 1-\frac{N_{\rm frozen-target}}{N_{\rm lossy}}
\]

and

\[
r_L = 1-\frac{N_{\rm loose-target}}{N_{\rm lossy}},
\]

plus the discordant set

\[
N_{L\setminus F}.
\]

The paper must state plainly when a frozen clause performs most of the exclusionary work, even if that clause was originally frozen for a different reason.

## 21. Empty-category rule

If a category has no non-trivial instance in the project itself, failure to find prior art for that category cannot support a substantive originality claim.

This rule applies in particular to frozen directional anti-calibration unless a non-trivial instance is established independently.

Report such cases as:

> no predecessor found within audit scope; category non-instantiated in the present project.

## 22. Interpretation

### If REPRODUCED

The result supports only the claim that the final declared instrument was operationalizable by the two external coders and that its materially load-bearing occupancy verdicts reproduced the author's frozen verdict on this corpus.

It does **not** establish:

- correctness of the coding rules;
- exhaustiveness of retrieval;
- general reliability across fields or coders;
- or novelty of any surviving scientific claim.

Agreement can be consistently wrong.

### If FAILED

The instrument was operationalizable under the primary convention but its material occupancy verdict was not reproducible across analysts.

The paper must report the failure without redefining the coding scheme and rerunning the primary analysis.

A revised instrument may be developed only as a new, explicitly post-result study.

### If NOT OPERATIONALIZABLE AS SPECIFIED

The frozen rules could not be applied to enough of the corpus without substantial improvised judgment.

This is a substantive instrument failure, not missing data.

The paper must report the uncodable union rate, overlap structure, missing-rule categories, full improvisation log, the verdict sensitivity at 5%, 10%, and 15%, and whether the branch changes when using contemporaneous pre-debrief rather than augmented UNCODABLE sets.

A revised coding manual may be developed only after this primary result is frozen and must be presented as a new instrument version.

## 23. Abstract-level limitations for the eventual paper

The eventual abstract must state, regardless of outcome:

> Agreement would establish reproducibility of coding under the tested instrument, not correctness of the novelty judgments or exhaustiveness of literature retrieval.

If retrieval is tested only in the single stress-test area, that limitation must also be stated.

If the primary branch changes between the 5%, 10%, and 15% operationalizability conventions, that threshold sensitivity must be stated in the abstract. When the 100-record sampled component is used, the paper must also state that the threshold sensitivity is descriptive because the design is not sized to discriminate precisely among 5%, 10%, and 15% uncodable rates.

## 24. External registration

This document remains an internally timestamped draft.

Before either external coder sees the validation corpus or the retrieval challenge begins, externally deposit:

- the final protocol;
- the 20-hour-per-area / 100-hour-total Tier-1 stopping rule and time-log template;
- coding manual;
- coder instructions;
- corpus manifest;
- author coding freeze;
- load-bearing source-to-outcome mapping;
- query/database specification for the retrieval challenge;
- the primary 10% convention and 5%/15% sensitivity thresholds, explicitly defined for the two-coder union-rate design;
- the incomplete-coder exclusion/restart rule;
- the fixed compensation/authorship policy, exact hourly rate, paid-hours cap, and documented regional benchmark;
- the recruitment pool/frame, **20-invitation cap**, and **8-week recruitment window**;
- the corpus-size conditional sampling rule and, if sampling is invoked, the random draw manifest;
- the primary three-way outcome rule.

Only after that deposit should the validation study be described as externally registered/preregistered. Otherwise it must be described as prospectively specified or precommitted.
