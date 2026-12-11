# Illustrative UAT scenarios

> **Synthetic portfolio examples:** These scenarios are newly created to demonstrate test thinking. They are not actual historical UAT scripts, results or sign-offs from Mirdif Private Hospital.

| ID | Area | Scenario | Expected result |
|---|---|---|---|
| UAT-SCM-01 | Department stock | An authorised department user views the department's consumables. | Permitted department stock quantities are displayed. |
| UAT-SCM-02 | Request | An authorised department user submits a valid consumables request. | The request is recorded and can be followed according to the configured workflow. |
| UAT-SCM-03 | Threshold | Departmental stock reaches or falls below its configured replenishment threshold. | The system indicates that replenishment may be required. |
| UAT-IP-01 | Admission | An authorised user records an inpatient admission with the required information. | The inpatient record is saved according to validation rules. |
| UAT-IP-02 | Assignment | An authorised user assigns an inpatient to a ward or department. | The assignment is saved and visible to permitted users. |
| UAT-IP-03 | Record access | An authorised clinician accesses an inpatient record. | The latest available information permitted for the clinician's role is displayed. |

## Testing context from my role
I coordinated and monitored UAT sessions alongside the hospital QA tester. Developed functionality was tested on the development platform before production deployment.

This statement describes my responsibility; it does not imply that the scenarios above were the actual historical test scripts or that specific test results are available.
