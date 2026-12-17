# Evidence plan | Testing privacy cost and investigative benefit

**17 December 2026.** This project has no claimant, demand, provider dataset, classified record, sworn evidence or independent expert opinion. No requests for private records have been sent. The [legislative check](00-legislative-status.md) and publications below are the starting material. Every proposed comparison is unperformed.

## 1. What can be established now?

| Status | Material | What still needs proof |
| --- | --- | --- |
| Confirmed public record | Assent and chapter, the bilingual House bill, Senate changes and final votes, Public Safety’s timing description, C-16’s assented text | Recheck every locator, form and deadline against both versions of chapter 34. Obtain operative instruments and their dates. |
| Published observations | Examples of inference from telephone and mobility records, agency reports of missed information, European policy estimates | Transferability to the specific Canadian field, provider, population, authority and period. |
| Proposed legal inferences | A confirmation can resolve anonymity. Compulsory retention can impose state control. Certain technical processes could interfere with private information. | Establish each premise for the claimant. State what the result would be without the challenged power. |
| Unknown operational facts | Scope, prevalence, effectiveness, errors and actual safeguards in use | Evidence from providers, decision-makers, rights-holders, investigators and independent experts, including adverse examples. |

For each service, separate **creation** of an event record, **retention** beyond business need, **capability** to extract it, and **access** or onward disclosure. Record the legal and technical trigger for each. A service can add capability without creating data, or retain data without anyone requesting it.

## 2. Evidence on both sides

### How much can metadata reveal?

[Mayer, Mutchler and Mitchell, PNAS (2016), methods and results](https://pmc.ncbi.nlm.nih.gov/articles/PMC4878528/) used Android records volunteered by 823 participants covering 251,788 calls and 1,234,231 texts. Sensitive inferences were possible. Recruitment, demographics, auxiliary information and the population of contacts matter. The study cannot establish the frequency of such inferences for Canadian providers.

[De Montjoye et al., *Scientific Reports* (2013), abstract, results and Fig. 1](https://www.nature.com/articles/srep01376) studied 15 months of traces from 1.5 million people. At the study’s hourly and antenna-level resolution, four randomly sampled space-time points uniquely distinguished 95% of trajectories. Uniqueness within the sample does not supply a name. First establish that the actual scheme retains comparable events, timestamps and precision. Both articles were consulted in full-text form for these points. Neither dataset was acquired or replicated.

### Why the Crown may need more

[NSICOP, *Special Report on Lawful Access* (2025)](https://nsicop-cpsnr.ca/reports/rp-2025-09-15-sr/250915_NSICOP_Lawful_access_report.pdf), paras 66–67, 169–72, 176, findings F1, F2, F5–F6 and recommendation R3, reports effort and delay identifying or eliminating targets, deletion before preservation, high volumes of irrelevant material and genuine technical obstacles. The committee accepted substantial difficulties despite gaps in systematic tracking. It recommended subscriber authorities and consideration of retention legislation. It also cautioned that metadata may not replace content. These are public institutional findings and agency accounts. No access to the underlying classified files is claimed. Check ordinary police cases separately from the national-security examples.

**Published article.** [Maennig and Wilhelm, *Crime prevention effects of data retention policies*, 14 February 2026](https://doi.org/10.1093/jleo/ewag009). The [publisher-deposited abstract](https://api.crossref.org/works/10.1093/jleo/ewag009) reports delayed reductions in aggregate crime, likely driven by property crime and fraud, without a corresponding violent-crime effect. The final journal PDF was inaccessible. The reported lag of at least a year concerns time **after policy adoption**. It does not identify how many months a record must be held.

**Earlier study version.** The [authors’ HCED 74 paper, October 2023](https://www.hced.uni-hamburg.de/WorkingPapers/HCED-074.pdf), §§ 2.2–4.2, Table 4, Figs. 1–2 and conclusion, was available in full. It uses an unbalanced 2000–19 panel of 147 regions in 12 European countries, staggered adoption and a cancellation comparison. It reports a reduction of 8.3% after two years and 9.7% after three (printed p. 14). Attribute these numbers **only to that version**. It flags a pre-trend problem for violent crime in the cancellation analysis (p. 17) and limited cybercrime coverage (pp. 20–21).

**Expert instructions.** Compare the final sample, methods and estimates to the working paper before relying on any number. Inspect policy bundles, reporting changes, other policing reforms, pre-trends and whether a few countries drive results. Figures 1–2 describe regional clustering. Test sensitivity to dependence within countries where policy changed nationally and to inference with few countries. Separate deterrence, reporting and case clearance. A genuine aggregate policy effect could be important even where few individual requests succeed. It cannot alone select Canadian fields or justify the longest interval.

## 3. Investigation-gap classification

Code actual requests before drawing conclusions about which power addresses a failure. Permit multiple causes and record uncertainty.

| Observed problem | Evidence required | Relevant comparison |
| --- | --- | --- |
| Relevant data deleted before discovery | Creation, deletion and discovery dates, provider confirmation | Historical retention may help. Later preservation cannot recover the record. |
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
| Provenance | Record ID, custodian, source document, version, acquisition date, authentication witness |
| Investigation | Pseudonymous case ID, jurisdiction, offence or statutory threat basis, investigative stage |
| Timeline | Event, discovery, report, provider identification, application, authorization, service and response timestamps, timezone |
| Legal instrument | Authority invoked, threshold, fields requested, duration, conditions, review or refusal reasons |
| Data meaning | Exact field name, schema, source system, meaning, granularity, timestamps, identifier reassignment rules |
| Ordinary practice | Business purpose, creation trigger, normal retention, deletion process, exceptions and backups |
| Additional obligation | Extra fields generated, additional retention, population affected, extraction changes, commencement |
| Response | Fields supplied, unavailable fields, documented explanation, response time, processing effort |
| Use and outcome | Lead, elimination, corroboration or evidence, later outcome, alternative sources, confidence in causal contribution |
| Privacy and security | Subjects represented, sensitive associations, access permissions, logging, onward disclosure, deletion controls |

For capability evidence, add architecture version, provider-held keys, pre-existing plaintext access, implementation time, affected users, consultation materials and independent technical findings. Do not conflate inability to comply with unwillingness, cost, foreign-law constraints or incomplete requests.

## 5. Collection and authentication protocol

Counsel should determine the appropriate route for each item, including client disclosure, consenting provider evidence, public records, a properly scoped information request or court-supervised production. Request complete records of successes and failures within a defined period. Preserve the selection rule so an expert can assess representativeness.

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

## 7. Comparisons to run before drafting findings

Predefine the study period, provider and offence strata, exclusion reasons and outcome rules. Seek every eligible investigation in a defined sampling frame, including cases with no application, negative responses, refusals and abandoned files. Never mix pre-commencement experiences with actual uses of the new powers. Before operation, label simulations and comparisons with older processes as such.

| Power | Paired comparison and unit | Results to report and adverse test |
| --- | --- | --- |
| Confirmation | Per investigation and carrier, reconstruct routing, repeat queries, alternatives, secrecy and time from first available grounds to response. Compare a bounded judicial process under realistic staffing. | Time distribution including urgent tail, false associations, relationships learned, unnecessary carriers contacted, provider reviews, dropped leads. A genuine delay costing critical evidence favours the Crown. |
| Subscriber match | Independent reviewers assess the same pre-request file without seeing the return. Classify likely eligibility under s. 487.014, a constrained first match and the challenged order. Separate s. 487.11(b) uses. | Report disagreement and uncertainty. Count validated identifications, innocent eliminations, failures, wrong matches, sensitive links and extra preliminary searches. Review urgency, alternate access time and subsequent oversight. |
| Retention | Per field and service, compare business expiry with realistic preservation and multiple shorter windows up to the instrument’s limit. Model the start of the retention clock explicitly. | Count cases gaining a usable record, demonstrated contribution, extra people exposed and additional record-days. Test for irreplaceable delayed reports and for records that predate every proposed window. |
| Capability | Per authorized request, compare existing functionality, limited provider export and mandated change on representative workloads with synthetic test material. | Compare successful lawful completions, time, errors, overproduction, spillover to non-targets, audit coverage and rollback. Test the possibility that the mandate **reduces** disclosure. |

**Retention calculation.** Let E be ordinary expiry, P the earliest feasible lawful preservation time and R the expiry under a candidate rule, all for the same record. If E ≤ P < R, the candidate may close a historical gap. Confirm clock precision, actual generation, ability to identify the provider, eligibility, retrieval and usefulness. If P < E, first test delay after eligibility. If R ≤ P, that candidate does not cure the loss. Unknown times remain unknown. Never impute success to unavailable data. Compare incremental record-days using the positive part of R minus E, measured in days, without counting the same record again for each investigation.

**Sensitivity and privacy.** Stratify by provider size, service, severity, reporting delay and jurisdiction. Distinguish late discovery from slow processing. Report numerators, denominators, missingness, ranges under plausible missing-data assumptions and small-cell suppression. Measure non-requested populations from provider-level aggregates. Deduplicate people only where lawful and technically justified. Avoid treating devices as people. Keep a separate qualitative review of rare, severe harms and benefits.

## 8. Evidence package for counsel

1. Authenticate the full chapter and instruments. Include class designations, dates, exemption files, the Minister’s reasons, provider submissions, advisory material, Commissioner decision, inspection records and disclosure decisions where lawfully available. Explain each gap, including lawful redactions.
2. Build a chronology from the actual demand, sworn information, judicial conditions, review notices, response, later orders and use or destruction. Preserve exculpatory material. Ask for protected handling where a record cannot safely be made public.
3. Provide a table for each safeguard showing what it prevented, what it missed and how the comparison was measured. Pair a provider witness with an investigator and an independent reviewer. Preserve disagreements.
4. For each proposed factum paragraph, supply the exhibit, pinpoint, inference, strongest contrary observation and any unresolved alternative explanation. Withdraw claims of incremental harm where the baseline is indistinguishable. Revisit any narrower design that demonstrably loses critical functionality.
