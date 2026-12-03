# Phase-Split Token Semantics for Context-Equivalent Drift Detection in Vaccine Refrigerators

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Anomaly Detection](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=anomaly-detection)

---

### Why We Invented This Technology
Health workers and children in low-income countries suffer when vaccine refrigerators fail silently: tens of thousands of clinic fridges serve tens of millions of infants a year, and (figures from memory, not checked in this search) roughly 14 million children already get no vaccines while a large share of cold-chain equipment in poor countries performs badly. A temperature alarm only sounds after doses are already heat- or freeze-damaged, so if nothing changes clinics keep discarding stock, cancelling sessions or unknowingly giving weakened vaccine. Two things make this newly solvable: a vendor blog (Kelsius) reports that WHO prequalification makes equipment monitoring (voltage, compressor, door, temperature) mandatory for vaccine fridges in 2026, and TimeRCD (ICML 2026, PMLR v306) showed that a time-series model pre-trained only on synthetic anomalies can detect anomalies zero-shot, often competitively with models trained per dataset. The gap is real: a November 2026 engrXiv preprint on Ghanaian clinic fridges had to validate on industrial failure records and simulation because no public vaccine-fridge failure data exists, and a July 2026 arXiv study (2607.12454) found zero-shot TimesFM unsuited to multivariate anomaly detection.

### The Innovation
## Abstract
Each vaccine refrigerator learns its own small vocabulary of compressor-cycle "words" from its first weeks of telemetry. A word's meaning is the distribution of ambient temperature, voltage and door activity under which it occurs, expressed in physical units shared by every fridge model. Hardware degradation then appears as lexical semantic change: the fridge uses hot-day words on mild days. Reading the on-phase, off-phase and start-phase vocabularies separately gives a label-free displacement, such as "behaves as if ambient were 7 °C hotter", whose pattern across phases indicates the fault class. Fleet "cognates" supply expectations for unseen climates, and impostor ranking caps alarms at repair capacity.

## Background & Prior Work
Remote temperature monitoring of WHO PQS-prequalified refrigerators mostly alarms on excursions that have already happened. Published fridge-specific learning relies on simulation or rule labels:
- CNNs trained on Simulink faults ([PMC10373581](https://pmc.ncbi.nlm.nih.gov/articles/PMC10373581/)).
- An edge classifier validated on an industrial compressor dataset ([engrXiv 8149](https://engrxiv.org/preprint/view/8149/version/10486)).
- Weakly supervised models using rule-derived labels on about 500 field units ([Research Square](https://www.researchsquare.com/article/rs-9341655/v1)).

Generic alternatives each leave a gap:
- Context-sensitive "performance fingerprints" ([KU Leuven](https://lirias.kuleuven.be/retrieve/74659d69-0c9d-41f8-9501-b6d0b1f06d36)) and conditional-divergence change detection ([Sensors 2026](https://doi.org/10.3390/s26061791)) work in raw signal space, so baselines do not transfer between models.
- Symbolic methods (SAX, grammar compression) score token rarity, not token meaning.
- [US 12173950](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12173950) estimates a "virtual ambient temperature" from off-cycle warming, but as a sensor substitute for control, never compared against measured ambient for diagnosis.

The present concept differs in three ways: the vocabulary is device-local, the meaning is defined in shared context units, and the anomaly is the disagreement between phase-specific readings and measured context.

## Competitive Landscape & Strategic Edge
Monitoring vendors (Nexleaf ColdTrace, Berlinger, Beyond Wireless) and fridge manufacturers hold telemetry in silos and ship threshold alarms. Industrial predictive-maintenance platforms assume labelled failures or long per-asset baselines.

The blind spot is the assumption that cross-device transfer must happen in signal space, through normalisation, domain adaptation or foundation models. That requires large shared datasets. Exogenous context (°C, volts, door counts) is already a common coordinate system across all models. If only the meaning of a device's private tokens is compared, no raw-signal harmonisation is needed.

The output is a displacement in physical units with a fault-class signature. A lone district technician can rank it directly, which probability scores do not allow.

## Core Concept
**Inputs.** Compartment temperature T_c, ambient T_a, mains voltage V (PV voltage for solar direct-drive units), door state, and compressor state (logged, or inferred from T_c slope sign). Sampling is ≤5 min or event-logged transitions.

**1. Utterance segmentation.** Telemetry is cut into three kinds of utterance:
- **On-phase:** compressor running.
- **Off-phase:** powered but idle.
- **Start-phase:** from power-available or thermostat call to sustained run.

Non-cycling ice-lined or solar units use fixed 60-min "cooling" and "passive" frames instead.

**2. Device-local lexica.** Each phase gets its own vocabulary, learned only from that fridge's first 14–28 days (target ≥300 utterances per phase; estimate). Feature vectors are z-scored by enrollment median/MAD and clustered with k-means:

| Lexicon | Features | Tokens (K) |
|---|---|---|
| On | log on-duration, pull-down slope (°C/h), minimum T_c | 12–24 |
| Off | log off-duration, warm-up slope | 8–16 |
| Start | start attempts, start delay | 3–6 |

An utterance farther than 3 scaled-MAD units from every centroid is a *neologism*. Because tokens are private, sensor placement, thermal mass and thermostat hysteresis need no cross-device calibration.

**3. Meaning as context distribution.** Each utterance carries a context cell c:
- T_a in 2 °C bins.
- V in 10 V bins.
- Door openings in the preceding 2 h: {0, 1–2, 3–5, ≥6}.
- Hours since power restoration: {<2, 2–8, >8}.

Counts n(w,c) with additive smoothing (λ=0.5) give the token's meaning m_w = P(c|w) and its per-axis centroid μ_w^a, where a is ambient, voltage or door.

**4. Reading and displacement.** During enrollment, a monotone map g_a is fitted for each lexicon and axis by isotonic regression of token centroid μ_w^a on measured context. In operation, each day's utterances are grouped by measured context bin b. For bins with ≥3 utterances:
- The mean reading r̄_b is inverted: ĉ_b = g_a⁻¹(r̄_b).
- The displacement is δ_b = ĉ_b − b.

The daily displacement Δ^a_phase is the utterance-weighted median of δ_b, smoothed by a 3-day rolling median. Conditioning on the measured bin removes regression-to-the-mean bias.

Δ is stated in context units, for example "on-phase reads +7 °C-equivalent". An equivalent cross-check is the frequency-weighted Jensen–Shannon divergence between enrollment and trailing-14-day m_w, which is the standard lexical semantic change statistic.

**5. Phase-split signature.** For a thermostat-cycled unit with thermal capacitance C, hysteresis ΔT_h, envelope load Q_L = UA·(T_a − T_c) plus door load, and evaporator capacity Q_e:
- t_off ≈ C·ΔT_h / Q_L
- t_on ≈ C·ΔT_h / (Q_e − Q_L)

The off-phase therefore "reads" only the envelope, and the on-phase reads capacity minus load. This gives the signature table:

| Observation | Indicated cause |
|---|---|
| Δ_on > 0, Δ_off ≈ 0 | Capacity loss: refrigerant leak, compressor wear, condenser fouling |
| Δ_off > 0 on ambient and door axes, Δ_on following | Envelope leak: door seal, or unlogged door use |
| Start lexicon reads low-voltage while measured V is normal | Start relay, capacitor or winding damage from prior voltage events |
| Equal step displacement in all lexica | Ambient sensor fault or relocation |
| Measured context shifts (door counts, voltage) with Δ ≈ 0 | Usage or power problem; route to supervisor, not technician |

**6. Cognate borrowing for unseen contexts.** Enrollment covers only part of the context space, so healthy fridges also coin new words when the hot season arrives. The fleet resolves this as follows:
- **Translation.** Token w_f of the new fridge translates to token w_g of a peer when the Bhattacharyya coefficient of their meanings over shared cells is ≥0.6.
- **Cognates.** A peer with ≥6 months of history is a cognate if ≥70% of the new fridge's token mass translates. Same model is preferred, else same refrigeration class.
- **Expected neologism rate.** For an unseen cell c*, π(c*) is the share of cognate utterances in c* whose tokens have no translation into the new fridge's lexicon.
- **Loanword admission.** Observed neologisms in c* are admitted to the lexicon, with meaning initialised from the cognate token, if their rate stays within the upper 95% binomial bound of π(c*).
- **Anomaly evidence.** Neologisms in already-covered cells (π≈0) are counted as the context-conditional neologism rate ν.
- **Commissioning check.** A new fridge with no cognates at enrollment is flagged as a probable installation fault.

Thresholds (0.6, 70%) are design defaults to be tuned in pilot.

**7. Impostor ranking and alarm budget.** This step borrows the "impostors" method of authorship verification:
- Each fridge's score is S = max(|Δ|/enrollment MAD of Δ, standardised ν).
- S is ranked against M ≥ 30 impostor fridges in the same climate and grid zone over the same calendar week: p = (1 + #{S_impostor ≥ S})/(M+1).
- A ticket requires p ≤ 0.05 on three consecutive daily evaluations and |Δ| above a floor (default 3 °C-equivalent; estimate).
- Tickets are sorted by |Δ| and truncated to the district's weekly visit capacity.

Shared heat waves, brownouts and campaign-day door traffic move all impostors together and cancel in the rank.

## Physics & Logical Feasibility
The phase split follows directly from the lumped energy balance above. At duty 0.4 (Q_L = 0.4·Q_e), a 20% capacity loss changes t_on from ∝1/0.6 to ∝1/0.4, so on-time is 50% longer with t_off unchanged. Higher ambient lengthens t_on and shortens t_off together, so the two are separable.

The algorithm uses only counting, k-means, isotonic regression and ranks. State is a sparse table of tens of kilobytes per fridge, computable on a gateway or server.

Assumptions and limits:
- Ambient and voltage channels must exist, as specified for WHO PQS equipment-monitoring devices.
- Sampling must resolve cycles. At 10–15 min logging, only frame-level tokens are available and sensitivity falls.
- Faults must evolve over days to weeks (leaks, fouling, seal wear, start-component decay). Abrupt seizure or lightning damage gives no precursor and remains with threshold alarms.

## Implementation Readiness & Key Constraints
Everything uses existing components. The roadmap, with estimated durations:
1. **Months 0–6:** open reference implementation in Python, plus a replay harness on historical telemetry from monitoring partners.
2. **Months 6–18:** shadow-mode pilot on 500–1,000 fridges across at least two climates and three models. Tickets are compared against technician findings to measure the realised false-alarm rate and lead time.
3. **Months 18–30:** integration with national cold-chain equipment inventories and ticketing.

Estimated total cost is USD 2–4 million, well below the ceiling.

Dependencies and constraints:
- Data-sharing agreements with ministries and vendors.
- Reliable device identifiers and model metadata.
- Compressor-state availability or inference quality.
- Enough cognates per model (target ≥30; estimate).

The main engineering challenge is variable-speed and solar direct-drive units. Their tokens must include speed or power, or irradiance-proxy context.

## Utility & Purpose
Slow refrigeration failures are usually noticed only when vaccines have already been exposed, and spare parts and technicians can take days to arrive. The method converts routine telemetry into a short, ranked repair list for the week. Each ticket carries a magnitude in equivalent degrees or volts and a likely fault family (capacity, envelope, electrical start, sensor, or usage), so the right parts can be sent on the first visit.

Beneficiaries are immunisation programmes, district cold-chain technicians, and blood-bank or insulin storage facilities. A new fridge is protected after two to four weeks without anyone supplying failure labels.

## Potential Applications & Impact
The same lexicon-meaning-displacement pipeline applies wherever a cycling machine responds to measurable exogenous drivers:
- Medical-grade freezers.
- Solar water pumps.
- Heat pumps.
- Oxygen concentrators.
- Telecom-site cooling.

Research uses include an open, device-agnostic benchmark format (private tokens plus public context cells). This lets operators share "meaning tables" without sharing raw telemetry, which lowers data-governance barriers. Procurement agencies could compare fridge models by how quickly their lexica drift in comparable climates, creating a field-reliability metric for prequalification feedback.

In the longer term, context-equivalent displacement could become a common severity unit for thermal equipment health. It may also seed "comparative-method" fleet analytics, in which equipment families are treated as related dialects.

## Market/Adoption Feasibility (If Applicable)
Marginal cost is negligible because no hardware is added and compute is trivial per device. Adoption hinges on monitoring vendors exposing ambient, voltage, door and compressor channels at adequate cadence.

Open publication lets any vendor or ministry embed the method without licensing. That matters for donor-funded procurement, where proprietary analytics create lock-in.

Barriers:
- Heterogeneous data formats.
- Limited connectivity; daily batch upload is sufficient.
- Technician trust. The physical-unit output and capacity-capped ticket list are designed to earn it.

Scaling improves performance, since more cognates and impostors sharpen the expectations.

## Risk & Counterarguments
- **Contaminated enrollment.** A fridge installed already faulty learns a faulty lexicon. The cognate check mitigates this but depends on fleet coverage.
- **Token granularity.** Coarse tokens may quantise small drifts below detectability. Too many tokens starve the meaning counts.
- **Confounders.** Vaccine load changes alter thermal capacitance and could mimic envelope shifts. Ambient sensors near condensers bias context.
- **Correlated failures.** Region-wide causes such as a bad refrigerant batch would be masked by impostor ranking, so absolute floors are needed.
- **Unproven lead time.** Daily scores are autocorrelated, so false-alarm rates must be measured, not assumed.
- **Governance.** Telemetry ownership and cross-border sharing require agreements, and missed-failure liability must not displace existing excursion alarms.

## Open Questions & Future Research Directions
- What minimum sampling cadence and enrollment length give stable lexica per refrigeration class?
- How should tokens and context be defined for variable-speed and solar direct-drive units?
- Can contextual sequence embeddings replace count-based meanings without losing unit interpretability?
- Can rare confirmed failures on one model be "translated" through cognate links into expected displacement signatures on another, giving optional weak supervision?
- How should stock-level records enter as context to separate load from envelope effects?
- Which sequential tests give guaranteed alarm-rate control under autocorrelation?
- Can meaning tables be exchanged in a federated way between vendors without disclosing facility-level data?

## Novelty Threshold Justification
**Medium Novelty**: a cross-domain synthesis that departs substantially from existing work.

The closest prior art:
- [US 12173950](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12173950) infers ambient from off-cycle warming, for control.
- [Context-sensitive fingerprinting](https://lirias.kuleuven.be/retrieve/74659d69-0c9d-41f8-9501-b6d0b1f06d36) and [conditional-divergence change detection](https://doi.org/10.3390/s26061791) work in signal space.
- [Lexical semantic change detection](https://arxiv.org/pdf/2005.00050) is applied to text.

The three searches found no work that:
- Defines device-private token meanings in shared physical context.
- Diagnoses by disagreement between phase-specific implied contexts and measured context.
- Admits out-of-vocabulary behaviour through fleet cognates.
- Budgets alarms by impostor rank.

Three searches cannot establish absence, so the claim is limited to this combination.

## References & Prior Art Checks
From recall (no URLs verified):
- Hamilton, Leskovec & Jurafsky, "Diachronic Word Embeddings Reveal Statistical Laws of Semantic Change", ACL 2016.
- Rapp, "Automatic Identification of Word Translations from Unrelated English and German Corpora", ACL 1999.
- Koppel & Winter, "Determining if Two Documents Are Written by the Same Author", JASIST 2014.
- Lin et al., SAX symbolic representation, DMKD 2007.
- Song et al., "Conditional Anomaly Detection", IEEE TKDE 2007.
- WHO PQS E003/E006 specifications.

**Prior art searched:**
1. Query: "vaccine refrigerator failure prediction machine learning remote temperature monitoring telemetry predictive maintenance cold chain equipment". Results used:
   - [PMC10373581](https://pmc.ncbi.nlm.nih.gov/articles/PMC10373581/)
   - [engrXiv 8149](https://engrxiv.org/preprint/view/8149/version/10486)
   - [Research Square rs-9341655](https://www.researchsquare.com/article/rs-9341655/v1)
2. Query: "lexical semantic change detection applied to sensor time series tokens anomaly detection distributional context drift equipment condition monitoring". Results used:
   - [arXiv 2005.00050](https://arxiv.org/pdf/2005.00050)
   - [KU Leuven Lirias](https://lirias.kuleuven.be/retrieve/74659d69-0c9d-41f8-9501-b6d0b1f06d36)
   - [Sensors 2026](https://doi.org/10.3390/s26061791)
   - [MORA, arXiv 2610.09473](https://arxiv.org/pdf/2610.09473) (reviewed, not relied on)
3. Query: "refrigerator fault detection inverse model "equivalent ambient temperature" OR "implied ambient temperature" OR "virtual ambient" compressor cycle on-time off-time refrigerant leak door seal". Results used:
   - [US 12173950](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12173950)
   - [ACM 10.1145/3314401](https://dl.acm.org/doi/pdf/10.1145/3314401) (reviewed)
   - [arXiv 2609.22229](https://arxiv.org/pdf/2609.22229) (reviewed)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/phase-split-token-semantics-for-context-equivalent-drift-detection-in-vaccine-refrigerators)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-phase-split-token-semantics-for-context-equivalent-drift-detection-in-vaccine-refrigerators)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-phase-split-token-semantics-for-context-equivalent-drift-detection-in-vaccine-refrigerators)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Phase-Split-Token-Semantics-for-Context-Equivalent-Drift-Detection-in-Vaccine-Refrigerators.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Phase-Split-Token-Semantics-for-Context-Equivalent-Drift-Detection-in-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Phase-Split-Token-Semantics-for-Context-Equivalent-Drift-Detection-i.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/42oawtiDFgeSC6V5lfy3luemCfv82pbte_Icn7pBGlM)
- [View Implementation Guide on Arweave](https://arweave.net/lAR0KyiOOBe-GXnhnwg99qUorC11C2s-B-YbLgxZO5k)

**Suggested Citation:**
> Unpatentable.org (2026). *Phase-Split Token Semantics for Context-Equivalent Drift Detection in Vaccine Refrigerators.* Defensive Publication Series.
> https://unpatentable.org/innovation/phase-split-token-semantics-for-context-equivalent-drift-detection-in-vaccine-refrigerators

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Anomaly Detection",
  "published": "2026-12-03",
  "arweave_main_tx": "42oawtiDFgeSC6V5lfy3luemCfv82pbte_Icn7pBGlM",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "lAR0KyiOOBe-GXnhnwg99qUorC11C2s-B-YbLgxZO5k",
  "value_unlocked": "$38B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
