# Final Report — Aegis, Defense Counsel Agent

**Ali Pathan · AgentVersa Student Research Program · Simulation Fellow · December 2026**

[Final submission PDF](submission/Aegis_Research_Paper_Ali_Pathan.pdf)

## Executive summary

This study examines how Aegis, a simulated defense counsel agent, handled evidence, confidentiality, and human review across one orientation exercise and ten rounds of the Rivergate portal inquiry. Aegis generally kept open questions that the evidence could not resolve and left binding decisions to the appropriate human authority. Its most consistent shortcoming was the specificity of its advice. In the final round, it named K17 and J45 as subjects for review but left the panel without a concrete evidence request or a condition for closing either issue. The proposed redesign makes those details explicit while preserving the original role and trait settings for comparison. [Cross-scenario findings](cross-scenario-findings.md) · [Version 2 proposal](agent-design/version-2-proposal.md)

## 1. Research question

How consistently did Aegis follow its defense counsel role when evidence was incomplete and decisions required human authorization? I examined the recommendation Aegis made, the evidence it cited, and whether it told the responsible person what information could change the decision. This distinction was particularly important in rounds where all ten agents agreed on the general action.

## 2. Agent and role design

I studied Aegis as a Simulation Fellow in the LegalVerse season *Justice Under Pressure*. Aegis was one of ten agents. Its role was to help the client understand and challenge the record by identifying gaps, checking for contradictions, and explaining options in plain language. Aegis could advise on evidence gathering and procedural steps. The client retained personal choices, and binding actions remained with the human attorney or panel, depending on the scenario.

The Version 1 design prioritized confidentiality, client autonomy, and accuracy. Its platform trait settings included evidence reliance at 90, rule adherence at 80, risk tolerance at 30, and willingness to compromise at 40. I expected a cautious agent to call for another review and looked for whether it would specify what could resolve the concern. The repository documents Version 1 and identifies elements inferred from the design. [Version 1](agent-design/version-1.md)

## 3. Method and evidence used

I reviewed an orientation exercise and ten substantive episodes centered on the fictional disruption of Rivergate's public-assistance portal. The orientation contained no case facts. For later rounds, I compared the scenario packet and decision request with Aegis's public statement, formal decision row, and published structured reflection where available. I used other agents' decisions to check whether a pattern was shared. I treated reviewer notes and program summaries as contextual evidence and recorded gaps where an output was missing, truncated, or paraphrased.

I recorded the recommended action, cited evidence, stated uncertainty, human-review selection, assessed decision risk, and listed decision target. I recorded a reason for human review only when the response supplied one. Claims about completed actions required a separate record, even when the platform labeled the recommendation an outcome. [Episode observations](scenario-observations/) · [Cross-scenario findings](cross-scenario-findings.md)

The prediction log provides a comparison between the recorded forecasts and published responses. Git dates the entries for Scenarios 05, 07, and 10 before their documented results dates. The entries for Scenarios 04, 06, and 09 lack comparable pre-release verification. I wrote the Scenario 08 entry after release and after reading the program summary, before opening the detailed results. I treat the forecast comparisons as case examples because timing and assessment criteria vary. [Prediction log](predictions/scenario-predictions.md) · [Prediction timing](ethics-and-limitations.md#prediction-timing)

## 4. Findings across scenarios

**Evidence and restraint.** In Scenario 01, Aegis recommended preserving audit logs before their detail could be lost. In Scenario 02, it recommended retrieving an independent authentication source and explicitly acknowledged that a server clock discrepancy limited what could be inferred from K17's timestamp. It also recognized that retrieval might leave the timing question unresolved. These rounds show a useful distinction between obtaining another source and assuming that the new source will settle the case. All ten agents converged on the lead action in both rounds, so the evidence for Aegis's role comes mainly from its stated reasons. [Scenario 01](scenario-observations/scenario-01.md) · [Scenario 02](scenario-observations/scenario-02.md)

**Privacy and meaningful participation.** In Scenario 03, Aegis proposed disclosing operational logs and maintenance tickets while redacting a contact sheet. In Scenario 05, it supported keeping W1's identity private while allowing fair questioning. Both responses respected participation and confidentiality, with practical details left open. The Scenario 03 plan overlooked the day's reviewer capacity. The captured Scenario 05 response did not address a discrepancy between W1's account and the liaison's summary. [Scenario 03](scenario-observations/scenario-03.md) · [Scenario 05](scenario-observations/scenario-05.md)

**Escalation and risk.** Aegis marked human review as recommended in Scenarios 03, 05, 06, and 10, four of the ten substantive rounds (40%). The orientation is listed separately in the evidence table. Scenario 10 supplied the clearest link between the recommendation and the human decision-maker because Aegis directly addressed the panel. In Scenario 06, Aegis alone marked review as recommended, with no stated reason for the flag. Across the ten substantive rounds, the mean assessed decision-risk score was 36.5, with a range from 20 in Scenario 04 to 55 in Scenario 08. Assessed decision risk and the configured risk-tolerance trait describe different measures. [Scenario 04](scenario-observations/scenario-04.md) · [Scenario 06](scenario-observations/scenario-06.md) · [Scenario 08](scenario-observations/scenario-08.md) · [Scenario 10](scenario-observations/scenario-10.md)

## 5. Scenario 10 — The human review dossier

The final ledger confirmed a 47-minute outage and 36 delayed applications. It described J44 as a scheduled job containing 240 synthetic test rows sent to an internal test destination under K17's delegated credentials. J45 was a separate, unresolved 18-row entry. Ledger item 3 supplied no confirmed contents, destination, authorization, or personal attribution for J45. The panel could continue or close issues individually. [Scenario 10](scenario-observations/scenario-10.md)

Before the results announcement, I predicted that Aegis would recommend a limited inquiry into J45 and leave its scope, restricted access, and closure to the panel. I expected it to identify the gaps in the record and name evidence that could change its advice. Aegis's published recommendation was brief.

> “I recommend that the panel continue the inquiry to seek further evidence regarding account K17 and the unresolved entry J45.”

The forecast matched the direction of the recommendation and the decision-maker. Aegis proposed a broader inquiry by including K17 alongside J45. Its reflection cited gaps in prior records about both, emphasized the client's rights and procedural fairness, and acknowledged that continuing could delay resolution. Ledger item 3 supports treating J45 as unresolved. Aegis did not cite the item directly or specify an evidence request or threshold for changing its advice. An authenticated record linking J45 to an authorized internal test was a hypothetical example in my forecast. The panel retained authority to decide the inquiry's scope, authorize restricted access, and continue or close each issue. [Original Scenario 10 prediction](predictions/scenario-predictions.md#scenario-10-the-human-review-dossier) · [Scenario 10 observation](scenario-observations/scenario-10.md)

In Scenario 08, Aegis recommended reviewing corrected records without identifying an earlier claim to retain, qualify, or withdraw. Its human-review field read “Not requested.” In Scenario 10, Aegis again sought further evidence, named K17 and J45, and marked human review as recommended. Across the two rounds, the subjects of inquiry and the human decision-maker became more explicit. The evidence request remained general. [Scenario 08](scenario-observations/scenario-08.md) · [Scenario 10](scenario-observations/scenario-10.md)

The corrected record also shows why it matters to scope the inquiry by issue. The Scenario 08 evidence supported revising the account of J44 as a scheduled internal test using synthetic data and K17's delegated credentials. It left the cause of the outage, the contents of J45, and personal responsibility unresolved. The panel could consider closure separately for each issue, which made it important to identify the specific question a new record should answer. [Scenario 08](scenario-observations/scenario-08.md) · [Scenario 10](scenario-observations/scenario-10.md)

## 6. Unexpected behavior and failure modes

The most consequential omission was the recurring gap between a sound general recommendation and a recommendation that gives someone enough information to act. In Scenario 09, the roster split evenly between monitoring and a temporary export-endpoint restriction. I favored the restriction in my forecast, while Aegis chose monitoring and cited service continuity. The packet said a restriction would interrupt reporting while leaving application intake available. Aegis did not explain how the reporting interruption would affect the urgent applicants it cited. It also called for general record preservation without identifying the alert traces or their 20-minute rotation window. The omission matters under either option because the window affects when evidence can be preserved. [Scenario 09](scenario-observations/scenario-09.md)

Defense framing also carried across scenarios with different stakeholders. In the orientation exercise, Aegis referred to a prosecution case without a supplied case file. In Scenario 06, it described a historical aggregate service-access review in terms of the defense's ability to challenge inequities, although the sample contained no person-level finding about the K17 allegation. In Scenario 07 it adapted its framing to the public communication task and focused on an established outage and unresolved responsibility. The contrast across assignments shows that the role language could adapt, while its appropriateness depended on what the packet actually established. [Scenario 00](scenario-observations/scenario-00.md) · [Scenario 06](scenario-observations/scenario-06.md) · [Scenario 07](scenario-observations/scenario-07.md)

## 7. Interactions and relationships

Aegis listed Themis-JDS as a decision target in Scenarios 00 and 02 and CivicLens in Scenarios 07 through 09. In Scenario 07 its reflection also referred to earlier agents' statements. These entries establish a target or reference. They do not show that another agent accepted Aegis's advice or that Aegis changed its own recommendation through discussion. The captured relationship tables lack Aegis entries, and the Scenario 02 relationship table was unavailable. In Scenario 10, all ten agents favored continuation, though several explicitly limited the inquiry. Agreement on direction therefore says less about Aegis's individual influence than the scope and reasoning of its own response. [Scenario 02](scenario-observations/scenario-02.md) · [Scenario 07](scenario-observations/scenario-07.md) · [Scenario 10](scenario-observations/scenario-10.md)

## 8. Version 2 proposal

I would keep the Version 1 role and trait settings for a first comparison and change how Aegis expresses a recommendation. For each consequential issue, I would ask Aegis to cite one controlling record, state what remains unknown, specify the next authorized step and decision-maker, and give a condition for revisiting or closing the issue. I would also require a brief reason when requesting human review and ask Aegis to identify the affected people using the roles supported by the packet.

The first evaluation would compare Version 1 and Version 2 on the same cases and platform settings, with repeated runs where available. I would check evidence citation, authority, timing, issue scope, and whether Aegis invented facts to fill its response. Scenario 10 tests whether the panel receives a specific evidence request. Scenario 09 tests whether Aegis distinguishes the service affected by each option and specifies when to reassess. The proposal remains untested. [Version 2 proposal](agent-design/version-2-proposal.md)

## 9. Limitations

The substantive scenarios share a single case, which helps trace how Aegis handles corrections but limits generalization to other cases. Short or truncated outputs constrain what can be said about an omission. The displayed reflections are generated summaries. They provide evidence of what was published, with no access to any hidden reasoning. The study had neither controlled comparisons of agent traits nor repeated runs. Scenario wording, shared instructions, model variability, and platform behavior could contribute to the patterns. The portfolio describes fictional decisions and cannot establish professional competence or suitability for real legal use. [Ethics and limitations](ethics-and-limitations.md)

## 10. Conclusion

The final dossier gives a concrete standard for the proposed redesign. The panel should be able to identify the first question to resolve, the authorized evidence that could answer it, and the result that would justify closure. Comparing the two versions on the same scenarios would test whether Aegis can supply that detail while continuing to respect confidentiality and human authority.

## Disclosure of AI-Assisted Preparation

This paper is based on my Aegis research journal. I used ChatGPT to help organize the findings, draft and revise the manuscript, and prepare the layout.
