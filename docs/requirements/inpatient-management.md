# Inpatient Management – illustrative requirements

> **Portfolio reconstruction:** These examples are based on the contributor's account of the patient journey. They are not original approved hospital requirements, production specifications or clinical protocols. They translate observed workflow descriptions into illustrative system requirements.

## Business objective

Support the inpatient journey, improve access to patient information for authorised hospital staff, and provide workflow visibility across admission, clinical care, discharge and bed turnover.

## Illustrative functional requirements

| ID | Requirement |
|---|---|
| IP-FR-01 | The system should support capturing available patient information and creating or updating a digital inpatient record during admission. |
| IP-FR-02 | The emergency admission workflow should allow patient information to be captured while immediate emergency attention is underway; completion of record capture should not be represented as a prerequisite for immediate care. |
| IP-FR-03 | The system should support recording non-emergency inpatient admission and assignment to the General Ward based on available bed information. |
| IP-FR-04 | The system should support maintaining department bed capacity and occupied/available bed information for admission and placement activities. |
| IP-FR-05 | The system should support recording the specialist department selected by the doctor following patient assessment and the outcome of the relevant bed-availability check. |
| IP-FR-06 | The system should support recording a patient's responsible/attending doctor and making assigned-patient information available to the relevant medical officer. |
| IP-FR-07 | Authorised clinical staff should be able to retrieve a patient's record using supported identifiers, including patient name or bed number. |
| IP-FR-08 | The system should display previously recorded clinical remarks and care updates to authorised medical officers reviewing the patient. |
| IP-FR-09 | The system should identify the staff member who entered each clinical update and make saved updates available to other authorised medical officers without a separate Medical Records Team approval step. |
| IP-FR-10 | The system should support department-specific clinical record categories, including diagnosis, laboratory results and medication administration where applicable. |
| IP-FR-11 | The system should support recording laboratory test requests entered by the attending doctor and notifying the Laboratory Team of a new request. |
| IP-FR-12 | The system should support recording laboratory test details and uploaded results, including available test, sample, personnel and date information. |
| IP-FR-13 | When a requested laboratory result is uploaded, the system should notify the medical team assigned to the patient, including the attending doctor, nurse and other concerned clinical personnel. |
| IP-FR-14 | The system should support documenting a doctor's interpretation or remark following result review, whether review occurs after notification or during a subsequent ward round. |
| IP-FR-15 | The system should support recording the outcome of clinical review and ward-round discussions in the patient's history, including an agreed treatment recommendation or a decision not to change treatment. |
| IP-FR-16 | The system should support restricted access to the separate clinical discussion record for the designated senior medical professionals described by the hospital workflow. The exact permission model requires validation. |
| IP-FR-17 | When a doctor changes a patient's medication, treatment or care instruction, the system should notify the Nursing Team through the HMS and the general Nursing Team email channel. |
| IP-FR-18 | The system should present HMS notifications relating to patients handled by the nurse when the nurse logs in. |
| IP-FR-19 | The system should support the Nurse-in-Charge recording discontinuation of the previous treatment on the doctor's recommendation and details of the new treatment as performed by the nurse. |
| IP-FR-20 | The system should support recording a doctor's confirmation that the patient is ready for discharge and notifying the Medical Records Team and Nursing Team. |
| IP-FR-21 | The system should support sending the relevant patient record and billing details to the Billing Department for financial clearance. |
| IP-FR-22 | The system should support recording insurance coverage/claim acceptance confirmation and notifying the Nursing Team and Medical Records Team of the clearance update. |
| IP-FR-23 | The system should support recording direct-payment confirmation entered by the Nursing Team after receipt of the payment evidence and notifying the Medical Records Team and Billing Department. |
| IP-FR-24 | The system should support recording a bed as unavailable during housekeeping turnover after a patient leaves, and updating it to Vacant following the Housekeeping Manager's update and Ward Nurse/Matron validation. |
| IP-FR-25 | The system should support notifying the Medical Records Team when the bed-status update has been validated. |

## Illustrative business rules and workflow notes

- Emergency patient care begins in the ER; available patient information is captured while immediate attention proceeds.
- For non-emergency admissions, the General Ward is the initial placement described in the workflow. The system uses bed availability information to support allocation.
- The doctor determines the appropriate specialist department based on the patient's condition. Bed availability informs whether internal placement is possible.
- Where the required specialist department has no bed and the patient is stable, the patient may be referred to another hospital. The workflow for an unstable patient in this circumstance has not been established.
- Clinical result review is case-dependent: a doctor may review a result after upload notification or during a subsequent ward round.
- The clinical history and the restricted record of a senior clinical discussion serve different purposes and should not be treated as interchangeable.
- A bed is held for approximately 24 hours for housekeeping after a patient leaves. Elapsed time alone does not make it vacant; housekeeping completion, the manager's update and ward nursing validation are required.
- Discharge readiness and financial clearance are separate stages. The doctor confirms readiness; Billing coordinates the applicable insurance or direct-payment route.

## Safeguards and limitations

These illustrative requirements do not define clinical decision support, clinical permissions, retention rules, immutable audit logging, interoperability standards, detailed emergency procedures, insurer integration, payment-gateway integration, or the exact technical implementation. The restricted-access model and any additional regulatory or clinical safeguards require validation by the hospital's authorised stakeholders.