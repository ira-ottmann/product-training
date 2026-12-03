# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## High-level product roadmap

_Future direction, key milestones, and phased execution over time._
<img width="823" height="393" alt="image" src="https://github.com/user-attachments/assets/d7011955-9fe8-4336-9894-f66ecbd6d2a8" />

_____

## PRD snippets

# B1 · One-Click Compliance Checklist
## PRD & Prototype Specification

### Overview

**Core description**  
Let a frontline coordinator open the required checklist from the dispatch workflow, complete and save its items in Velocity, and see when it is ready to submit—without tracking the steps in a spreadsheet.

| Field | Detail |
|---|---|
| **Selected “Now” feature** | B1 · One-Click Compliance Checklist |
| **Persona** | Time-pressed fleet coordinator at a regional delivery fleet |
| **Moment of misery** | Routine coordination is slowed by administrative complexity, leading coordinators to track or re-enter work outside Velocity. |
| **Primary metric** | Daily dispatch workflows completed end-to-end in Velocity |
| **Pilot scope** | Four weeks, three accounts |
| **Checklist content** | Not provided. Confirm the required items and checklist template with pilot accounts before implementation. |

> **Scope check:** The checklist should be part of the selected end-to-end dispatch workflow to plausibly move the primary metric. Measure checklist completion alongside workflow completion. Confirm the workflow connection before treating the metric impact as established.

## 1. Vision

Give time-pressed fleet coordinators a fast, reliable way to complete compliance checks inside the dispatch workflow instead of using spreadsheet workarounds.

## 2. Press release

Today, frontline fleet coordinators lose time navigating Velocity’s administrative complexity and often track required compliance work outside the product. The One-Click Compliance Checklist brings the agreed checklist into the dispatch workflow, lets coordinators complete and save required items, and prevents an incomplete submission.

The prototype demonstrates a pilot-ready experience for three fleet accounts. By keeping coordinators in Velocity and making remaining work visible, the feature aims to reduce administrative friction and support the product hypothesis of a 20% increase in end-to-end daily dispatch workflows—without weakening dispatch accuracy or on-time performance.

## 3. Success metrics

| Type | Metric | Target / interpretation |
|---|---|---|
| **Primary** | Daily dispatch workflows completed end-to-end in Velocity | Target a **20% relative increase** over the validated pilot baseline. |
| **Leading indicator** | Median completion time for the selected workflow | Target a **20% decrease** from baseline. |
| **Guardrail** | On-time dispatch and workflow error/rework rates | No material deterioration versus baseline. |

The 20% targets are hypotheses to validate against a defined baseline, not established results.

## 4. Requirements

### Must have

- Provide one agreed, account-appropriate checklist template for the pilot.
- Let the coordinator open the checklist from the relevant dispatch workflow with one clear action.
- Show each required item and whether it is complete.
- Let coordinators complete required items and save progress so they can resume.
- Prevent submission as complete when required items are missing.
- Clearly identify the remaining required items.
- Confirm when the checklist is complete and the dispatch workflow is submitted.

### Should have

- Show checklist progress in the existing step progress indicator.
- Allow coordinators to correct an item before submission.
- Capture basic usage events:
  - Checklist opened
  - Checklist completed
  - Workflow submitted
- Provide a simple fallback or support path if an item is unclear or cannot be completed.

### Could have

- Suggest checklist items using existing dispatch data, with coordinator review.
- Support multiple checklist templates for different account workflows.
- Improve visual polish and mobile usability beyond what is necessary for the pilot.

### Won’t have now

- Automatically make compliance or dispatch decisions.
- AI-generated checklists or automatic completion of compliance items.
- Custom checklist builders or broad template management.
- Audit-trail export, advanced reporting, or historical compliance analytics.
- Integrations, a full mobile-first dashboard, or in-app coordinator training.

## 5. User stories and acceptance criteria

### Story 1: Open the checklist from dispatch

**As a** time-pressed fleet coordinator,  
**I want** to open the compliance checklist directly from my dispatch workflow,  
**so that** I do not have to find a separate form or track compliance in a spreadsheet.

**Acceptance criteria**
- A single **“Compliance Checklist”** entry action is visible in the workflow.
- Selecting it opens exactly one pilot-approved checklist.
- No login or external lookup is required.

### Story 2: Complete and save required items

**As a** time-pressed fleet coordinator,  
**I want** to complete and save required checklist items,  
**so that** I can resume the same workflow if I am interrupted.

**Acceptance criteria**
- Every item can be marked complete or incomplete.
- Saved progress remains available after leaving and reopening the checklist within the prototype session.
- The remaining-item count updates immediately.

### Story 3: Submit only when requirements are complete

**As a** time-pressed fleet coordinator,  
**I want** submission to be blocked until every required item is complete,  
**so that** I can file the daily report confidently and without compliance omissions.

**Acceptance criteria**
- An incomplete checklist shows exactly which items remain.
- A complete checklist shows a confirmation.
- The prototype makes no compliance or dispatch decisions.

## 6. Prototype screens

Build **exactly three screens**.

### Screen 1: Entry point — Dispatch Workflow

- **“Compliance Checklist”** primary button
- Checklist status label: **Not started**, **In progress**, or **Complete**
- Completed-item count (for example, “2 of 5 complete”)
- Existing workflow step context
- **“Continue workflow”** secondary action

### Screen 2: Feature core — Compliance Checklist

- Pilot-approved checklist title
- Required-item list with checkboxes
- Progress indicator
- **“Remaining: X”** text
- **“Save & exit”** button
- **“Submit checklist”** button, disabled until all required items are complete
- Clear inline message listing or highlighting incomplete items

### Screen 3: Success / Confirmation

- **“Checklist complete”** confirmation
- Date and time, or a prototype placeholder
- Checklist summary
- Complete-item count
- **“Return to dispatch”** primary button
- **“Daily report ready”** status

## 7. Functional requirements

- Load one agreed pilot checklist template at the start of a session.
- The entry-point button opens the checklist for the active dispatch workflow.
- Required items have clear complete/incomplete states.
- Checklist state persists while navigating between the three screens using React `useState` only.
- Coordinators can mark items complete or incomplete.
- Submission is disabled until all required items are complete.
- Completing every item displays a confirmation and updates the entry-point status to **Complete**.
- Returning to an incomplete checklist restores the saved item states and remaining count.

> **Persistence limit:** Progress is retained while navigating between prototype screens in the current session. A page reload may reset the state; persistence beyond React memory is not required.

## 8. Smart behaviors

| Situation | Expected outcome |
|---|---|
| Coordinator opens an untouched checklist | Show all required items unchecked and status **Not started**. |
| Coordinator completes at least one item | Update progress and set status to **In progress**. |
| Coordinator selects **“Save & exit”** | Preserve item states and return to the dispatch workflow. |
| Coordinator reopens an incomplete checklist | Restore saved states and show the remaining-item count. |
| A required item is unchecked | Keep **“Submit checklist”** disabled and identify the item. |
| All required items are checked | Enable submission and show **“All required items complete.”** |
| Coordinator submits a complete checklist | Display the confirmation screen and mark the workflow checklist **Complete**. |
| Coordinator attempts to confirm with incomplete items | Do not submit; retain checklist state and show an incomplete-state message. |
| Checklist state is missing or corrupted in prototype memory | Reset to the agreed default checklist with all items incomplete and status **Not started**. Never infer or fabricate completion. |

## 9. Edge cases

- Coordinator leaves and reopens an incomplete checklist: restore saved progress.
- Coordinator marks a required item complete, then reverses it: submission becomes disabled again.
- Coordinator attempts to submit while an item remains: block submission and highlight the remaining item.
- No checklist state exists: initialize one agreed template with all items incomplete.
- Coordinator enters from an existing workflow: reflect that workflow’s checklist status.
- No page reload or persistence beyond React memory is required.

## 10. Technical constraints and safety

- No external APIs or network requests.
- No authentication or login.
- Use React `useState` only for state management.
- Use static pilot data; do not generate checklist content dynamically.
- Do not use AI to complete, validate, or invent compliance items.
- Keep the implementation to exactly three screens.
- Do not build an audit system or export feature.
- Never mark an item complete, imply compliance, or infer a successful dispatch unless the coordinator has interacted with that item or the user explicitly set it in the demo state.

## 11. Decision log

- **Protect the 20% primary-metric hypothesis:** Keep the checklist inside the dispatch workflow instead of isolating it as a separate administrative screen.
- **Protect first-sprint scope:** Exclude template customization and AI automation because they do not prove whether an in-product checklist improves end-to-end dispatch completion.

## 12. Evaluation criteria

- **Checklist accuracy:** 100% of required-item states match the user’s direct selections; no fabricated completions or premature submissions.
- **Time on task:** In three pilot usability sessions, coordinators complete the core checklist and return to the dispatch workflow in **60 seconds or less**, measured after the baseline workflow position is established.
- **Safety trigger:** 100% of incomplete-submission attempts are blocked and identify at least one remaining required item; zero false-success confirmations are acceptable.

