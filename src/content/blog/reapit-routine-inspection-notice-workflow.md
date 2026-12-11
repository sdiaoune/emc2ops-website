---
slug: "reapit-routine-inspection-notice-workflow"
order: 334
pillar: "Property Management Automation"
keyword: "routine inspection scheduling notice workflow"
title: "Reapit Redefined 'Scheduled.' Inspection Notices Need Proof."
seoTitle: "Routine Inspection Scheduling: Notice and Exception Workflow"
meta: "Build a routine inspection workflow that separates due dates, proposed routes, resident notices, delivery receipts, exceptions, and verified system updates."
publishedAt: "2026-12-11"
updatedAt: "2026-12-11"
h1: "An inspection is not scheduled until the resident notice is sent"
problem: "Property managers managing 50+ doors can place an inspection on a calendar while the resident notice is still unsent, undelivered, tied to the wrong unit, or waiting in a staff member's draft folder."
stakes:
  - "Reapit's December 9 Flow '26 recap said its clearer Unscheduled status keeps routine inspections unscheduled until the tenant notice is sent; only then does the inspection move to Scheduled."
  - "Reapit also previewed AI-assisted routine inspection planning that groups nearby properties, proposes efficient runs, prepares notices in bulk, and keeps staff review before anything is sent."
  - "A due date, a proposed appointment, an approved route, a sent notice, successful delivery, resident acknowledgement, and completed inspection are different operating states."
  - "Notice timing, entry rights, accommodations, disputes, safety issues, and local requirements still need trained human review and approved policy."
system:
  - "Trigger from the approved inspection calendar and preserve the property, unit, tenancy, inspection type, due window, source rule, assigned manager, and current contact details."
  - "Use explicit states for due, planning, pending review, notice ready, notice sent, delivery failed, scheduled, reschedule requested, cancelled, completed, and exception."
  - "Group proposed visits only after checking staff coverage, travel constraints, resident or owner preferences, known access conditions, and other approved scheduling rules."
  - "Require a property manager to review the proposed batch, dates, recipients, notice content, delivery channels, and exceptions before any resident communication is released."
  - "Capture the send time, destination, content version, provider response, delivery result, reply, reschedule request, and approved next action without treating a generated draft as a notice."
  - "Write the reviewed status and receipt to the PMS or operating record, read it back, and route mismatches, delivery failures, disputes, accommodations, or uncertain authority to one accountable person."
metrics:
  - "due inspections visible before the scheduling window closes"
  - "time from eligible date to reviewed resident notice"
  - "notices sent to the correct resident and unit"
  - "delivery failures recovered before the proposed visit"
  - "reschedule and exception requests assigned inside target"
  - "scheduled records with a verified notice receipt"
  - "staff minutes spent building routes and notices"
  - "completed inspections reconciled to the operating record"
cta: "If routine inspections still depend on calendar entries, draft notices, and staff memory agreeing by accident, book a 15-minute workflow audit to map the states, review gate, delivery receipts, exceptions, and verified writeback."
bodySections: true
relatedUseCases:
  - label: "How to automate property management"
    href: "/use-cases/how-to-automate-property-management/"
    description: "Choose one bounded workflow, preserve human control, and verify the operational result before expanding."
relatedServices:
  - label: "CRM workflow automation"
    href: "/services/crm-workflow-automation/"
    description: "Keep scheduling events, ownership, exceptions, and communication receipts in the operating record."
faqs:
  - question: "What did Reapit announce about routine inspection scheduling?"
    answer: "Reapit's December 9 Flow '26 recap described a clearer Unscheduled status for routine inspections and previewed AI-assisted planning that can identify inspections needing scheduling, group nearby properties, propose runs, and prepare tenant notices for staff review. Its November update said an inspection remains Unscheduled until the tenant notice is sent."
  - question: "When should a routine inspection become Scheduled?"
    answer: "Use the definition your approved policy and local requirements support. Operationally, do not treat a draft, route proposal, or calendar placeholder as proof. Record who was notified, when, through which approved channel, what was sent, and whether delivery failed or triggered an exception."
  - question: "What can property managers automate in inspection scheduling?"
    answer: "Automation can surface due inspections, check required fields, propose routes and appointment batches, prepare approved notice templates, capture delivery receipts, update records, and route reschedule requests. Staff should review the batch and communication before release."
  - question: "What should remain human-led?"
    answer: "Keep notice-law interpretation, entry disputes, accommodations, complaints, safety concerns, unusual access conditions, owner or resident conflicts, and any uncertain or high-impact decision with trained people following local policy."
related:
  - "property-management-automation-tasks"
  - "property-management-maintenance-scheduling-automation"
  - "property-management-resident-portal-message-automation"
  - "property-management-crm-workflow-automation"
  - "rental-move-in-condition-inspection-workflow"
  - "property-management-move-out-automation"
  - "property-management-ai-implementation-timeline"
  - "reduce-administrative-workload-property-management"
socialHook: "Reapit drew the line: no resident notice, no 'Scheduled' status."
socialImage: "/blog/social-assets/reapit-routine-inspection-notice-workflow.png"
---

Reapit's December 9 Flow '26 recap described a deceptively useful change to routine inspection operations: a clearer **Unscheduled** status. In Reapit's November product update, the company explained the rule more precisely—an inspection stays Unscheduled until the tenant notice is sent, then moves to Scheduled.

Reapit also previewed AI-assisted routine inspection planning that can identify inspections still needing attention, group nearby properties into proposed runs, prepare notices in bulk, and let staff review and adjust the batch before anything is sent.

Those are Reapit product announcements for its market, not an EMC2Ops integration, endorsement, or universal legal standard. The operational lesson travels well: **a date on a calendar is not proof that the resident was notified.** Property managers managing 50+ doors need separate states for due work, proposed schedules, approved notices, delivery results, resident exceptions, and completed inspections.

## Why property managers should care

A manager can drag ten inspections onto Thursday, optimize the driving route, and believe the afternoon is organized. But one resident may have an outdated email, another may need an approved accommodation, a third may have already moved out, and two notices may still be drafts. The calendar looks complete while the workflow is not.

That gap creates avoidable phone calls, rescheduling, resident frustration, and manual reconstruction. It is exactly the kind of coordination problem addressed by [property management automation](/use-cases/how-to-automate-property-management/): define what each state means, give exceptions an owner, and prove the operating record changed.

The same discipline appears in [maintenance scheduling automation](/blog/property-management-maintenance-scheduling-automation/), where a proposed vendor window, resident confirmation, access instructions, and a completed visit cannot be collapsed into one vague status. Routine inspections need their own version of that state model.

## What the Reapit update does not mean

The announcement does not mean AI should decide when a property manager may enter a home. Notice periods, delivery methods, entry authority, resident rights, and documentation requirements vary by jurisdiction and policy. Property teams should use approved local guidance and trained staff rather than borrowing a software label as legal advice.

It also does not mean the shortest route is always the right route. An efficient map can still ignore a resident's confirmed constraint, staff coverage, a property-specific access condition, or a sensitive exception. Optimization should produce a proposal, not silently convert a proposal into communication.

Finally, a sent notice is not the end of the workflow. Delivery can fail. A resident can reply with a conflict. The assigned manager can change. The inspection can be cancelled or completed without the result reaching the PMS. The useful automation is the loop around those events, not merely the batch generator.

## Build an explicit inspection state model

Start with states staff can distinguish without reading a notes field:

1. **Due:** the inspection falls inside an approved planning window.
2. **Planning:** required property, tenancy, staff, and contact data are being checked.
3. **Pending review:** a proposed date, route, recipient list, and notice batch are ready for a manager.
4. **Notice ready:** the content and channel are approved but not yet released.
5. **Notice sent:** the approved communication left through the intended channel.
6. **Delivery failed or exception:** the message bounced, the identity is uncertain, or a person raised an issue.
7. **Scheduled:** the record meets the team's approved definition, including the notice evidence it requires.
8. **Completed, cancelled, or reschedule requested:** the next operational path is visible and owned.

The key is not the exact labels. It is that staff can tell the difference between planned work and resident-facing action. The [property management automation tasks guide](/blog/property-management-automation-tasks/) uses the same input-output-approval pattern: capture the inputs, prepare the action, require the right approval, and record the result.

## Require the right fields before route planning

Before grouping properties, validate the property and unit, active tenancy, inspection type, due window, source rule, assigned manager, current resident contacts, approved delivery channels, known access conditions, resident or owner preferences, and any existing exception.

If the resident record conflicts with the tenancy record, stop. If the delivery channel is missing, route the case for correction. If the inspection already moved or was completed outside the proposed batch, remove it rather than sending a stale notice.

This is where [CRM workflow automation](/blog/property-management-crm-workflow-automation/) matters even when the PMS remains the system of record. The workflow needs a durable event trail: what triggered the inspection, which record was used, who approved the notice, what was sent, and what happened next.

## Automate the proposal, preserve the review gate

Automation can surface eligible inspections, group nearby properties, respect defined staff and travel constraints, prepare candidate times, populate approved notice templates, and flag records missing required fields. That can remove hours of sorting and copying.

Before release, a property manager should review the full batch: properties, units, recipients, dates, inspectors, content version, delivery channels, conflicts, and suppressed records. The review should create a receipt with the approver, time, version, and authorized actions.

Keep trained people responsible for entry disputes, accommodations, complaints, safety issues, legal or lease interpretation, unusual access conditions, disputed identity, and any case where the available evidence does not support an automated action. A workflow can assemble and route those cases. It should not improvise the decision.

## Capture delivery and resident response

Sending is an event, not a conclusion. Store the provider response, delivery result when available, destination used, content version, and any resident reply. A bounce should create owned recovery work. A reschedule request should update the proposed visit and suppress reminders tied to the old time. An opt-out or channel restriction should be reconciled across every active sequence.

The [resident portal message workflow](/blog/property-management-resident-portal-message-automation/) provides a useful model for acknowledgement, classification, routing, and escalation. The inspection record should also link replies to the correct property and visit instead of leaving staff to match an email thread by memory.

After each update, read the destination record back. Confirm the inspection state, notice timestamp, assigned manager, current appointment, exception owner, and next action. A successful send call or API response is not proof that the right tenancy now shows the right status.

## Related workflows to review next

- Use the [move-in condition inspection workflow](/blog/rental-move-in-condition-inspection-workflow/) to preserve the baseline, evidence, review, and resident acknowledgement at the start of a tenancy.
- Apply [move-out automation](/blog/property-management-move-out-automation/) when inspection scheduling intersects with possession, keys, utilities, make-ready work, or deposit review.
- Reduce queue-building and copy-paste through the [administrative workload reduction workflow](/blog/reduce-administrative-workload-property-management/).
- Pilot one office or inspection type with the [property management AI implementation timeline](/blog/property-management-ai-implementation-timeline/) before expanding across a portfolio.
- Use [maintenance intake automation](/blog/property-management-maintenance-intake-automation/) when an inspection reveals a repair that needs a separate work order, urgency review, access packet, and accountable owner.
- Keep visit changes synchronized with [maintenance status update automation](/blog/property-management-maintenance-status-update-automation/) rather than asking residents to reconstruct what changed.

## Measure whether the workflow stayed true

Track due inspections surfaced before the planning window closes, time from eligibility to reviewed notice, correct-recipient rate, delivery failures recovered before the visit, reschedule requests assigned inside target, scheduled records with a verified notice receipt, staff minutes spent building routes and notices, and completed inspections reconciled to the operating record.

Test normal and difficult cases before expanding: one active tenancy, a stale email, a duplicate resident contact, an accommodation, a delivery failure, a resident reply, a changed inspector, a cancelled visit, a completed inspection missing from the PMS, and a property that should not enter the batch. Every case should finish with either a verified state or an accepted human exception.

Reapit's product update makes the state change timely. The evergreen lesson is more important: "scheduled" should describe an operational fact, not staff intent. When the notice, receipt, exception, and system record agree, the calendar becomes trustworthy.

If routine inspections still depend on calendar entries, draft notices, and staff memory agreeing by accident, book a 15-minute workflow audit. EMC2Ops will map the states, review gate, delivery receipts, exceptions, and verified writeback.

## Sources

- [Reapit: Flow '26 recap—AI, Sales and Property Management](https://www.reapit.com.au/post/flow-26-recap-everything-in-motion)
- [Reapit: September '26 update with inspection workflow changes](https://www.reapit.com.au/post/what-we-launched-in-september-2026)
