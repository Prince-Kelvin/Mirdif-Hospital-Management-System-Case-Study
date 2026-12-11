# Inpatient journey – reconstructed workflow

> **Illustrative reconstruction:** A high-level portfolio diagram based on the contributor's recollection; not an original hospital process map or clinical protocol.

## Process narrative

The inpatient journey has two initial admission routes:

- **Emergency cases:** Patients who arrive as emergencies are automatically assigned by the Hospital Management System to the Emergency Room (ER).
- **Non-emergency admissions:** Other patients are automatically assigned to the General Ward. The system uses bed-occupancy and availability information to support bed allocation.

The Medical Records Team collects patient information and creates or updates the initial digital patient record. Following the initial admission and medical consultation, a doctor or other relevant medical professional assesses the patient. Depending on the case, the patient may then be referred to a specialist department—for example, a patient with a broken leg may be referred to Orthopaedics. The patient's digital record is updated and made available to authorised staff for ongoing care and ward rounds. The journey concludes through the discharge process.

## Reconstructed swimlane-style workflow

```mermaid
flowchart LR
    subgraph Patient
        A[Patient arrives for admission]
    end

    subgraph MedicalRecords["Medical Records Team"]
        B[Collect patient information]
        C[Create or update digital patient record]
        B --> C
    end

    subgraph HMS["Hospital Management System"]
        D{Emergency case?}
        E[Automatically assign to Emergency Room]
        F[Check General Ward bed availability]
        G[Automatically assign to General Ward]
        H[Make updated patient information available to authorised staff]
    end

    subgraph EmergencyRoom["Emergency Room"]
        I[Receive emergency patient]
    end

    subgraph GeneralWard["General Ward"]
        J[Receive non-emergency inpatient]
        K[Provide initial inpatient care]
    end

    subgraph Doctor["Doctor / medical professional"]
        L[Consult and assess patient]
        M{Specialist referral required?}
        N[Determine appropriate specialist department]
        O[Review latest available patient information]
    end

    subgraph Specialist["Specialist department"]
        P[Receive referred patient]
        Q[Provide specialist care]
    end

    subgraph Discharge
        R[Discharge process]
        S[Inpatient episode completed]
        R --> S
    end

    A --> B --> C --> D
    D -->|Yes| E --> I
    D -->|No| F --> G --> J --> K
    I --> L
    K --> L
    L --> M
    M -->|Yes| N --> P --> Q
    M -->|No| O
    Q --> O
    C --> H --> O
    O -->|When inpatient stay ends| R
```

The Medical Records Team lane reflects the confirmed responsibility for collecting patient information and creating or updating the initial inpatient record. The two initial admission routes and the system's use of bed-availability information reflect the contributor's account. The diagram does not assume who clinically identifies or flags an emergency case at intake, nor does it prescribe clinical decisions, discharge criteria, clinical documentation fields, user permissions or technical security controls that have not been verified. Other lanes describe functional responsibilities rather than unverified staff job titles.

## Information and workflow considerations

- Emergency patients are automatically routed to the Emergency Room.
- Other inpatient admissions are automatically routed to the General Ward, with bed allocation informed by occupied and available bed counts.
- The Medical Records Team captures patient information and creates or updates the digital record.
- Medical consultation determines whether specialist referral is required.
- Updated patient information is made available to authorised staff for ongoing care and ward rounds.
- Discharge marks the end of the inpatient journey represented here.
