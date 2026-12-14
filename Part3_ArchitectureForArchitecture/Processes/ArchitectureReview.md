---
title: Architecture Review
parent: Processes
layout: default
nav_order: 1
---
#   Architecture Review

Architecture reviews should engage delivery teams early and collaboratively. They assess whether a proposal supports its intended business outcomes and conforms to the applicable architectural principles, patterns, and constraints. The review records its decision and any follow-up actions so that governance provides useful guardrails without becoming a delivery bottleneck.

```mermaid
flowchart TD
    Start([Review need identified]) --> Request[Submit proposal and review request]
    Request --> Scope[Confirm scope, outcome, stakeholders, and timing]
    Scope --> Prepare[Gather requirements, models, diagrams, and relevant architecture guidance]
    Prepare --> Review[Review collaboratively against business outcomes, perspectives, principles, patterns, and quality attributes]
    Review --> Assess[Identify impacts, risks, trade-offs, and gaps]
    Assess --> Conforms{Does the proposal conform to applicable architecture guardrails?}
    Conforms -->|Yes| Outcome{Agree review outcome}
    Conforms -->|No| Exception{Is a justified exception for existing or legacy functionality needed?}
    Exception -->|No| Redesign[Request a conforming redesign]
    Redesign --> Prepare
    Exception -->|Yes| Waiver[Prepare waiver with rationale, risks, and divergence/convergence plan]
    Waiver --> Authorized{Is the waiver authorized?}
    Authorized -->|Yes| Outcome
    Authorized -->|No| Redesign
    Outcome -->|Approve| Record[Record decision, rationale, risks, conditions, and actions]
    Outcome -->|Approve with conditions| Record
    Outcome -->|Changes required| Record
    Outcome -->|Decline| Record
    Record --> Communicate[Communicate the decision and assign owners]
    Communicate --> Revisions{Are revisions required?}
    Revisions -->|Yes| Revise[Revise proposal and resubmit]
    Revise --> Prepare
    Revisions -->|No| FollowUp[Track conditions, actions, and any waiver convergence]
    FollowUp --> End([Review closed])
```

| Step | What should be done | Inputs | Outputs |
| --- | --- | --- | --- |
| 1. Initiate the review | Engage the architecture reviewers while the proposal is still taking shape. State the problem, intended business outcome, and reason a review is needed. | Business need or change proposal | Review request and proposal |
| 2. Confirm scope | Agree what is being reviewed, which stakeholders and architecture perspectives are relevant, and when a decision is needed. Keep the scope proportionate to the proposal and its risks. | Review request and proposal; relevant stakeholder information | Review brief |
| 3. Prepare the material | Gather the requirements, existing architecture context, relevant models or diagrams, applicable principles and patterns, and known constraints. Clarify missing information. | Review brief; requirements and outcome statement; architecture models and diagrams; applicable architecture guidance and constraints | Complete review evidence pack, including any identified information gaps |
| 4. Review collaboratively | Work with the delivery team to assess the proposal against its business outcomes, relevant perspectives, principles, patterns, practices, constraints, and quality attributes. Consider alternatives and trade-offs rather than prescribing implementation detail unnecessarily. | Review evidence pack | Review findings and trade-off notes |
| 5. Assess impacts and conformance | Identify affected components, dependencies, risks, gaps, and technical-debt implications. Determine whether the proposal conforms to the applicable architecture guardrails and whether more information is needed. | Review findings; architecture models and diagrams; applicable architecture guidance and constraints | Impact and risk assessment; conformance findings |
| 6. Resolve deviations | If the proposal does not conform, request a conforming redesign unless a justified exception is needed for existing or legacy functionality. A waiver request must explain its rationale and risks and include a divergence/convergence plan; obtain authorization through the appropriate governance. | Conformance findings; impact and risk assessment | Conforming revised proposal, or waiver request with divergence/convergence plan and authorization decision |
| 7. Agree the outcome | Decide whether the proposal is approved, approved with conditions, returned for changes, or declined. State the rationale and any required actions, owners, and decision authority. | Proposal; review findings; impact and risk assessment; waiver authorization if applicable | Review outcome and rationale |
| 8. Record and communicate | Capture the decision and its reasoning in an Architecture Decision Record (ADR); record an authorized waiver and its plan where applicable. Communicate the outcome and assign follow-up owners. | Review outcome and rationale; waiver authorization and plan if applicable | ADR; approved waiver record if applicable; follow-up action and conditions log |
| 9. Follow up and close | Track conditions and agreed actions. For an approved waiver, monitor the convergence plan until the component conforms; close the review when its follow-up is complete. If revisions are required, resubmit the proposal for another review. | ADR; follow-up action and conditions log; waiver record and convergence plan if applicable; revised proposal if resubmitted | Updated action log; closure record and convergence evidence where applicable; resubmitted proposal for another review when required |

## Documents used in the review

The documents below are the review's working inputs and outputs. They can be existing artifacts or concise records created for the review; use and update existing material where it remains accurate rather than duplicating it.

| Document | What it should contain | How it is used |
| --- | --- | --- |
| Business need or change proposal | The problem or opportunity, intended business outcome, proposed change, known scope, and reason for requesting review. | Provides the initial context for triage and gives reviewers a basis for judging whether the design supports the desired outcome. |
| Review request | The proposal being reviewed, requested decision or feedback, delivery contact, and decision timing. | Starts the review and helps reviewers plan their involvement. It may be combined with the proposal. |
| Review brief | Agreed scope, stakeholders, relevant architecture perspectives, review participants, and target decision date. | Keeps preparation and review focused on the right questions and people. |
| Requirements and outcome statement | Relevant business, user, functional, and quality-attribute needs, including measurable outcomes or acceptance criteria where available. | Lets reviewers assess whether the proposal addresses its purpose and important quality attributes. |
| Architecture models and diagrams | Relevant current and proposed components, boundaries, dependencies, interfaces, data flows, and deployment context. | Makes the design and its affected areas understandable; supports impact, dependency, and conformance analysis. |
| Applicable architecture guidance and constraints | The relevant principles, patterns, practices, standards, policies, technical constraints, and any known exceptions. | Defines the guardrails against which the proposal is assessed; include references to authoritative sources. |
| Review evidence pack | An organized collection or set of links to the proposal, requirements, models, guidance, and other review material, with information gaps noted. | Gives participants a shared, review-ready set of evidence; it need not duplicate source documents. |
| Review findings and trade-off notes | Observations about alignment to outcomes and guardrails, alternatives considered, assumptions, strengths, questions, and unresolved gaps. | Supports the impact assessment and makes the reasoning behind the recommendation transparent. |
| Impact and risk assessment | Affected systems or components, dependencies, risks, technical-debt implications, mitigations, and conformance findings. | Informs the decision and helps identify conditions, actions, or a need for redesign or a waiver. |
| Waiver request and divergence/convergence plan | The legacy functionality that cannot currently conform, rationale, risks, scope, authorization requested, and steps and target conditions for reaching conformance. | Justifies a specific exception without making it a general precedent; authorization and progress are tracked through follow-up. Only needed when a waiver is proposed. |
| Revised proposal | The updated design and supporting material addressing review findings or required changes. | Enables reviewers to check that requested changes have been made; it is resubmitted when the outcome requires changes. |
| Review outcome and rationale | The decision category, decision authority, reasoning, conditions, risks accepted, and required actions. | Communicates what was decided and provides the source information for the ADR. |
| Architecture Decision Record (ADR) | The decision, context, considered options, rationale, consequences, status, and links to related proposals or assessments. | Preserves the decision and its reasoning for delivery teams and future architecture changes. |
| Approved waiver record | The authorized exception, scope, rationale, approver, associated risks, and link to the divergence/convergence plan. | Makes the exception visible and bounded; supports governance and tracking until conformance is achieved. It may be recorded within the ADR if that is the established practice. |
| Follow-up action and conditions log | Each condition or action, accountable owner, due date or target, status, and evidence needed to complete it. | Tracks commitments after the decision and shows when the review can be closed. |
| Closure record and convergence evidence | Completion status of review actions and, where applicable, evidence that the waived component has reached the agreed conforming state. | Confirms closure and supports ending or retiring the waiver when convergence is achieved. |

---

This file was generated using the [Create Architecture Review prompt](../../Part2_DesigningAnArchitecturalFramework/Prompts/CreateArchitectureReview.md).