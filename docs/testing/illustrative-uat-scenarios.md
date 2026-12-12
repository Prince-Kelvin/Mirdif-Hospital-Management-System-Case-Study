# Illustrative UAT scenarios

> **Synthetic portfolio examples:** These scenarios are newly created to demonstrate test thinking from the reconstructed workflows. They are not actual historical UAT scripts, results or sign-offs from Mirdif Private Hospital. Clinical decisions and expected care must always be validated by authorised clinical stakeholders.

| ID | Area | Scenario | Expected result |
|---|---|---|---|
| UAT-SCM-01 | Department stock | An authorised department user views the department's consumables. | Permitted department stock quantities are displayed. |
| UAT-SCM-02 | Request | An authorised department user submits a valid consumables request. | The request is recorded and can be followed according to the configured workflow. |
| UAT-SCM-03 | Threshold | Departmental stock reaches or falls below its configured replenishment threshold. | The system indicates that replenishment may be required. |
| UAT-IP-01 | Emergency admission | An emergency patient arrives and only partial information is initially available. | Immediate emergency attention can proceed while available patient details are captured and the digital record is created or updated. |
| UAT-IP-02 | Non-emergency admission | An authorised user records a non-emergency inpatient admission. | The patient is assigned to the General Ward using the available bed information described by the workflow. |
| UAT-IP-03 | Bed availability | A user views bed capacity and occupancy for a department. | The system displays the recorded occupied and available bed information. |
| UAT-IP-04 | Specialist placement | A doctor selects a specialist department after assessing the patient. | The selected department and the outcome of the bed-availability check can be recorded. |
| UAT-IP-05 | Assigned patients | A doctor logs in to the HMS. | The doctor can view the patients assigned to them. |
| UAT-IP-06 | Record retrieval | An authorised doctor searches using a patient's name or bed number. | The corresponding patient record is retrieved for review. |
| UAT-IP-07 | Clinical history | A patient record contains previous clinical remarks and care updates. | An authorised medical officer can review the available previous entries and identify the staff member who entered each update. |
| UAT-IP-08 | Update visibility | An authorised clinical staff member saves a patient-record update. | The update identifies its contributor and becomes available to other authorised medical officers without a separate Medical Records Team approval step. |
| UAT-IP-09 | Laboratory request | An attending doctor saves a request for an additional laboratory test. | The Laboratory Team receives an HMS notification of the new request. |
| UAT-IP-10 | Laboratory result notification | The Laboratory Team uploads a requested test result. | The assigned medical team, including the attending doctor, nurse and other concerned clinical personnel, receives a notification. |
| UAT-IP-11 | Result review after notification | The attending doctor reviews an uploaded result after receiving the notification. | The doctor can add an interpretation or remark to the patient's history. |
| UAT-IP-12 | Result review during ward round | The clinical team reviews a result during a subsequent ward round. | The relevant clinical outcome can be documented in the patient's history. |
| UAT-IP-13 | Continuity of care | A different attending doctor takes over or reviews a patient with an existing history. | The doctor can review previous diagnoses, treatment decisions, remarks and available laboratory results before determining further care. |
| UAT-IP-14 | Treatment-change notification | A doctor changes a patient's medication or treatment instruction. | The Nursing Team receives an email notification through the general Nursing Team email channel; when a nurse logs in, the HMS notification view shows the change for patients the nurse is handling. |
| UAT-IP-15 | Nursing implementation record | The new treatment has been carried out by the nurse. | The Nurse-in-Charge can record discontinuation of the previous treatment on the doctor's recommendation and details of the new treatment as performed. |
| UAT-IP-16 | Ward-round outcome | A clinical discussion concludes with an agreed recommendation or no change. | The attending doctor can record the outcome in the patient's history. |
| UAT-IP-17 | Restricted clinical discussion record | A user attempts to access the separate clinical discussion record. | Access follows the designated senior medical role permissions configured and confirmed by the hospital. |
| UAT-IP-18 | Discharge readiness | A doctor confirms that a patient is ready for discharge. | The patient record is updated and the Medical Records Team and Nursing Team are notified. |
| UAT-IP-19 | Insurance clearance | The insurer accepts the bill/claim and Billing records confirmation. | The patient's record is updated and the Nursing Team and Medical Records Team are notified. |
| UAT-IP-20 | Direct-payment clearance | The representative presents a payment receipt to the Nursing Team. | The nurse can update payment confirmation and the Medical Records Team and Billing Department are notified. |
| UAT-IP-21 | Bed turnover | A patient leaves a bed and housekeeping preparation is pending. | The bed remains unavailable during the turnover process and is not marked Vacant merely because approximately 24 hours have elapsed. |
| UAT-IP-22 | Bed-status validation | Housekeeping has prepared the bed and the Housekeeping Manager has updated its record. | The Ward Nurse/Matron can validate the update; following validation, the bed can be marked Vacant and the Medical Records Team notified. |

| UAT-IP-23 | Clinical record categories | A patient is admitted to a department with applicable clinical record categories. | An authorised clinical user can locate the relevant diagnosis, laboratory-result and medication-administration categories where applicable. |
| UAT-IP-24 | Laboratory result details | The Laboratory Team uploads a test result with available test and sample information. | The result entry displays the available test name, test date, sample collected, collector, tester and upload date. |
| UAT-IP-25 | Billing handoff | A doctor records that a patient is ready for discharge. | The relevant patient record and billing details are sent to the Billing Department for financial clearance. |

## Testing context from my role

I coordinated and monitored UAT sessions alongside the hospital QA tester. Developed functionality was tested on the development platform before production deployment.

This statement describes my responsibility; it does not imply that the scenarios above were the actual historical test scripts or that specific test results are available.