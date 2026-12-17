# Evidence plan: privacy impact, investigative necessity, and narrower measures

**Status: counsel working document, 17 December 2026.** This plan identifies published evidence already located and the additional evidence needed for a section 8 and section 1 challenge. No investigation-level data, provider records, affidavits or expert opinions have been collected for this project. The tables below are collection schemas, not experimental results. No external requests have been sent.

## 1. Questions the record must answer

The central comparison is between the actual interference authorized by the legislation and the additional investigative benefit attributable to that interference. Establish the ordinary commercial baseline, the change required by each obligation, and which narrower measures would substantially achieve the relevant objective. Avoid treating either sensitive metadata or operational difficulty as sufficient, by itself, to decide constitutionality.

Keep four interventions separate throughout the evidence:

| Intervention | Fact to establish | Essential comparator |
| --- | --- | --- |
| Creation | Does the obligation require generating a record that otherwise would not exist? | Existing network events and ordinary logging |
| Retention | Does it extend the life of an existing record, and for how long? | Actual deletion schedules and targeted preservation |
| Access | What can authorities obtain, query, combine or disclose? | Particularized production and provider-side filtering |
| Capability | What engineering change enables compliance? | Existing functionality and a narrower technical solution |

A provider-held collection is not necessarily a central government database. A six-month statutory ceiling is not proof that every permitted field will be retained for six months. Location updates, communication records, billing information and account identifiers need separate definitions and evidence. Counsel must reconcile this plan with the assented text and any operative regulations or orders.

## 2. Published evidence already located

### Telephone metadata: Mayer, Mutchler and Mitchell (2016)

[Evaluating the privacy properties of telephone metadata](https://pmc.ncbi.nlm.nih.gov/articles/PMC4878528/), *PNAS* 113:5536–5541, studies logs volunteered by 823 participants, comprising 251,788 calls and 1,234,231 text messages. The researchers demonstrate sensitive inferences from communication metadata and explain the implications of interconnected calling patterns. Their Android recruitment and supplementary Facebook information introduced selection and measurement limitations; the sample was not representative of the United States population.

**Status:** published methods and relevant findings reviewed; underlying participant data not acquired or independently analysed. Use this as evidence of possible sensitivity and a source of expert questions. It does not establish the prevalence, accuracy or scope of those inferences in a Canadian statutory dataset.

### Mobility uniqueness: de Montjoye and colleagues (2013)

[Unique in the Crowd: The privacy bounds of human mobility](https://www.nature.com/articles/srep01376), *Scientific Reports* 3:1376, examined fifteen months of records concerning 1.5 million individuals. At the study's hourly and antenna-level resolution, four space-time points randomly sampled in the study uniquely distinguished 95% of trajectories. The [authors' abstract and figure descriptions reproduced by PubMed](https://pubmed.ncbi.nlm.nih.gov/23524645/) explain the matching experiment and the effect of coarsening resolution.

**Status:** abstract and figure descriptions verified; underlying records not acquired and results not replicated. Uniquely selecting a trajectory is not the same as independently obtaining its user's name. The percentage is not a Canadian estimate. An expert must explain differences in logging, density, auxiliary information, resolution and observation period before applying the result here.

### Adverse operational evidence: NSICOP (2025)

The [Special Report on Lawful Access](https://nsicop-cpsnr.ca/reports/rp-2025-09-15-sr/250915_NSICOP_Lawful_access_report.pdf) reports agencies' concerns about obtaining subscriber information at paragraph 66 and about deletion before preservation at paragraph 67. Paragraph 176 and findings F5–F6 address the committee's assessment of subscriber-access impediments and unavailable metadata. Recommendation R3 calls for subscriber-information authorities and consideration of retention legislation. Paragraph 181 concerns the intelligence-and-evidence dilemma; it is not the retention pinpoint.

**Status:** relevant public passages reviewed; underlying classified material and agency records not obtained. The report is material evidence against a claim that there are no operational problems. It does not determine the constitutionality or field-specific necessity of the eventual C-22 scheme. Paragraph 171 and finding F1 also acknowledge shortcomings in systematic tracking while accepting that significant challenges exist.

### Potentially adverse empirical evidence: Maennig and Wilhelm (2026)

[Crime prevention effects of data retention policies](https://academic.oup.com/jleo/advance-article-abstract/doi/10.1093/jleo/ewag009/8484055), *Journal of Law, Economics, and Organization*, DOI 10.1093/jleo/ewag009, was published on 14 February 2026. The abstract reports delayed reductions in aggregate crime following retention obligations, with effects appearing after at least one year and associated with property crime and fraud rather than violent crime.

**Status:** publisher abstract verified; full published methods, estimates and replication materials not reviewed. Counsel should obtain the article for expert appraisal. Questions include policy comparability, measurement, causal assumptions, alternative explanations and whether the analysis separates retention from accompanying reforms. The abstract neither proves Canadian necessity nor permits a claim that retention lacks empirical support.

## 3. Investigation-gap classification

Code actual requests before drawing conclusions about which power addresses a failure. Permit multiple causes and record uncertainty.

| Observed problem | Evidence required | Relevant comparison |
| --- | --- | --- |
| Relevant data deleted before discovery | Creation, deletion and discovery dates; provider confirmation | Historical retention may add capability; later preservation cannot recover the record |
| Data survives discovery but disappears before service | Request chronology and deletion policy | Faster preservation, staffing or service arrangements |
| Provider cannot be identified | Identifier history, attempted routing and responses | Narrow confirmation with feasible prior authorization |
| Legal threshold not met | Application, refusal reasons and contemporaneous information | Standard, permissible fields and investigation-specific alternatives |
| Data exists but cannot be extracted | Technical evidence and attempted compliance | Confined capability assistance versus broader rebuilding |
| Material returned but not useful | Production, analysis and case outcome | Better filters, fewer fields or a provider-prepared report |
| Data never generated | System specification and knowledgeable witness | A retention duty alone cannot cure absence of creation |

An unsuccessful request does not establish that the missing information would have solved the case. Conversely, eventual success through another technique does not establish that the delay, expense or risk was immaterial.

## 4. Collection dictionary

Create one observation per request and data category, linked to a pseudonymous investigation identifier. Keep names and original identifying documents in counsel's controlled evidence system. Use `unknown`, `not recorded` and `not applicable` distinctly.

| Field group | Required entries |
| --- | --- |
| Provenance | Record ID; custodian; source document; version; acquisition date; authentication witness |
| Investigation | Pseudonymous case ID; jurisdiction; offence or statutory threat basis; investigative stage |
| Timeline | Event, discovery, report, provider identification, application, authorization, service and response timestamps; timezone |
| Legal instrument | Authority invoked; threshold; fields requested; duration; conditions; review or refusal reasons |
| Data meaning | Exact field name; schema; source system; meaning; granularity; timestamps; identifier reassignment rules |
| Ordinary practice | Business purpose; creation trigger; normal retention; deletion process; exceptions and backups |
| Additional obligation | Extra fields generated; additional retention; population affected; extraction changes; commencement |
| Response | Fields supplied; unavailable fields; documented explanation; response time; processing effort |
| Use and outcome | Lead, elimination, corroboration or evidence; later outcome; alternative sources; confidence in causal contribution |
| Privacy and security | Subjects represented; sensitive associations; access permissions; logging; onward disclosure; deletion controls |

For capability evidence, add architecture version, provider-held keys, pre-existing plaintext access, implementation time, affected users, consultation materials and independent technical findings. Do not conflate inability to comply with unwillingness, cost, foreign-law constraints or incomplete requests.

## 5. Collection and authentication protocol

Counsel should determine the appropriate route for each item: client disclosure, consenting provider evidence, public records, a properly scoped information request or court-supervised production. Request complete records of successes and failures within a defined period. Preserve the selection rule so an expert can assess representativeness.

Maintain an exhibit register with acquisition date, source, document version, file hash and any redaction history. Retain originals separately from working copies. Record whether a proposition comes from an operational log, a witness's recollection, an institutional assessment or an expert inference. Resolve contradictory dates and preserve contradictory accounts.

The public repository should contain analysis and appropriately cleared exhibits, not personal subscriber data or confidential investigative material. Publication decisions and evidentiary admissibility remain for counsel. A public report can identify an issue requiring evidence without proving every underlying operational assertion.

## 6. Focused witness questions

### Providers

- Which fields are actually generated, by which events, and for what business purpose? Does an idle handset create a retained location record in this system?
- When are active records and backups deleted? Can a specified record be preserved without retaining unrelated subscribers' records?
- Can the provider produce a filtered report rather than disclose all source records? What errors, expense or delay would that introduce?
- What does the challenged obligation change? Distinguish storage duration, logging, extraction interfaces and key handling. Which claimed limitations can be demonstrated from contemporaneous records?

### Police and security witnesses

- When did the information become relevant, and when could preservation first realistically have been sought? What caused each intervening delay?
- What particular missing field was useful, why, and on what evidence? How often did another source substitute, and at what documented cost or risk?
- Were applications refused because of the legal threshold, insufficient preparation, jurisdiction or an overbroad request? Supply the reasons rather than a retrospective characterization.
- What measurable additional benefit is expected from each duration and field? Which cases require data predating suspicion, and how representative are they?

### Independent technical and empirical experts

- What can the specified fields reliably reveal alone and in combination? Distinguish a plausible inference from validated identification and disclose error rates.
- Does technical architecture confine access, preserve separation between datasets and permit reliable deletion? What residual risks remain after statutory safeguards?
- Are proposed narrower measures operationally comparable? Identify implementation dependencies, lost functionality and uncertainty rather than assume equivalence.
- How transferable are the published studies? Examine population, technology, causal design and whether their outcomes answer this litigation's questions.

## 7. Analysis and counsel deliverables

Compare supported duration options field by field, using observed records rather than invented cases. Report the number of investigations for which a longer period supplies additional relevant information, the nature of its contribution, and the additional number of people and records retained. Keep descriptive counts separate from estimates of causal effects.

Evaluate combinations of narrower measures: timely preservation, existing commercial records, confined prospective powers, shorter periods, fewer fields and provider-side filtering. Identify which are existing authorities and which would require legislation. Explicitly preserve the gap involving deletion before an investigation could begin.

The evidence package should include authenticated exhibits, a reproducible chronology, field-specific baselines, adverse evidence, expert methodology, and a safeguard-to-effect table. These materials remain uncollected. The verified publications can frame requests and expert instructions; conclusions about Canadian necessity, operational equivalence and proportionality require the resulting record.
