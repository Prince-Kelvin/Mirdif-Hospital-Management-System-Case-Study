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
    end

    subgraph Discharge
        AA[Patient leaves through discharge, transfer or death]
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
    Z -->|When inpatient stay ends| AA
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
- Updated patient information is made available to authorised staff for ongoing care and ward rounds.
- Each department has a defined bed capacity.
- When a patient leaves through discharge, referral/transfer or death, the bed is placed on hold for approximately 24 hours for housekeeping.
- Housekeeping cleans and prepares the bed, including changing the sheets.
- After preparation, the Housekeeping Manager updates the bed record in the Hospital Management System.
- The Ward Nurse/Matron validates the bed-status update.
- The Medical Records Team receives notification of the update.
- Following validation, the bed is updated to Vacant and becomes available for another patient.
- The patient journey ends through discharge or, where applicable, transfer of care to another hospital.
