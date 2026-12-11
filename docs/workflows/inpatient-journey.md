# Inpatient journey – reconstructed workflow

> **Illustrative reconstruction:** A high-level portfolio diagram based on the contributor's recollection; not an original hospital process map or clinical protocol.

## Process narrative

The inpatient journey has two initial admission routes:

- **Emergency cases:** Emergency patients commonly arrive by ambulance services, for example following road accidents or gunshot injuries. They are taken directly to the Emergency Room (ER) for immediate attention and treatment. The Nurse and Medical Records Team receive the patient. While the patient is being attended to, the Medical Records Team obtains whatever patient details are available from the ambulance team and uses them to create or update the digital patient record. The Hospital Management System records or assigns the emergency admission to the ER.
- **Non-emergency admissions:** Walk-in or referred patients who are not emergency cases are automatically assigned to the General Ward. The system uses occupied and available bed information to support bed allocation.

For emergency arrivals, immediate patient attention and information capture take place concurrently; completion of registration or record capture is not represented as a prerequisite for care.

**After emergency treatment and initial assessment**, the doctor determines the appropriate specialist department based on the patient's condition. The availability of beds in the relevant department is also considered before the patient is assigned or transferred there. Examples of specialist departments include Orthopaedics and Oncology. The same broad clinical assessment may lead to specialist referral for a non-emergency inpatient following consultation. The patient's digital record is updated and made available to authorised staff for ongoing care and ward rounds. The journey concludes through the discharge process.

The account confirms that bed availability is considered in specialist placement, but does not establish what happens if the preferred department has no available bed. That exception path is therefore not specified in this reconstruction.

## Reconstructed swimlane-style workflow

```mermaid
flowchart LR
    subgraph Arrival["Patient arrival"]
        A[Patient arrives at hospital]
        B[Ambulance service transports emergency patient]
        C[Walk-in or referred non-emergency patient]
    end

    subgraph EmergencyRoom["Emergency Room"]
        D[Patient is taken directly to ER]
        E[Receive patient and begin immediate attention]
        F[Provide emergency treatment]
    end

    subgraph MedicalRecords["Medical Records Team"]
        G[Obtain available patient details from ambulance team]
        H[Create or update digital patient record]
    end

    subgraph Nurse["Nurse"]
        I[Receive patient and support immediate care]
        J[Provide ongoing nursing care]
    end

    subgraph HMS["Hospital Management System"]
        K[Record or assign emergency admission to ER]
        L[Check General Ward bed availability]
        M[Automatically assign non-emergency admission to General Ward]
        N[Check bed availability in appropriate specialist department]
        O[Record or support specialist-department assignment]
        P[Make updated patient information available to authorised staff]
    end

    subgraph GeneralWard["General Ward"]
        Q[Receive non-emergency inpatient]
        R[Provide initial inpatient care]
    end

    subgraph Doctor["Doctor / medical professional"]
        S[Assess patient after initial attention or consultation]
        T[Determine appropriate care department]
        U[Review latest available patient information]
    end

    subgraph Specialist["Specialist department"]
        V[Receive patient after department assignment]
        W[Provide specialist care]
    end

    subgraph Discharge
        X[Discharge process]
        Y[Inpatient episode completed]
        X --> Y
    end

    A --> B --> D
    D --> E --> F
    D --> G --> H --> P
    E --> I --> J
    F --> S
    E --> K
    C --> L --> M --> Q --> R --> S
    J --> S
    S --> T --> N --> O --> V --> W
    P --> U
    W --> U
    U -->|When inpatient stay ends| X
```

The Medical Records Team lane reflects the confirmed responsibility for collecting patient information and creating or updating the initial inpatient record. The emergency arrival, ambulance handover, concurrent attention and information capture, emergency treatment, doctor-led specialist selection, and consideration of specialist bed availability reflect the contributor's account. The diagram does not prescribe clinical decisions, discharge criteria, clinical documentation fields, user permissions or technical security controls that have not been verified. Other lanes describe functional responsibilities rather than unverified staff job titles.

## Information and workflow considerations

- Emergency patients commonly arrive by ambulance and are taken directly to the ER.
- The Nurse and Medical Records Team receive emergency patients; available details are obtained from the ambulance team.
- Immediate patient attention and record capture occur concurrently.
- The Hospital Management System records or assigns emergency admissions to the ER.
- After emergency treatment, the doctor determines the appropriate specialist department based on the patient's condition.
- Bed availability in the relevant specialist department is considered before assignment or transfer.
- Non-emergency walk-in or referred admissions are automatically assigned to the General Ward, with bed allocation informed by occupied and available bed counts.
- Updated patient information is made available to authorised staff for ongoing care and ward rounds.
- Discharge marks the end of the inpatient journey represented here.
