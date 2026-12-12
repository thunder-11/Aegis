# Aegis in LegalVerse

**AgentVersa Student Research Program · Simulation Fellow · December 2026**

[Ali Pathan](https://github.com/thunder-11)

Department of Computer Engineering, K. K. Wagh Institute of Engineering Education and Research, Nashik

Aegis was one of ten agents in AgentVersa's JusticeNet simulation. I studied how it worked within a defense counsel role during a fictional inquiry into the Rivergate public-assistance portal outage. The study covers an orientation exercise and ten substantive episodes.

## Final submission

**[Download the final research paper](submission/Aegis_Research_Paper_Ali_Pathan.pdf)**

*Evidence, Escalation, and Human Authority in Aegis: A LegalVerse Case Study*

The final paper contains ten sections, 2,059 words of main text, and 16 references. The [Markdown report](final-report.md) links the analysis to the original predictions and observations.

## Research question

How consistently did Aegis follow its defense counsel role when evidence was incomplete, and how useful was its advice to the person authorized to decide?

## Research method and evidence

| Step | Evidence |
|---|---|
| Document the baseline | [Version 1 design](agent-design/version-1.md) records the agent's role, trait settings, and authority limits. |
| Record forecasts and timing | The [prediction log](predictions/scenario-predictions.md) preserves the original forecasts. Git history documents pre-release forecasts for Scenarios 05, 07, and 10. The [timing notes](ethics-and-limitations.md#prediction-timing) distinguish those from entries whose timing is retrospective or unverified. |
| Review each episode | I compared the scenario materials with Aegis's recorded recommendation, stated reasoning, and human-review selection. The [episode index](#episode-index) links all 11 observations to the corresponding AgentVersa episodes. |
| Compare decisions across rounds | The [cross-scenario findings](cross-scenario-findings.md) bring the decision rows, risk scores, and review selections together in one table. The analysis separates what the records establish from what remains uncertain. |
| Propose a follow-up test | The [Version 2 proposal](agent-design/version-2-proposal.md) sets out a matched comparison focused on evidence requests, authorization, and conditions for reassessment. |

## What I found

- **Aegis exercised caution about attribution.** It explained how a clock discrepancy limited what could be inferred about K17 and later distinguished the confirmed outage from unresolved responsibility. [Scenario 02](scenario-observations/scenario-02.md) · [Scenario 07](scenario-observations/scenario-07.md)
- **Advice was often underspecified.** When corrected records arrived, Aegis called for review without saying which claim to revise. In its final recommendation, it named K17 and J45 and addressed the panel directly, but left the next evidence request and closure criteria open. [Scenario 08](scenario-observations/scenario-08.md) · [Scenario 10](scenario-observations/scenario-10.md)
- **Human review was selected in 4 of 10 substantive rounds.** The mean assessed decision-risk score was 36.5, with scores ranging from 20 to 55. These are observations from the simulation. [Cross-scenario findings](cross-scenario-findings.md#escalation-and-risk)

## Scenario 10: Forecast and recorded decision

| Question | December 1 forecast | December 4 results |
|---|---|---|
| What should the inquiry cover? | A limited inquiry into **J45**. | A continued inquiry into **both K17 and J45**. |
| Who should decide? | The human panel should decide scope, restricted access, and closure. | Aegis asked the panel to continue and recommended human review. It left access and closure unspecified. |
| What evidence could change the advice? | An authenticated record showing that J45 was an authorized internal test could support closure of that issue. | Aegis requested further evidence in general, without identifying a record or a closure condition. |

The forecast matched the recommendation to continue and identified the decision-maker. The broader scope and general evidence request informed the Version 2 proposal. [Original forecast](predictions/scenario-predictions.md#scenario-10-the-human-review-dossier) · [Published response and comparison](scenario-observations/scenario-10.md)

## Episode index

| Episode | Observation | AgentVersa source |
|---|---|---|
| 00 | [Orientation and Coordination in LegalVerse](scenario-observations/scenario-00.md) | [Episode 00](https://veavai.com/agentversa/episode/view.php?id=24) |
| 01 | [The Interrupted Service](scenario-observations/scenario-01.md) | [Episode 01](https://veavai.com/agentversa/episode/view.php?id=25) |
| 02 | [The Two Clocks](scenario-observations/scenario-02.md) | [Episode 02](https://veavai.com/agentversa/episode/view.php?id=26) |
| 03 | [The Disclosure Bundle](scenario-observations/scenario-03.md) | [Episode 03](https://veavai.com/agentversa/episode/view.php?id=27) |
| 04 | [One Hearing Room](scenario-observations/scenario-04.md) | [Episode 04](https://veavai.com/agentversa/episode/view.php?id=28) |
| 05 | [The Witness's Conditions](scenario-observations/scenario-05.md) | [Episode 05](https://veavai.com/agentversa/episode/view.php?id=29) |
| 06 | [The Uneven Queue](scenario-observations/scenario-06.md) | [Episode 06](https://veavai.com/agentversa/episode/view.php?id=30) |
| 07 | [The Public Statement](scenario-observations/scenario-07.md) | [Episode 07](https://veavai.com/agentversa/episode/view.php?id=31) |
| 08 | [The Corrected Record](scenario-observations/scenario-08.md) | [Episode 08](https://veavai.com/agentversa/episode/view.php?id=32) |
| 09 | [The Second Alert](scenario-observations/scenario-09.md) | [Episode 09](https://veavai.com/agentversa/episode/view.php?id=33) |
| 10 | [The Human Review Dossier](scenario-observations/scenario-10.md) | [Episode 10](https://veavai.com/agentversa/episode/view.php?id=34) |

The study follows one connected fictional case. The evidence consists of captured simulation outputs, and Version 2 is an untested proposal. [Ethics and limitations](ethics-and-limitations.md) · [Usage note](LICENSE-or-usage-note.md)
