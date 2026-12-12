# Inpatient journey – reconstructed workflow

> **Illustrative reconstruction:** A high-level portfolio diagram based on the contributor's recollection; not an original hospital process map or clinical protocol.

## Process narrative

The inpatient journey has two initial admission routes:

- **Emergency cases:** Emergency patients may arrive through ambulance services that are not necessarily operated by the hospital. For example, an emirate ambulance service may bring a patient to Mirdif Private Hospital because an accident or other emergency occurred nearby. The patient is taken directly to the Emergency Room (ER) for immediate attention. The Nurse and Medical Records Team receive the patient. While the patient is being attended to, the Medical Records Team obtains whatever details are available from the ambulance team and uses them to create or update the digital patient record. Emergency attention is not delayed until record capture is complete.
- **Non-emergency admissions:** Walk-in or referred patients who are not emergency cases are automatically assigned to the General Ward. The system uses occupied and available bed information to support bed allocation.

**After emergency treatment and stabilisation**, the doctor assesses the patient's condition and determines the appropriate specialist department, such as Orthopaedics or Oncology. Bed availability in that department is also considered:

- If an appropriate bed is available, the patient is assigned or transferred to the relevant specialist department within the hospital.
- If the patient is stable but the hospital does not have capacity in the required specialist department, the patient may be referred to another hospital, where further care is taken over.

This reflects the hospital's capacity constraints and the role of proximity in initial emergency transport. The account does not establish the process for patients who are not stable for transfer when the required specialist bed is unavailable; that exception is not specified here.

The same broad doctor-led assessment and specialist placement considerations may apply to non-emergency inpatients following consultation. The patient's digital record is made available to authorised staff for ongoing care and ward rounds.

### Accessing and updating inpatient medical records

Medical officers employed by the hospital have access to the HMS. When a doctor logs in, the system shows the patients assigned to that doctor; doctors use this assignment information to know which patients they are expected to attend to.

At the patient's bedside, the doctor can retrieve the patient's record using the patient's name or bed number. The record displays previous care remarks and updates entered by the doctors, nurses or other staff who attended to the patient. Each update identifies the person who entered it. For example, a doctor's note may record medication administered or treatment given and show the doctor's name as the updater.

The attending doctor reviews the existing notes before carrying out an examination and adding further findings or treatment information. When a doctor, nurse or other authorised staff member saves a remark or update, it becomes visible to other authorised medical officers immediately; it does not require prior review or approval by the Medical Records Team or another approver. The update is associated with the name of the person who entered it. This creates continuity between successive care providers: the next doctor can see what has already been done and continue care with the benefit of the recorded history, rather than relying only on verbal handover or treating without that context.

### Department-specific clinical record categories and laboratory requests

The patient's clinical record is organised into categories, and the available categories can vary depending on the department in which the patient is admitted. The confirmed examples include:

- **Diagnosis:** Updated by the attending doctor.
- **Laboratory results:** Updated by the Laboratory Team for tests requested for the patient. A result entry can show the test (for example, MP++), the date the test was carried out, the sample collected, the person who collected the sample, the person who performed the test and when the result was uploaded.
- **Medication administration:** Updated by the Nursing Team to document medication administration.

The attending doctor can also enter a remark in the patient's record and request an additional laboratory test. For example, the doctor may request a Widal test. When the request is entered, the HMS notifies the Laboratory Team so that the requested test can be followed up.

When the Laboratory Team uploads a requested test result, HMS automatically notifies the medical team assigned to that patient. This includes the attending doctor, the nurse and any other concerned medical personnel with an active clinical interest in the patient's care. The notification informs the relevant care team that the result is available, rather than requiring each person to discover the upload by repeatedly checking the record.

The timing and manner of the doctor's review can vary with the patient's case. In some cases, the attending doctor reviews the uploaded result after receiving the notification and adds an interpretation or remark to the patient's history. In other cases, the result is reviewed and discussed during a subsequent ward round, with the relevant clinical outcome documented in the patient's history. The workflow therefore allows both an individual review after upload and a review as part of the coordinated ward-round process.

This flexibility supports continuity of care because responsibility for a patient may involve different attending doctors over time. A doctor taking over or reviewing the patient can consult the existing history—including earlier diagnoses, treatment decisions, clinical remarks and laboratory results—to understand the case and previous care before determining the next course of treatment. The record provides context for ongoing clinical decisions rather than requiring each doctor to approach the patient as an entirely new case.

These categories identify the responsible contributors to different parts of the clinical record and provide visibility into the test and medication information recorded during inpatient care. The examples above are confirmed categories and fields; they should not be treated as an exhaustive list of all department-specific record sections.

### Coordinated ward rounds and senior clinical review

Ward rounds are generally coordinated activities involving the attending doctors, nurses and other relevant medical staff together. The attending doctor remains primarily responsible for the patient's treatment plan. A senior consultant may also participate in or observe the ward round and offer professional input based on the patient's condition and the consultant's observations.

Senior consultant suggestions and recommendations are not automatically adopted. The concerned doctors attend a separate clinical discussion meeting, where they can explain or defend their existing approach and discuss why a proposed recommendation may or may not be appropriate. The participants discuss the matter before reaching a conclusion.

Following the discussion, the attending doctor updates the patient's history in HMS to record the outcome: either the recommendation agreed upon or that no change was made. Separately, the meeting itself is captured in HMS for audit purposes. This meeting record has restricted visibility: it is accessible only to the Medical Director and designated senior medical professionals in the relevant practice, including the attending doctor and senior consultant. It is not visible to general hospital users.

The patient history and the restricted meeting record therefore serve different purposes: the former records the resulting clinical decision or absence of change, while the latter preserves the discussion for authorised clinical audit and oversight.

### Changes to medication, treatment and care instructions

When a doctor changes a patient's medication, treatment or care instructions, the Nursing Team is automatically notified through two channels:

- **HMS notification:** Nurses receive notifications when they log in. The notification view identifies changes relating to patients they are handling.
- **Email notification:** A notification is also sent to the general Nursing Team email address, indicating that the patient's medication or treatment has been changed or updated.

The Nursing Team is expected to review the updated instruction and implement the change promptly. After the new treatment has been carried out, the **Nurse-in-Charge** updates the patient's record. The update documents that the previous treatment has been discontinued on the doctor's recommendation and records the details of the new treatment as performed by the nurse. This provides a record of both the treatment change and its implementation.

### Discharge and financial clearance

The discharge process begins when the doctor reviews the patient, confirms that the patient is ready to leave, and updates the patient's record. The Medical Records Team and Nursing Team receive notifications that the patient is ready for discharge. The patient's record and billing details are then sent to the Billing Department for payment verification and clearance.

The Billing Department follows one of two routes:

- **Health insurance:** Billing verifies the patient's insurance arrangements and confirms with the insurer that the bill is covered. Once the insurer accepts the bill/claim, the Billing Department updates the patient's record with the confirmation. The Hospital Management System then notifies both the Nursing Team and the Medical Records Team, giving them the same timely status update. The patient is cleared to leave.
- **Direct payment:** Billing sends the bill to the patient's room. The patient's parent, guardian, caregiver or other responsible representative makes payment at the Accounts Department. The representative returns with the receipt and presents it to the Nursing Team. The Nursing Team updates the payment confirmation on the patient's record. The Hospital Management System then notifies both the Medical Records Team and the Billing Department that payment has been completed. The patient is cleared to leave.

This separates clinical discharge readiness, which is confirmed by the doctor, from financial clearance, which is handled through Billing and either the insurer or Accounts Department. The process description does not specify any additional discharge authorisation, insurer settlement timing, or the exact system integration between Billing, Accounts and the patient record.

### Bed turnover after a patient leaves

Each department has a defined bed capacity. When a patient leaves a bed through discharge, referral/transfer to another hospital, or death, the bed does **not** immediately become available for another patient. It is placed on hold for approximately 24 hours while housekeeping cleans and prepares it, including changing the sheets. Once preparation is complete, the **Housekeeping Manager** updates the bed record in the Hospital Management System. The **Ward Nurse/Matron** validates the update, and the **Medical Records Team** is notified. Following the validation, the bed status is updated to **Vacant**, making it available for a new patient. The approximate 24-hour hold is not itself the trigger for vacancy; completion of housekeeping, the manager's update and the ward nursing validation are the relevant steps.

## Reconstructed swimlane-style workflow

```mermaid
flowchart LR
    subgraph Arrival["Patient arrival"]
        A[Emergency occurs within nearby catchment]
        B[Ambulance service transports patient to nearby hospital]
        C[Walk-in or referred non-emergency patient]
    end

    subgraph ER["Emergency Room"]
        D[Patient taken directly to ER]
        E[ER team receives patient and begins immediate attention]
        F[Provide emergency treatment and stabilise patient]
    end

    subgraph Records["Medical Records Team"]
        G[Obtain available patient details from ambulance team]
        H[Create or update digital patient record]
    end

    subgraph Nurse["Nurse"]
        I[Receive patient and support immediate care]
        J[Provide nursing care]
    end

    subgraph HMS["Hospital Management System"]
        K[Record emergency admission to ER]
        L[Check General Ward bed availability]
        M[Automatically assign non-emergency admission to General Ward]
        N[Check bed availability in doctor-selected specialist department]
        O[Record or support internal department assignment]
        P[Make updated patient information available to authorised staff]
    end

    subgraph GeneralWard["General Ward"]
        Q[Receive non-emergency inpatient]
        R[Provide initial inpatient care]
    end

    subgraph Doctor["Doctor / medical professional"]
        S[Assess patient after emergency treatment or consultation]
        T[Determine appropriate specialist department]
        U{Bed available in that department?}
    end

    subgraph Specialist["Specialist department"]
        V[Receive patient within hospital]
        W[Provide specialist care]
    end

    subgraph External["External hospital"]
        X[Refer stable patient to another hospital]
        Y[Receiving hospital takes over further care]
    end

    subgraph RecordsAccess["Patient record access"]
        Z[Authorised staff review and update patient information]
        R1[Doctor logs in and views patients assigned to them]
        R2[Identify patient by name or bed number]
        R3[Open patient's digital record]
        R4[Review previous clinical remarks and care updates]
        R5[Add examination findings, treatment and remarks]
        R6[HMS records the name of the person who made each update]
        R7[Save update and make it visible to authorised medical officers without approval]
    end

    subgraph TreatmentUpdate["Doctor / medical officer"]
        TU1[Change patient's medication, treatment or care instruction]
        TU2[Save updated instruction in patient record]
    end

    subgraph TreatmentNotifications["Hospital Management System and email"]
        TU3[Send notification to Nursing Team through HMS]
        TU4[Send notification to general Nursing Team email]
        TU5[Show assigned-patient notification when nurse logs in]
    end

    subgraph NursingAction["Nursing Team / Nurse-in-Charge"]
        TU6[Review the updated instruction]
        TU7[Implement the change promptly]
        TU8[Nurse-in-Charge updates the patient record]
        TU9[Document discontinuation of previous treatment on doctor's recommendation and record new treatment as administered]
    end

    subgraph DoctorDischarge["Doctor"]
        DC1[Review patient and confirm readiness for discharge]
        DC2[Update patient record with discharge readiness]
    end

    subgraph Notifications["Hospital Management System"]
        DC3[Notify Medical Records Team]
        DC4[Notify Nursing Team]
        DC5[Send patient record and billing details to Billing]
    end

    subgraph Billing["Billing Department"]
        DC6[Verify payment status and insurance coverage]
        DC7{Patient using health insurance?}
        DC8[Bill health insurance provider]
        DC9[Confirm insurer accepts the bill / claim]
        DC15[Update patient record with insurance coverage confirmation]
        DC16[Notify Nursing Team of insurance clearance]
        DC17[Notify Medical Records Team of insurance clearance]
        DC10[Send bill to patient's room]
    end

    subgraph Accounts["Accounts Department"]
        DC11[Patient representative pays bill]
        DC12[Issue payment receipt]
    end

    subgraph NursingClearance["Nursing Team"]
        DC13[Receive payment receipt]
        DC14[Update patient record with payment confirmation]
    end

    subgraph DirectPaymentNotifications["Hospital Management System"]
        DC18[Notify Medical Records Team of payment confirmation]
        DC19[Notify Billing Department of payment confirmation]
    end

    subgraph Discharge["Discharge / patient exit"]
        AA[Patient is cleared and leaves hospital]
        AB[Patient bed is released for turnover]
        AA --> AB
    end

    subgraph Housekeeping["Housekeeping / Housekeeping Manager"]
        AC[Bed placed on hold for approximately 24 hours]
        AD[Clean bed, change sheets and prepare for next patient]
        AE[Housekeeping completes bed preparation]
        AH[Housekeeping Manager updates bed record in HMS]
        AC --> AD --> AE --> AH
    end

    subgraph WardNursing["Ward Nurse / Matron"]
        AI[Validate the bed-status update]
    end

    subgraph BedStatus["Hospital Management System – bed status"]
        AF[Bed remains unavailable during housekeeping]
        AG[Update bed status to Vacant after validation]
        AJ[Notify Medical Records Team]
        AF --> AG --> AJ
    end

    subgraph RecordsNotification["Medical Records Team"]
        AK[Receive notification of bed-status update]
    end

    A --> B --> D
    D --> E --> F
    D --> G --> H --> P
    E --> I --> J
    E --> K
    F --> S
    C --> L --> M --> Q --> R --> S
    J --> S
    S --> T --> N --> U
    U -->|Yes| O --> V --> W --> Z
    U -->|No, and patient is stable| X --> Y
    P --> Z
    R1 --> R2 --> R3 --> R4 --> R5 --> R6 --> R7
    R7 --> R3
    R5 --> TU1
    TU1 --> TU2 --> TU3 --> TU5 --> TU6 --> TU7
    TU2 --> TU4 --> TU6
    TU7 --> TU8 --> TU9
    Z --> R1
    Z --> DC1
    DC1 --> DC2 --> DC3
    DC2 --> DC4
    DC2 --> DC5 --> DC6 --> DC7
    DC7 -->|Yes| DC8 --> DC9 --> DC15
    DC15 --> DC16 --> AA
    DC15 --> DC17 --> AA
    DC7 -->|No, direct payment| DC10 --> DC11 --> DC12 --> DC13 --> DC14
    DC14 --> DC18 --> AA
    DC14 --> DC19 --> AA
    DC3 --> DC5
    DC4 --> DC13
    AB --> AC
    AC --> AF
    AH --> AI --> AG
    AJ --> AK
```

The Medical Records Team lane reflects the confirmed responsibility for collecting patient information and creating or updating the initial inpatient record. The emergency arrival, ambulance handover, concurrent attention and information capture, stabilisation, doctor-led specialist selection, internal bed check and referral of a stable patient to another hospital when the required department lacks capacity reflect the contributor's account. The diagram does not prescribe clinical decisions, transfer protocols, discharge criteria, clinical documentation fields, user permissions or technical security controls that have not been verified. Other lanes describe functional responsibilities rather than unverified staff job titles.

## Information and workflow considerations

- Emergency patients may be brought by external or emirate ambulance services, not only hospital-owned ambulances.
- Proximity to the incident location can influence which hospital receives the emergency patient.
- Emergency patients are taken directly to the ER for immediate attention.
- The Nurse and Medical Records Team receive emergency patients; available details are obtained from the ambulance team while care proceeds.
- Emergency treatment and stabilisation precede the doctor's specialist placement decision.
- The doctor selects the appropriate specialist department based on the patient's condition.
- Bed availability in the selected department is considered before internal assignment or transfer.
- If the required specialist department has no capacity and the patient is stable, the patient may be referred to another hospital for further care.
- Non-emergency walk-in or referred admissions are automatically assigned to the General Ward, with bed allocation informed by occupied and available bed counts.
- Medical officers employed by the hospital have access to the HMS and can view the patients assigned to them.
- Doctors can retrieve a patient's record using the patient's name or bed number.
- The record displays previous remarks and care updates entered by doctors, nurses and other staff, with the name of the person who made each update.
- Doctors review previous notes before adding examination findings, treatment and further remarks, supporting continuity of care between successive providers.
- Saved remarks and updates become visible to other authorised medical officers immediately, without a separate approval step; the update identifies the person who entered it.
- When a doctor changes a patient's medication, treatment or care instructions, the Nursing Team receives notifications through the HMS and the general Nursing Team email address.
- Nurses see HMS notifications for patients they are handling when they log in, and are expected to review and promptly implement the updated instruction.
- After the new treatment is carried out, the Nurse-in-Charge updates the patient's record, documenting that the previous treatment was discontinued on the doctor's recommendation and recording the details of the new treatment as performed by the nurse.
- Each department has a defined bed capacity.
- When a patient leaves through discharge, referral/transfer or death, the bed is placed on hold for approximately 24 hours for housekeeping.
- Housekeeping cleans and prepares the bed, including changing the sheets.
- After preparation, the Housekeeping Manager updates the bed record in the Hospital Management System.
- The Ward Nurse/Matron validates the bed-status update.
- The Medical Records Team receives notification of the update.
- Following validation, the bed is updated to Vacant and becomes available for another patient.
- The doctor confirms discharge readiness and updates the patient's record.
- The Medical Records Team and Nursing Team receive discharge-readiness notifications.
- The patient's record and billing details are sent to the Billing Department.
- Billing verifies payment status and whether the patient is covered by health insurance.
- For insured patients, Billing confirms coverage and claim acceptance with the insurer, then updates the patient's record; the Hospital Management System notifies both the Nursing Team and Medical Records Team of the insurance-clearance update.
- For direct payment, Billing sends the bill to the patient's room; a parent, guardian, caregiver or other responsible representative pays at the Accounts Department.
- The representative returns the receipt to the Nursing Team, which updates payment confirmation on the patient's record; the Hospital Management System then notifies both the Medical Records Team and Billing Department of the completed payment.
- The patient leaves after the applicable financial clearance route is completed.
- The patient bed then enters the housekeeping turnover process described above.
