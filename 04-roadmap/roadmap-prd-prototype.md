# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## High-level product roadmap

_Future direction, key milestones, and phased execution over time._
<img width="823" height="393" alt="image" src="https://github.com/user-attachments/assets/d7011955-9fe8-4336-9894-f66ecbd6d2a8" />

_____

## PRD snippets

Selected “Now” feature: B1 · One-Click Compliance Checklist
Core description: Let a frontline coordinator open the required checklist from the dispatch workflow, complete and save its items in Velocity, and see when it’s ready to submit—without tracking the steps in a spreadsheet.

Persona: Time-pressed fleet coordinator at a regional delivery fleet.
Moment of misery: Routine coordination is slowed by administrative complexity, leading coordinators to track or re-enter work outside Velocity.
Metric to move: Daily dispatch workflows completed end-to-end in Velocity. The checklist should be part of that workflow to plausibly move this metric; measure checklist completion and workflow completion together.
Pilot scope: Four weeks, three accounts. The available materials don’t specify the compliance rules or checklist content, so confirm those with pilot accounts before implementation.

MUST HAVE
Provide one agreed, account-appropriate checklist template for the pilot.
Let the coordinator open it from the relevant dispatch workflow with one clear action.
Show each required item and whether it is complete.
Let coordinators complete required items and save progress so they can resume.
Prevent submission as complete when required items are missing, and clearly identify what remains.
Confirm when the checklist is complete and the dispatch workflow is submitted.
SHOULD HAVE
Show checklist progress in the existing step progress indicator.
Allow coordinators to correct an item before submission.
Capture basic usage events: checklist opened, completed, and workflow submitted, so the pilot can assess adoption and end-to-end completion.
Provide a simple fallback or support path if an item is unclear or cannot be completed.

COULD HAVE
Suggest checklist items using existing dispatch data, with coordinator review.
Support multiple checklist templates for different account workflows.
Improve visual polish and mobile usability beyond what is necessary for the pilot.

WON’T HAVE (NOW)
Automatically make compliance or dispatch decisions.
AI-generated checklists or automatic completion of compliance items.
Custom checklist builders or broad template management.
Audit-trail export, advanced reporting, or historical compliance analytics.
Integrations, a full mobile-first dashboard, or in-app coordinator training.
Scope check: If this checklist is not part of the selected end-to-end dispatch workflow, it may reduce checklist administration without moving the stated primary metric. Confirm that connection before treating the metric impact as established.



_____

## Wireframes / prototype

1. The Big Picture
Vision
Give time-pressed fleet coordinators a fast, reliable way to complete compliance checks inside the dispatch workflow instead of using spreadsheet workarounds.

Press Release
Today, frontline fleet coordinators lose time navigating Velocity’s administrative complexity and often track required compliance work outside the product. The One-Click Compliance Checklist brings the agreed checklist into the dispatch workflow, lets coordinators complete and save required items, and prevents an incomplete submission.

The prototype demonstrates a pilot-ready experience for three fleet accounts. By keeping coordinators in Velocity and making remaining work visible, the feature aims to reduce administrative friction and support the 20% increase in end-to-end daily dispatch workflows required by the product hypothesis—without weakening dispatch accuracy or on-time performance.

Success Metrics
Primary: Daily dispatch workflows completed end-to-end in Velocity — target a 20% relative increase over the validated pilot baseline.
Leading indicator: Median selected-workflow completion time — target a 20% decrease from baseline.
Guardrail: On-time dispatch and workflow error/rework rates — no material deterioration versus baseline.
2. The Details
User Stories
As a time-pressed fleet coordinator, I want to open the compliance checklist directly from my dispatch workflow, so that I do not have to find a separate form or track compliance in a spreadsheet.
Acceptance criteria: A single “Compliance Checklist” entry action is visible in the workflow; selecting it opens exactly one pilot-approved checklist; no login or external lookup is required.

As a time-pressed fleet coordinator, I want to complete and save required checklist items, so that I can resume the same workflow if I am interrupted.
Acceptance criteria: Every item can be marked complete or incomplete; saved progress remains available after leaving and reopening the prototype; the remaining-item count updates immediately.

As a time-pressed fleet coordinator, I want submission blocked until every required item is complete, so that I can file the daily report confidently and without compliance omissions.
Acceptance criteria: An incomplete workflow shows exactly which items remain; a complete workflow shows a confirmation; no compliance or dispatch decision is made by the prototype.

Screens to Build
Exactly three screens:

Entry point — Dispatch Workflow

“Compliance Checklist” primary button
Checklist status label: Not started, In progress, or Complete
Completed-item count, for example 2 of 5 complete
Existing workflow step context
“Continue workflow” secondary action
Feature core — Compliance Checklist

Pilot-approved checklist title
Required-item list with checkboxes
Progress indicator
“Remaining: X” text
“Save & exit” button
“Submit checklist” button, disabled until all required items are complete
Clear inline message listing or highlighting incomplete items
Success/Confirmation

“Checklist complete” confirmation
Date and time or prototype placeholder
Checklist summary
“Complete” item count
“Return to dispatch” primary button
“Daily report ready” status
Functional Requirements
The prototype must load one agreed pilot checklist template at the start of a session.
The entry-point button must open the checklist for the active dispatch workflow.
Required items must expose a clear complete/incomplete state.
The prototype must persist in-progress checklist state while navigating between its three screens using React useState only.
A coordinator must be able to mark items complete or incomplete.
Submission must be disabled until all required items are complete.
Completing every item must display a confirmation and update the entry-point status to Complete.
Returning to an incomplete checklist must restore the previously saved item states and remaining count.

Smart Behaviors

Situation	Outcome
Coordinator opens an untouched checklist	Show all required items unchecked and status Not started
Coordinator completes at least one item	Update progress and set status to In progress
Coordinator selects “Save & exit”	Preserve item states and return to the dispatch workflow
Coordinator reopened an incomplete checklist	Restore saved states and show the remaining-item count
Required item is unchecked	Keep “Submit checklist” disabled and identify the item
All required items are checked	Enable submission and show All required items complete
Coordinator submits a complete checklist	Display the confirmation screen and mark the workflow checklist complete
Coordinator tries to confirm without all items	Do not submit; retain the checklist state and show an incomplete-state message
Checklist state is missing or corrupted in prototype memory	Reset to the agreed default checklist and mark status Not started; never infer or fabricate compliance completion
Technical Constraints
No external APIs or network requests.
No authentication or login.
Use React useState only for state management.
Use static pilot data; do not generate checklist content dynamically.
Do not use AI to complete, validate, or invent compliance items.
Keep the implementation to exactly three screens.
Do not build an audit system or export feature.

3. The Logistics

Features Out

AI-generated or automatically completed compliance items
Custom checklist templates or checklist-builder controls
Compliance audit-trail export
Advanced usage dashboards or historical compliance analytics
Dispatch or compliance decision automation
External integrations
Mobile-first dashboard
In-app coordinator training
Multiple account-specific templates in the prototype
Edge Cases
Coordinator closes and reopens the incomplete checklist: restore saved progress.
Coordinator marks a required item complete, then reverses it: submission becomes disabled again.
Coordinator submits when one item remains: block submission and highlight the remaining item.
Coordinator has no checklist state: initialize a single agreed template with all items incomplete.
Coordinator enters the prototype from an existing workflow: reflect that workflow’s checklist status.
No page reload or persistence beyond React memory is required.
Safety guard: The prototype must never mark an item complete, imply compliance, or infer a successful dispatch unless the coordinator has interacted with that item or the user explicitly set it in the demo state.
Decision Log
Protect the 20% primary-metric hypothesis: Keep the checklist inside the dispatch workflow instead of isolating it as a separate administrative screen.
Protect the first-sprint scope: Exclude template customization and AI automation because they do not prove whether an in-product checklist improves end-to-end dispatch completion.
Evals
Checklist accuracy: 100% of required-item states must match the user’s direct selections; no fabricated completions or premature submissions.
Time-on-task: In three pilot usability sessions, coordinators must complete the core checklist and return to the dispatch workflow in 60 seconds or less, measured after the baseline workflow position is established.
Safety trigger: 100% of incomplete-submission attempts must be blocked and identify at least one remaining required item; zero false-success confirmations are acceptable.

