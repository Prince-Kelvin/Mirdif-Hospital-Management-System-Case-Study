# Illustrative product backlog

> **Synthetic portfolio example:** These backlog items are newly written for demonstration. They are not original Jira tickets, actual sprint commitments or historical estimates from Mirdif Private Hospital.

| ID | Epic | Illustrative user story | Acceptance criteria |
|---|---|---|---|
| SCM-01 | Department stock | As an authorised department user, I want to view my department's available consumable quantity so that I understand current stock. | Given an authorised user, when they open the department stock view, then only the relevant department's permitted stock information is displayed. |
| SCM-02 | Consumables request | As an authorised department user, I want to submit a consumables request so that supplies can be requested without visiting the central store. | Given an authorised user, when they submit a valid request, then the system records it and makes its status available according to the configured workflow. |
| SCM-03 | Replenishment | As a department user, I want to identify when stock reaches its replenishment threshold so that I can request more supplies. | Given a configured threshold, when available stock reaches or falls below it, then the system indicates that replenishment may be required. |
| IP-01 | Admission | As an authorised admissions user, I want to record inpatient admission information so that the inpatient journey can be managed digitally. | Given a valid admission, when required information is entered, then the system saves the inpatient record according to configured validation rules. |
| IP-02 | Ward assignment | As an authorised user, I want to record a patient's ward or department assignment so that relevant staff can identify where the patient is assigned. | Given an inpatient record, when an authorised user records an assignment, then it is saved and visible to permitted users. |
| IP-03 | Patient information | As an authorised clinician, I want to access the latest available patient information so that I can review the record during care. | Given an authorised clinician, when they access the relevant inpatient record, then the latest available information permitted for their role is displayed. |

## Example refinement checklist
- Is the user/persona clear?
- Is the business need explicit?
- Is the scope testable?
- Are acceptance criteria observable?
- Are dependencies and assumptions identified?
- Has the relevant stakeholder clarified the requirement?
- Has the item been reviewed before product-backlog inclusion?

No sprint estimates, sprint dates or historical completion statuses are included because these have not been supplied.
