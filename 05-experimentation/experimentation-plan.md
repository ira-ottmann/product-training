# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> Do the lab in the **Module 5 · Exercise Guide** (linked from the Module 5 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

_A high-level validation strategy to test your hypothesis before full-scale development._

_____

# RouteLogic Velocity — Experimentation Plan

## Overview

A four-week pilot to test whether reducing administrative friction helps frontline coordinators complete more of the selected daily dispatch workflow in Velocity. The pilot will include three accounts. It is an early validation study, not definitive proof of causal impact or market-wide performance.

| Element | Detail |
|---|---|
| **Hypothesis under test** | Guiding frontline coordinators through the selected daily dispatch workflow in Velocity—including the approved checklist, if it is part of that workflow—will increase the share of eligible workflows completed end-to-end in Velocity by reducing administrative friction. The provisional target is a **20% relative increase** versus a validated baseline, without material deterioration in on-time dispatch or workflow error/rework rates. |
| **Experiment design** | Run a **four-week pilot across three accounts**, comparing the pilot cohort’s results with a recent, comparable baseline for the same workflow. Define the workflow, eligible starts, completion state, and baseline window before launch. Report results by account as well as overall, and collect coordinator feedback. Track checklist use as a diagnostic—not as proof of workflow impact. This is not an A/B test: with only three accounts and unknown participant volume, the pilot may not support reliable causal conclusions. If no valid baseline is available, establish one first and treat the pilot as exploratory. |
| **Primary metric** | **End-to-end completion rate of the selected daily dispatch workflow in Velocity:** eligible workflow starts that reach the pre-defined completed/submitted state divided by all eligible starts. Provisional target: **at least a 20% relative increase** versus the validated baseline. Lock the event definitions and denominator before launch. |
| **Guardrail metric** | Compare **on-time dispatch** and **workflow error/rework rates** with baseline. Define acceptable limits for “no material deterioration” before the pilot. Safety check: **all incomplete submissions are blocked and identify remaining items; zero false-success confirmations.** |
| **Decision rule (ship / kill / pivot)** | **Ship / expand cautiously:** the primary target is met, guardrails remain within pre-agreed limits, data quality is sufficient, and there are no safety failures. **Pivot / iterate:** checklist use increases but end-to-end completion is flat, or coordinators continue using workarounds; investigate workflow fit and remaining friction, then retest. **Kill / pause:** an incomplete submission is accepted, a false-success state occurs, or a guardrail crosses its pre-agreed stop limit. If the baseline or data quality is inadequate, extend or redesign the experiment rather than claim success. |
| **Findings & decision (after running it)** | **To be completed after the pilot.** Record the dates and cohort size; baseline and pilot numerators/denominators; primary and guardrail results by account and overall; checklist adoption; data-quality issues; coordinator feedback and observed workarounds; safety issues; and the resulting ship, pivot, kill, or extend decision. Do not enter projected or fabricated results. |

## Pre-launch checklist

- [ ] Confirm the selected end-to-end dispatch workflow and whether the compliance checklist is part of it.
- [ ] Obtain each pilot account’s approval for the checklist content before implementation or use.
- [ ] Define the baseline window, eligible cohort, workflow start and end events, denominator, and exclusions.
- [ ] Set guardrail limits and the decision date before reviewing results.
- [ ] Assign named owners and confirm Product, Engineering, Customer Success, Support/Operations, and Analytics capacity.
- [ ] Test save/resume and incomplete-submission blocking; confirm that the system never marks an item complete without coordinator action.
- [ ] Track checklist opened/completed as diagnostic adoption measures—not substitutes for the primary workflow outcome.

## Interpretation caveat

A three-account, four-week pilot can reveal usability issues, adoption, operational risks, and whether a larger test is warranted. It may not provide enough evidence to establish that the feature caused an observed change or that the result will generalize to other customers.


_____
