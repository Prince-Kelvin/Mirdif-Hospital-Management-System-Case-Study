# Inpatient Management – Requirements Traceability Matrix

> **Portfolio reconstruction:** This matrix links the illustrative inpatient requirements to the synthetic backlog stories and UAT scenarios in this repository. It is a reconstructed demonstration of traceability, not the hospital's original requirements traceability matrix, Jira backlog or historical test evidence.

## Purpose

The matrix demonstrates how each identified inpatient functional requirement is carried through:
1. **Requirement:** the illustrative functional requirement (IP-FR).
2. **User story:** the backlog item that expresses the user need.
3. **Acceptance criteria:** the acceptance criteria attached to that story.
4. **UAT scenario:** the scenario intended to verify the expected behaviour.

## Traceability matrix

| Requirement ID | Requirement area | Linked user story | Acceptance criteria reference | Linked UAT scenario(s) |
|---|---|---|---|---|
| IP-FR-01 | Admission record capture | IP-01 – Admission | IP-01 AC | UAT-IP-01 |
| IP-FR-02 | Emergency care and concurrent information capture | IP-01 – Admission | IP-01 AC | UAT-IP-01 |
| IP-FR-03 | Non-emergency admission to General Ward | IP-01 – Admission | IP-01 AC | UAT-IP-02 |
| IP-FR-04 | Department bed capacity and occupancy | IP-02 – Bed allocation | IP-02 AC | UAT-IP-03 |
| IP-FR-05 | Doctor-led specialist placement and bed check | IP-03 – Specialist placement | IP-03 AC | UAT-IP-04 |
| IP-FR-06 | Assigned doctor and assigned-patient visibility | IP-04 – Assigned patients | IP-04 AC | UAT-IP-05 |
| IP-FR-07 | Patient record retrieval by name or bed number | IP-05 – Patient record retrieval | IP-05 AC | UAT-IP-06 |
| IP-FR-08 | Review of previous clinical history | IP-06 – Clinical history | IP-06 AC | UAT-IP-07; UAT-IP-13 |
| IP-FR-09 | Contributor identification and update visibility | IP-07 – Clinical update traceability | IP-07 AC | UAT-IP-08 |
| IP-FR-10 | Department-specific clinical record categories | IP-20 – Clinical record categories | IP-20 AC | UAT-IP-23 |
| IP-FR-11 | Doctor's laboratory request and lab notification | IP-08 – Laboratory request | IP-08 AC | UAT-IP-09 |
| IP-FR-12 | Laboratory result and sample details | IP-21 – Laboratory result details | IP-21 AC | UAT-IP-24 |
| IP-FR-13 | Result-upload notification to assigned care team | IP-09 – Laboratory result notification | IP-09 AC | UAT-IP-10 |
| IP-FR-14 | Doctor's result interpretation or remark | IP-10 – Result review | IP-10 AC | UAT-IP-11; UAT-IP-12 |
| IP-FR-15 | Documented ward-round or clinical-review outcome | IP-11 – Ward-round outcome | IP-11 AC | UAT-IP-16 |
| IP-FR-16 | Restricted clinical discussion record | IP-12 – Restricted clinical meeting record | IP-12 AC | UAT-IP-17 |
| IP-FR-17 | Nursing notification of treatment changes | IP-13 – Treatment-change notification | IP-13 AC | UAT-IP-14 |
| IP-FR-18 | HMS notifications for patients handled by the nurse | IP-13 – Treatment-change notification | IP-13 AC | UAT-IP-14 |
| IP-FR-19 | Nurse-in-Charge treatment implementation record | IP-14 – Treatment implementation record | IP-14 AC | UAT-IP-15 |
| IP-FR-20 | Discharge readiness and team notification | IP-15 – Discharge readiness | IP-15 AC | UAT-IP-18 |
| IP-FR-21 | Patient record and billing handoff | IP-22 – Billing handoff | IP-22 AC | UAT-IP-25 |
| IP-FR-22 | Insurance clearance update and notifications | IP-16 – Insurance clearance | IP-16 AC | UAT-IP-19 |
| IP-FR-23 | Direct-payment confirmation and notifications | IP-17 – Direct-payment clearance | IP-17 AC | UAT-IP-20 |
| IP-FR-24 | Bed held during housekeeping and released after validation | IP-18 – Bed turnover; IP-19 – Bed-status validation | IP-18 AC; IP-19 AC | UAT-IP-21; UAT-IP-22 |
| IP-FR-25 | Medical Records Team notification after bed validation | IP-19 – Bed-status validation | IP-19 AC | UAT-IP-22 |

## Coverage summary

- **25 of 25** illustrative functional requirements are linked to at least one backlog story.
- **25 of 25** illustrative functional requirements are linked to at least one UAT scenario.
- The result-review requirement is linked to both review paths: after notification and during a subsequent ward round.
- Bed turnover is linked to both the hold/preparation condition and the subsequent validation/vacancy step.
- Treatment-change notification coverage includes the general Nursing Team email and the HMS view for patients handled by the logged-in nurse.

## Traceability notes and limitations

- The IDs are portfolio identifiers created for this reconstructed case study; they are not original hospital IDs.
- Each backlog story currently has one concise acceptance-criteria statement, referenced by its story ID above.
- A UAT scenario indicates intended verification coverage. It does not mean that the scenario was executed, passed, signed off or formed part of the historical hospital UAT.
- The matrix demonstrates requirement-to-test traceability. It does not establish technical implementation details, test evidence, defect status, production configuration or clinical approval.
- The restricted-access requirement remains subject to confirmation of the exact authorised roles and permission rules by appropriate hospital stakeholders.

## Related artefacts

- [Inpatient functional requirements](../requirements/inpatient-management.md)
- [Illustrative product backlog](../agile/illustrative-backlog.md)
- [Illustrative UAT scenarios](../testing/illustrative-uat-scenarios.md)
- [Inpatient workflow narrative](../workflows/inpatient-journey.md)
- [Inpatient swimlane diagram](../../diagrams/inpatient-journey.mmd)
