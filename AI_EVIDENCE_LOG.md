# Urban Company — AI Evidence Log

**Consumer Growth | Discovery Engine V2.1 | 1 December 2026**

[Open live Discovery Engine](https://urban-company-discovery-v2.streamlit.app/) · [Repository and code (V2)](https://github.com/Chethan-Sathya/urban-company-repeat-discovery-engine/tree/v2)

This document is the consolidated AI Evidence Log for the product management assignment. It records the sources, volume, original 20-item reference set, raw AI agreement, failures and human corrections. It is a technical evidence record, not a validated customer-retention study.

## 1. Sources and volume analysed

| Stage | Count | Treatment |
|---|---:|---|
| Collected public evidence candidates | 108 | Initial discovery inventory |
| Duplicate Reddit-thread entries excluded | 5 | Conservative thread-level deduplication |
| App reviews excluded | 6 | Individual source URLs were not traceable |
| Screened candidates | 97 | 37 Reddit, 54 Trustpilot, 6 consumer complaints |
| Approved and classified | 52 | 29 Reddit, 17 Trustpilot, 6 consumer complaints |
| Pending / hold | 40 / 5 | Excluded from approved analysis |

The unit of evidence is a source-linked observation, not necessarily a unique customer. Approval uses evidence records, URLs, review decisions and limitations. The sample is complaint-heavy and non-representative; public claims are reported experiences, not independently proven facts. No survey contact information, API keys or private booking records are included.

Workflow: collect and paraphrase → screen and deduplicate → review and approve → classify using Groq structured inference (openai/gpt-oss-20b, classifier V2.1) → compare raw labels against references → save human corrections separately → map research questions. Eight revised research answers and 159 mappings are available in the live app. Their interpretation review is AI-assisted; independent human sign-off and primary validation remain pending.

## 2. Original Golden Set (20 records)

**Labelling provenance:** These are the original saved reference labels from the AI-assisted, human-reviewed Golden Set. The reference column is named `manual_label` in the evaluation export, but the workflow was not an independently hand-labelled blind exercise. Do not claim otherwise. A strictly independent manually labelled set would require a fresh human-only labelling exercise before viewing model predictions.

The following table preserves the 20 original saved reference labels and V2.1 raw model labels. Observations are saved paraphrases, not quotations. Agreement is exact primary-theme equality before corrections. All 20 were successfully classified; 13 matched and seven did not.

| ID / source | Observation (saved paraphrase) | Human-reviewed reference | Raw AI label | Result |
|---|---|---|---|---|
| [UE001](https://www.reddit.com/r/bengaluru_speaks/comments/1wg2iep/is_ac_servicing_through_urban_company_nobroker/) | After mixed experiences with local AC technicians, the poster compares Urban Company and NoBroker and asks about repair recommendations and technician consistency. | Provider choice confidence | Provider choice confidence | Match |
| [UE002](https://www.reddit.com/r/GatedCommunitiesIndia/comments/1xhm2k0/urgent_plumbing_help_before_our_diwali_party/) | Before a Diwali gathering, the poster seeks urgent plumbing help and compares UC, local plumbers and NoBroker based on timeliness and scope of charges. | Provider choice confidence | Provider choice confidence | Match |
| [UE003](https://www.reddit.com/r/kolkata/comments/1wsc7pc/can_urbanclap_or_any_other_services_will_be_able/) | After moving into a rented flat, the poster asks whether a professional cleaner such as Urban Company can remove difficult bathroom stains. | Service suitability and scope | Service suitability and scope | Match |
| [UE004](https://www.reddit.com/r/hyderabad/comments/1r57o5e/comment/o5h5drl/) | A commenter reports using UC for move-in cleaning and being impressed with thorough bathroom cleaning compared with previously used local cleaners. | Positive service experience | Provider choice confidence | Mismatch |
| [UE005](https://www.reddit.com/r/Kochi/comments/1vv6fcd/comment/p56osz4/) | A commenter states they have personally used Urban Company in Kochi and found its cleaning services good. | Positive service experience | Positive service experience | Match |
| [UE006](https://www.reddit.com/r/powai/comments/1wh8bry/recommendations_for_cleaning_services/) | The poster initially could not find whole-home cleaning in UC, then said they found customization and decided to use the service. | Service suitability and scope | Service suitability and scope | Match |
| [UE007](https://www.reddit.com/r/gurgaon/comments/1ptjpnb/urban_company_is_a_place_full_of_gross/) | A customer reports a UC geyser repair involving disputes about quotations and service handling, and describes an unsuccessful additional visit. | Service recovery and resolution | Service recovery and resolution | Match |
| [UE008](https://www.reddit.com/r/mumbai/comments/1vld98r/what_the_hell_is_going_on_with_urban_company/) | A person who booked UC carpentry reports a mismatch between the assigned and arriving professional, an OTP issue and a requested additional payment. | Professional trust and safety | Service recovery and resolution | Mismatch |
| [UE009](https://www.reddit.com/r/TwoXIndia/comments/1u95db5/scary_incident_with_urban_company_worker_shit/) | After booking UC fan cleaning, a customer reports disputed cleaning scope, partially cleaned fans and an allegedly intimidating interaction. | Professional trust and safety | Service suitability and scope | Mismatch |
| [UE010](https://www.reddit.com/r/AskIndianWomen/comments/1xohkwq/which_one_is_better_with_services/) | Before Diwali, a household considers Urban Company and Yes Madam for at-home salon services, prioritizing reliable products and salon-like results. | Provider choice confidence | Provider choice confidence | Match |
| [UE011](https://www.reddit.com/r/indiranagar/comments/1wdasi0/comment/p94r4k2/) | A commenter says they have used UC several times for root touch-ups and found the outcomes good. | Repeat usage and continuity | Positive service experience | Mismatch |
| [UE012](https://www.reddit.com/r/chennaicity/comments/1wutlrh/do_not_book_urban_company_bathroom_cleaning/) | A customer reports bathroom cleaning through UC and alleges the professional damaged floor tiles; the company offered a remedy the customer considered inadequate. | Service recovery and resolution | Service recovery and resolution | Match |
| [UE013](https://www.reddit.com/r/IndianBeautyTalks/comments/1qeggku/urban_company_hygiene_issues_seriously/) | A customer reports concerns about hygiene items in a UC spa appointment, refers to an earlier waxing experience and says they intend to return to salons. | Hygiene and safety concerns | Hygiene and safety concerns | Match |
| [UE014](https://www.reddit.com/r/bangalore/comments/1tfwm6n/urban_company_pcb_fraud/) | After a UC technician recommended two parts, a customer sought a local second opinion, who replaced only one part; they report the machine then worked. | Repair diagnosis confidence | Repair diagnosis confidence | Match |
| [UE015](https://www.reddit.com/r/IsThisAScamIndia/comments/1snrhnu/never_trust_urban_company_technicians_blindly/) | A customer describes repeated UC visits for AC uninstallation, installation and gas refill, and later contacting a technician directly following cooling problems. | Off-platform alternatives and workarounds | Repeat usage and continuity | Mismatch |
| [UE016](https://www.reddit.com/r/pune/comments/1spvlly/poor_service_from_urban_company/) | After a UC AC foam-cleaning visit, the customer reports a leak a few weeks later and difficulty contacting support after warranty expiration. | Service recovery and resolution | Service recovery and resolution | Match |
| [UE017](https://www.reddit.com/r/AskIndianWomen/comments/1swggv1/anyone_who_get_their_bikini_area_waxed_help_your/) | A customer describes two satisfactory UC Luxe waxing appointments and seeks advice about an alternative wax option when the previously used option is no longer available. | Repeat usage and continuity | Service suitability and scope | Mismatch |
| [UE018](https://www.reddit.com/r/indianbeautyyappers/comments/1wqosh9/considering_brazilian_for_the_first_time_need_tips/) | A prospective beauty-service customer says they usually get waxing through either a physical salon chain or Urban Company and asks about a new service they have not tried. | Service suitability and scope | Provider choice confidence | Mismatch |
| [UE024](https://www.consumercomplaints.in/urban-company-wrong-assessment-of-ac-and-misleading-customer-c3544659/) | A complainant says a UC technician diagnosed an AC PCB issue, then a manufacturer technician gave a different assessment and warranty information. | Repair diagnosis confidence | Repair diagnosis confidence | Match |
| [UE025](https://www.consumercomplaints.in/urban-company-i-want-to-place-a-complaint-for-the-poor-service-and-misbehavior-of-the-service-provider-c3540761/) | A complainant reports a UC visit for bathroom-fixture repairs, alleges disrespectful behaviour and says the requested repairs remained unfinished. | Service recovery and resolution | Service recovery and resolution | Match |

### Where the engine failed on the original set

| Record | Failure pattern |
|---|---|
| UE004 | Treated a satisfactory completed experience as provider choice. |
| UE008 | Underweighted professional identity and trust relative to recovery. |
| UE009 | Underweighted alleged intimidating conduct relative to service scope. |
| UE011 | Prioritized satisfaction over explicitly repeated usage. |
| UE015 | Prioritized repeated visits over direct technician contact. |
| UE017 | Prioritized new treatment suitability over two reported prior satisfactory appointments. |
| UE018 | Prioritized provider comparison over the new treatment suitability enquiry. |

These are primary-theme boundary disagreements. They do not automatically imply that every raw description was factually wrong. The seven records were corrected separately from the model output.

## 3. Evaluation and improvement

| Evaluation set | V2 baseline | V2.1 raw agreement | V2.1 macro F1 |
|---|---:|---:|---:|
| Original Golden Set (20) | 11/20 (55.0%) | 13/20 (65.0%) | 0.523 |
| Additional set (17) | 8/16 (50.0%) | 12/17 (70.6%) | 0.654 |
| Original sets combined (37) | 19/36 (52.8%) | 25/37 (67.6%) | — |
| Additional AI-assisted human-reviewed holdout (15) | Not run | 13/15 (86.7%) | 0.493 |
| Final combined (52) | Not comparable | 38/52 (73.1%) | — |

- Agreement = exact raw primary-theme matches / evaluated reference records. Macro F1 is the unweighted mean across labels present in truth or predictions.
- Coverage increased from 36/37 to 37/37 for the original sets; V2.1 classified all 52 approved records successfully (52/52).
- V2.1 refined theme boundaries and added bounded retry logic for rate limits and structured-output failures.
- The original sets informed prompt iteration. The additional set is not an independent blind benchmark; its largest class contains 12/15 (80%), and its macro F1 is 0.493. Combined agreement is descriptive rather than a generalization estimate.

## 4. Three actual human correction examples

These entries reproduce saved raw AI outputs and saved corrections from the final reviewed evidence and human correction logs. The correction reasons were retained rather than silently replacing AI output.

### Example 1 — UE008: Professional identity and trust

[Original source](https://www.reddit.com/r/mumbai/comments/1vld98r/what_the_hell_is_going_on_with_urban_company/)

- **Raw AI theme:** Service recovery and resolution
- **Raw AI behaviour:** Reported mismatch of professional, OTP issue, and extra payment request
- **Corrected theme:** Professional trust and safety
- **Corrected behaviour:** Questions professional identity and disputes an additional payment request.
- **Saved correction reason:** Professional identity and trust are the primary concerns.
- **Grounding audit:** Not assessed.

### Example 2 — UE015: Alternative service channel

[Original source](https://www.reddit.com/r/IsThisAScamIndia/comments/1snrhnu/never_trust_urban_company_technicians_blindly/)

- **Raw AI theme:** Repeat usage and continuity
- **Raw AI behaviour:** Repeated UC visits for AC uninstallation, installation, and gas refill, then contacting a technician directly after cooling problems.
- **Corrected theme:** Off-platform alternatives and workarounds
- **Corrected behaviour:** Contacts a technician directly after multiple Urban Company visits and cooling problems.
- **Saved correction reason:** Direct technician contact represents an alternative service channel.
- **Grounding audit:** Not assessed. Direct contact does not establish a completed off-platform booking or a qualifying 90-day outcome.

### Example 3 — UE074: Avoiding an unsupported platform-wide claim

- **Raw AI theme:** Service suitability and scope
- **Raw AI behaviour:** User comments that UC limits services to basic electrical and plumbing tasks.
- **Corrected theme:** Repeat usage and continuity
- **Corrected behaviour:** Restricts personal Urban Company usage to basic electrical and plumbing services.
- **Saved correction reason:** The observation describes personal usage preferences, not platform service restrictions.
- **Grounding audit:** Not assessed. The original source is retained under record UE074 in the full question evidence map.

All 14 mismatches in the final 52-record set have saved correction records: UE004, UE008, UE009, UE011, UE015, UE017, UE018, UE043, UE071, UE074, UE079, UE081, UE080 and UE096. Post-correction alignment is not model accuracy. Two grounding audits are marked Supported; 50 are Not assessed. The three examples above were not independently grounding-audited.

## 5. Findings and limitations

- Candidate needs include service outcome/recovery (14 records), service decision confidence (16), financial transparency (6), booking flexibility (4), professional trust/safety (5), and familiar-provider continuity (1 competitor-context record). These 46 associations cover 43 unique records.
- All 52 qualifying 90-day outcomes are unknown. First-time status: 47 unknown and five existing customers; no confirmed first-ever UC customers in this public sample.
- Evidence counts are not retention rates, customer prevalence, verified product gaps or causal impact. Primary customer research and human insight sign-off are pending.
- Original 20-item reference labels were AI-assisted and human-reviewed. This is a disclosed limitation against the brief's strict independent hand-labelling requirement.

## 6. Evidence register and reproduction

- [Revised eight-question research synthesis](https://github.com/Chethan-Sathya/urban-company-repeat-discovery-engine/blob/v2/data/research_question_insights_reviewed.csv)
- [Full source-linked question evidence map (159 entries)](https://github.com/Chethan-Sathya/urban-company-repeat-discovery-engine/blob/v2/data/question_evidence_map_draft.csv)
- [Live research dashboard](https://urban-company-discovery-v2.streamlit.app/): open Tab 3, select Q3, filter Reported actual contact (four of 16 mappings), and inspect source links. No new inference run is required for the saved snapshot.
- Local project exports used to compile this document: `evaluation_V1 (1).csv`, `evaluation_Phase (2).csv`, `evaluation_Optional.csv`, baseline `evaluation_V1.csv` and `evaluation_Phase (1).csv`, `UrbanCompany_Final_Reviewed_Evidence_52.csv`, `UrbanCompany_Final_Human_Corrections_14.csv`, and `evidence_reviewed_52.csv`. These filenames identify the retained audit trail; the files are not claimed to be individually public.

**Status:** Technical Discovery Engine checks completed. Independent hand-only reference labelling, original-source grounding beyond the saved audits, research sign-off and primary research remain open. No new classification run was performed to prepare this log.
