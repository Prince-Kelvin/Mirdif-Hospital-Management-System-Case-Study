# Business Requirements Document (BRD) – Inpatient Management

> **Portfolio reconstruction notice:** This BRD is a retrospective, illustrative document reconstructed from the contributor's account of analysis and delivery work at Mirdif Private Hospital. It is not the hospital's original BRD, an approved business specification, a clinical protocol or evidence of the hospital's internal configuration. It contains no patient information. Business requirements and process descriptions should be validated by authorised hospital stakeholders before being treated as operational requirements.

## 1. Document control

| Item | Description |
|---|---|
| Document title | Business Requirements Document – Inpatient Management |
| Organisation / case-study context | Mirdif Private Hospital, Dubai, UAE |
| Business area | Inpatient Management |
| Document type | Reconstructed portfolio artefact |
| Status | Illustrative – not formally approved |
| Prepared from | Retrospective process knowledge and reconstructed workflow/requirements artefacts |
| Business Analyst contribution | Requirements analysis, workflow documentation, BA team leadership and stakeholder coordination |

### 1.1 Purpose

This document describes the business need, objectives, scope, stakeholders, high-level requirements, business rules, dependencies and unresolved questions associated with the inpatient-management capabilities analysed for the Hospital Management System (HMS).

It provides a business-level view of the process and establishes a foundation for the more detailed workflow, functional requirements, backlog and UAT examples contained in this portfolio case study.

### 1.2 Intended audience

The intended audience for this reconstructed artefact includes business analysts, product and project stakeholders, hospital operational representatives, clinical representatives, delivery teams and portfolio reviewers. It is not intended to direct clinical practice.

## 2. Business background and context

The inpatient journey involves several teams and hand-offs, beginning with patient arrival and admission and continuing through clinical assessment, ward or specialist-department placement, ongoing care, discharge and bed turnover.

The process includes two initial admission routes:

- Emergency patients may arrive by ambulance and require immediate attention in the Emergency Room (ER). Available patient information is captured while care is underway; record completion is not a prerequisite for immediate emergency attention.
- Non-emergency walk-in or referred patients are initially assigned to the General Ward, with bed allocation informed by occupied and available bed information.

Following emergency stabilisation, or consultation in a non-emergency case, the doctor determines the appropriate specialist department based on the patient's condition. Bed availability informs whether the patient can be placed internally. A stable patient may be referred to another hospital if the required specialist department has no available bed.

During the inpatient stay, doctors and other authorised staff need access to relevant patient history and a way to record their contributions. The process also involves laboratory requests and results, medication and treatment changes, coordinated ward rounds, senior clinical discussions, discharge notifications and financial clearance.

When a patient leaves a bed, the bed is held while housekeeping prepares it. It becomes available only after the relevant housekeeping update and ward nursing validation.

## 3. Business problem and opportunity

### 3.1 Business needs identified

The process analysis identified the following business needs:

1. **Timely patient information capture:** The hospital needs to create or update an inpatient record even when emergency care must begin before all patient details are available.
2. **Visibility of placement and capacity:** Staff involved in admission and placement need visibility of department bed capacity and occupied/available beds.
3. **Continuity of care:** Doctors and authorised clinical staff need access to previous clinical remarks, treatment information and relevant results when reviewing a patient.
4. **Clear responsibility for updates:** Patient-history entries need to identify the staff member who entered them.
5. **Coordinated clinical follow-up:** Relevant clinical personnel need to be notified when requested laboratory results become available or when a doctor changes treatment, medication or care instructions.
6. **Documented clinical decisions:** The patient's history needs to reflect the outcome of clinical review, while restricted senior clinical discussion records need separate access controls.
7. **Coordinated discharge and financial clearance:** Clinical readiness for discharge must be communicated to the relevant teams, and financial clearance must be confirmed through the applicable insurance or direct-payment route.
8. **Controlled bed turnover:** A bed must not be treated as available until housekeeping preparation is complete and the designated ward nursing role validates the status update.

### 3.2 Opportunity

The HMS provides an opportunity to support these hand-offs through digital patient records, assignment and bed information, recorded clinical updates, notifications and documented clearance steps. The business intent is to improve the availability and continuity of information across the inpatient journey and make operational status more visible to the teams involved.

No quantified benefit, processing-time reduction or financial saving is claimed in this reconstructed document.

## 4. Business objectives and expected outcomes

The inpatient-management capability is intended to:

- Support the capture and maintenance of digital inpatient records.
- Support admission and placement decisions with bed-capacity information.
- Make relevant patient history available to authorised medical officers and clinical staff.
- Support continuity when responsibility for a patient changes between doctors.
- Provide a record of who entered patient updates.
- Support communication between doctors, nurses, laboratory personnel, Medical Records and other involved departments.
- Distinguish clinical discharge readiness from financial clearance.
- Support accurate bed-status updates following housekeeping and validation.

Expected qualitative outcomes include more accessible patient information, better coordination across the teams involved in inpatient care, clearer visibility of patient and bed status, and a more structured discharge hand-off.

## 5. Scope

### 5.1 In scope

The reconstructed business scope covers the following inpatient-management process areas:

- Emergency and non-emergency inpatient arrival and initial admission.
- Capture and maintenance of the initial digital patient record.
- General Ward allocation and doctor-led specialist-department selection.
- Bed-capacity and occupied/available-bed information used during placement.
- Recording the responsible or attending doctor and assigned-patient visibility.
- Retrieval of patient records using patient name or bed number.
- Review of previous clinical remarks and updates.
- Identification of the staff member who entered a record update.
- Department-specific clinical record categories, including diagnosis, laboratory results and medication administration.
- Doctor-requested laboratory tests, laboratory result upload and notifications to the assigned care team.
- Clinical review and ward-round outcomes recorded in the patient's history.
- Separate restricted records of senior clinical discussion.
- Notifications to the Nursing Team when treatment, medication or care instructions change, including HMS and general Nursing Team email notifications.
- Nurse-in-Charge documentation of implementation of a treatment change.
- Doctor-confirmed discharge readiness and notifications to Medical Records and Nursing.
- Transfer of patient and billing details to Billing for financial clearance.
- Insurance and direct-payment clearance routes.
- Bed turnover, housekeeping preparation, Housekeeping Manager update, Ward Nurse/Matron validation and Medical Records notification.

### 5.2 Out of scope

The following are not defined by this BRD and should not be inferred from the reconstructed workflow:

- Clinical diagnosis, triage criteria, treatment protocols or clinical decision-making rules.
- Detailed emergency stabilisation, ambulance dispatch or inter-hospital transfer protocols.
- The clinical process for an unstable patient when the required specialist department has no available bed.
- Outpatient, theatre, pharmacy, radiology, laboratory operations beyond the described inpatient test-request/result hand-off, or other hospital modules not covered here.
- Detailed insurer, payment-gateway, accounting or banking integrations.
- Technical architecture, database schema, APIs, infrastructure, cybersecurity controls or hosting configuration.
- Detailed role-permission matrices, identity management, retention schedules or regulatory compliance specifications.
- Detailed reporting, analytics and performance dashboards.
- Any claim that the described workflow represents every department or every exception handled by the hospital.

## 6. Stakeholders and business roles

The following roles were identified in the process account. The table describes their observed or implied business involvement; it does not establish a formal organisational hierarchy or a complete access-control model.

| Stakeholder / role | Business involvement |
|---|---|
| Patient | Receives inpatient care and is subject to admission, treatment, discharge and bed-placement processes. |
| Ambulance service personnel | Provide available patient or incident information during emergency arrival handover. |
| Doctor / attending doctor | Assesses the patient, selects the appropriate specialist department, reviews history, records clinical findings and treatment, requests laboratory tests and confirms discharge readiness. |
| Senior consultant | May observe ward rounds and provide recommendations for clinical discussion. |
| Nursing Team | Receives and implements treatment changes, records medication administration and participates in patient care and discharge coordination. |
| Nurse-in-Charge | Records the implementation of changed treatment in the patient history, including discontinuation of the previous treatment and details of the new treatment performed. |
| Ward Nurse / Matron | Validates the bed-status update after housekeeping preparation. |
| Medical Records Team | Obtains available patient details and creates or updates the initial digital record; receives relevant admission, discharge and bed-status notifications. |
| Laboratory Team | Receives doctor-requested tests, performs tests and uploads results with available test and sample details. |
| Billing Department | Receives patient and billing details and coordinates financial clearance through insurance or direct payment. |
| Accounts Department | Receives direct payments and issues payment receipts. |
| Housekeeping Team | Cleans and prepares beds after patient departure. |
| Housekeeping Manager | Updates the bed record in the HMS after housekeeping preparation. |
| Medical Director and designated senior medical professionals | Have restricted access to the separate record of senior clinical discussion, as described in the process account. |
| Department / hospital management | Provides operational oversight and business direction; specific approval responsibilities are not defined in this reconstruction. |
| Business Analyst / delivery team | Elicits and documents requirements, maps workflows, clarifies business rules and supports delivery and UAT. The contributor also performed BA team-lead and Scrum Master responsibilities. |

## 7. High-level business requirements

The requirements below express business capabilities rather than detailed technical design. They are reconstructed for portfolio demonstration and have not been formally approved by the hospital.

| ID | Business requirement |
|---|---|
| BR-INP-01 | The inpatient process must support both emergency and non-emergency admission routes. |
| BR-INP-02 | Emergency patient information must be capturable while immediate care proceeds; completion of administrative record capture must not be treated as a precondition for emergency attention. |
| BR-INP-03 | The inpatient process must support initial General Ward placement for non-emergency walk-in or referred patients, informed by bed availability. |
| BR-INP-04 | The doctor must determine the appropriate specialist department based on the patient's condition; bed availability must inform the placement outcome. |
| BR-INP-05 | Relevant staff must be able to identify patient assignment and access the patient's digital inpatient record for their work. |
| BR-INP-06 | Authorised clinical staff must be able to review relevant previous patient-history entries and contribute updates during the inpatient stay. |
| BR-INP-07 | Patient-history updates must identify the staff member who entered each update and be available to other authorised medical officers without a separate Medical Records Team approval step. |
| BR-INP-08 | The clinical record must support department-relevant categories and the recording of diagnosis, laboratory results and medication administration where applicable. |
| BR-INP-09 | Doctor-requested laboratory tests must be communicated to the Laboratory Team, and uploaded results must be brought to the attention of the assigned care team. |
| BR-INP-10 | Clinical review outcomes must be recorded in the patient's history, while the separate record of designated senior clinical discussions must have restricted visibility. |
| BR-INP-11 | Changes to medication, treatment or care instructions made by a doctor must be communicated to the Nursing Team through the HMS and the general Nursing Team email channel. |
| BR-INP-12 | The Nursing Team must be able to document implementation of a treatment change, including the Nurse-in-Charge's record of the previous treatment being discontinued and the new treatment performed. |
| BR-INP-13 | The process must distinguish the doctor's confirmation of discharge readiness from the subsequent financial-clearance process. |
| BR-INP-14 | The Billing Department must be able to coordinate the applicable insurance or direct-payment clearance route and communicate the resulting status to the relevant teams through the described record updates and notifications. |
| BR-INP-15 | A bed must remain unavailable during housekeeping turnover and must only be marked Vacant after the Housekeeping Manager's update and Ward Nurse/Matron validation. |
| BR-INP-16 | The Medical Records Team must receive the relevant validated bed-status notification. |

Detailed functional requirements are documented separately in [Inpatient Management – illustrative requirements](../requirements/inpatient-management.md).

## 8. Business rules and process constraints

1. Emergency patients are taken directly to the ER for immediate attention.
2. Available patient details are obtained from the ambulance team while emergency care proceeds.
3. Non-emergency walk-in or referred inpatients are initially assigned to the General Ward, with bed allocation informed by available and occupied-bed information.
4. The doctor determines the appropriate specialist department based on the patient's condition.
5. Internal specialist placement depends on bed availability in the doctor-selected department.
6. A stable patient may be referred to another hospital where the required specialist department has no available bed. The process for an unstable patient in this situation remains undefined.
7. Doctors can retrieve patient records using patient name or bed number, according to the process account.
8. Saved clinical remarks and updates are visible to other authorised medical officers without a separate Medical Records Team approval step.
9. Each recorded update identifies the person who entered it. This statement does not imply an immutable audit log or formal version-history capability.
10. Laboratory-result review may occur after the upload notification or during a subsequent ward round, depending on the case.
11. The attending doctor remains primarily responsible for the treatment plan described in the workflow. Senior consultant recommendations are discussed and are not automatically adopted.
12. The patient's history records the outcome of the clinical discussion; the separate meeting record is restricted to designated senior medical professionals.
13. A doctor changing medication, treatment or care instructions triggers notifications to the Nursing Team through the HMS and general Nursing Team email.
14. The Nurse-in-Charge records the discontinuation of the previous treatment on the doctor's recommendation and the new treatment as performed by the nurse.
15. The doctor confirms discharge readiness. Financial clearance is a separate process coordinated by Billing.
16. For insurance, Billing confirms coverage and claim acceptance with the insurer before updating the patient record with the clearance confirmation.
17. For direct payment, the responsible representative pays Accounts and presents the receipt to Nursing; Nursing records payment confirmation.
18. When a patient leaves a bed through discharge, referral/transfer or death, the bed is held for approximately 24 hours for housekeeping preparation.
19. The approximate 24-hour hold is not an automatic vacancy trigger. Housekeeping preparation, the Housekeeping Manager's update and Ward Nurse/Matron validation precede the Vacant status.
20. The Medical Records Team is notified after the bed-status update is validated.

## 9. Assumptions, dependencies and constraints

### 9.1 Assumptions used in this reconstruction

- The described workflows represent the contributor's recollection of observed business processes and are not an exhaustive process inventory.
- The HMS supports digital inpatient records, patient assignment and bed-status information as described.
- The notifications described were system behaviours observed or reported by the contributor; the exact technical mechanism is not established.
- The role labels in this document are functional labels and may not correspond exactly to formal job titles or permission groups.

### 9.2 Dependencies

- Timely information from ambulance personnel or the patient/representative for initial record capture.
- Doctor assessment and decision-making for specialist placement, treatment changes and discharge readiness.
- Accurate bed-capacity and occupancy information.
- Nursing participation in patient care, treatment implementation and payment-confirmation updates.
- Laboratory completion and upload of requested test results.
- Billing and insurer confirmation for insured patients.
- Accounts payment and receipt evidence for direct-payment patients.
- Housekeeping completion and the required manager and ward nursing bed-status updates.
- Availability of the HMS and its notification channels.

### 9.3 Constraints and considerations

- Emergency care must not be delayed by incomplete administrative information.
- Bed capacity can constrain specialist placement.
- Clinical review timing varies according to the patient's case.
- Discharge depends on both clinical readiness and completion of the applicable financial-clearance route described.
- Bed availability is constrained by housekeeping turnover and validation, not simply by patient departure or elapsed time.
- The detailed technical, regulatory, security and clinical-control requirements have not been established by the source account.

## 10. Risks and unresolved questions

The following items require confirmation before this document could be used as an implementation baseline:

| Ref | Risk / unresolved question | Why it matters |
|---|---|---|
| RQ-01 | What is the approved workflow when a patient is not stable for transfer and the required specialist department has no bed? | This is a potentially high-risk clinical and operational exception not established by the available account. |
| RQ-02 | What exact roles and permissions govern access to patient records and restricted senior clinical discussion records? | The broad visibility description is not a complete access-control specification. |
| RQ-03 | What is the exact record structure and which clinical categories apply to each department? | The examples confirmed are not an exhaustive clinical data model. |
| RQ-04 | What fields are mandatory for an admission when patient identity or other details are initially unavailable? | Needed to define safe and usable emergency registration rules. |
| RQ-05 | How are bed capacity, occupancy and bed status maintained when there are exceptional or concurrent changes? | Needed to avoid inconsistent placement and availability information. |
| RQ-06 | What happens if a bed-preparation update or Ward Nurse/Matron validation is delayed or rejected? | Needed to define exception handling and escalation. |
| RQ-07 | What are the exact recipients, delivery guarantees and failure-handling rules for HMS and email notifications? | Notification behaviour is described at a business level only. |
| RQ-08 | What are the detailed insurer verification, claim rejection, partial coverage and dispute processes? | Only the basic accepted-claim route is captured. |
| RQ-09 | What is the approved discharge process when financial clearance is delayed or disputed? | The process account does not define exception handling. |
| RQ-10 | What audit, retention, privacy, security and regulatory controls apply to clinical records and restricted meeting records? | These controls require formal validation and must not be inferred from the limited observed behaviour. |
| RQ-11 | Are there additional transfer, death, readmission or bed-turnover exceptions that should be included? | The documented process may not cover every operational scenario. |

## 11. High-level acceptance considerations

The business capability would be considered to address the scope of this reconstructed BRD when representative scenarios demonstrate that:

- Emergency and non-emergency admission routes can be represented without making complete record capture a prerequisite for immediate emergency attention.
- Bed information can support initial and specialist-department placement.
- Authorised clinical staff can retrieve patient records and review previous updates.
- Saved updates identify their contributor and are available to other authorised medical officers as described.
- Laboratory requests, result uploads and assigned-care-team notifications can be represented.
- Clinical outcomes and restricted senior clinical discussion records are handled as distinct record types with appropriate access restrictions.
- Treatment changes generate the described nursing notifications and can be documented as implemented.
- Discharge readiness and financial clearance are treated as distinct stages for insurance and direct-payment scenarios.
- Bed turnover includes housekeeping preparation and the required validation before the bed becomes Vacant.

These are high-level acceptance considerations, not evidence of completed historical UAT or formal hospital sign-off. The illustrative UAT scenarios in this repository provide sample test coverage.

## 12. Related portfolio artefacts

| Artefact | Purpose |
|---|---|
| [Inpatient journey workflow](../workflows/inpatient-journey.md) | Reconstructed end-to-end process narrative and workflow. |
| [Inpatient journey swimlane diagram](../../diagrams/inpatient-journey.mmd) | Visual representation of the principal process participants and hand-offs. |
| [Inpatient functional requirements](../requirements/inpatient-management.md) | More detailed illustrative functional requirements and business rules. |
| [Illustrative backlog](../agile/illustrative-backlog.md) | Example user stories and acceptance criteria derived from the analysis. |
| [Illustrative UAT scenarios](../testing/illustrative-uat-scenarios.md) | Example user acceptance test scenarios. |
| [Inpatient requirements traceability matrix](../traceability/inpatient-requirements-traceability-matrix.md) | Mapping between functional requirements, backlog stories and UAT scenarios. |
| [Role and delivery contribution](role-and-delivery.md) | Summary of the contributor's BA leadership, Scrum and delivery responsibilities. |

## 13. Review and approval

This reconstructed portfolio document has no hospital approval or sign-off.

| Review role | Name | Decision / comments | Date |
|---|---|---|---|
| Business owner | To be confirmed | Not obtained | — |
| Clinical representative | To be confirmed | Not obtained | — |
| Operations representative | To be confirmed | Not obtained | — |
| IT / product representative | To be confirmed | Not obtained | — |
| Business Analyst | Portfolio reconstruction by contributor | Illustrative artefact only | — |

---

**Document limitation:** This BRD records business needs and process understanding at a high level. It does not replace clinical governance, hospital policy, a formally approved requirements baseline, detailed functional specifications or technical design.
