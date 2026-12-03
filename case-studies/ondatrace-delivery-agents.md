# Surfacing a launch decision across three teams

When I standardized planning and risk reporting across 20 projects at Paycor, a practical question mattered: what does one team’s change mean for everyone depending on it? I explored that question independently in Ondatrace Delivery Agents. The public demo uses fictional projects.

## Follow one decision

Open the [interactive demo](https://ondatrace.com/try/) and follow **Platform API → Customer Launch → Training & Enablement**. A blocked API deliverable puts the launch at risk. The sources disagree about the launch date, and training depends on which date holds.

| Point in the review | What the system should do | Why the distinction matters |
| --- | --- | --- |
| The API team reports a blocker | Show the evidence and the dependency that connects the blocker to launch. | A real blocker on an unrelated project should never trigger a launch escalation. |
| Two sources give different launch dates | Keep both dates visible with their sources. Ask the accountable owner which date governs. | Silently choosing the latest mention can turn a forecast into a customer commitment. |
| Training needs direction | Surface the downstream impact and the decision needed. Preserve who approved a change and follow up on the outcome. | A draft recommendation cannot authorize a reschedule, and approval alone cannot establish that training was rescheduled. |

## What I owned

I set the user problem, defined what counts as evidence, specified where a person must approve a change, and designed scenarios for evaluating the result. AI coding agents produced substantial implementation. I reviewed architecture choices and resulting behavior against the acceptance criteria. [Product ownership and development approach](https://github.com/jsconu/ondatrace-delivery-agents/blob/main/docs/AI_COLLABORATION.md)

I chose to preserve disagreement even though it adds a review step. The cost is another question for the launch owner. The benefit is that Training can see exactly which assumption could invalidate its plan. The management record can then distinguish the original evidence, the owner’s decision and what happened afterward.

## How to evaluate it

The [source repository](https://github.com/jsconu/ondatrace-delivery-agents) exposes the implementation and tests. The [daily-value evaluation](https://github.com/jsconu/ondatrace-delivery-agents/tree/main/benchmarks/daily_value) includes offline scenarios, recorded results and sample pilot reporting. Those artifacts let a reviewer examine how the product handles a scenario. Team adoption, reviewer effort and decision quality in live use need field evidence.

For an individual preparing the steering meeting, I published a narrower [portfolio review skill](https://github.com/jsconu/pmo-skills/blob/main/plugins/ondatrace-pmo-skills/skills/run-the-portfolio/prep-the-portfolio-review/SKILL.md). It prepares the decision and alternatives and leaves the approval to the chair.

[Worked pilot scorecard](../work-samples/pilot-scorecard.md) · [Portfolio](../README.md)
