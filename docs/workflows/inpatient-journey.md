# Inpatient journey – reconstructed workflow

> **Illustrative reconstruction:** A high-level portfolio diagram based on the contributor's recollection; not an original hospital process map or clinical protocol.

## Process narrative

The inpatient journey has two initial admission routes:

- **Emergency cases:** Emergency patients are commonly brought to the hospital by ambulance services, for example following road accidents or gunshot injuries. They are taken directly to the Emergency Room (ER) for immediate attention. The Nurse and Medical Records Team receive the patient. While the patient is being attended to, the Medical Records Team obtains whatever patient details are available from the ambulance team and uses them to create or update the digital patient record. The Hospital Management System records or assigns the emergency admission to the ER.
- **Non-emergency admissions:** Walk-in or referred patients who are not emergency cases are automatically assigned to the General Ward. The system uses occupied and available bed information to support bed allocation.

For emergency arrivals, immediate patient attention and information capture take place concurrently; completion of registration or record capture is not represented as a prerequisite for care. Following initial attention and medical consultation, a doctor or other relevant medical professional assesses the patient. Depending on the case, the patient may be referred to a specialist department—for example, a patient with a broken leg may be referred to Orthopaedics. The patient's digital record is updated and made available to authorised staff for ongoing care and ward rounds. The journey concludes through the discharge process.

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
    end

    subgraph MedicalRecords["Medical Records Team"]
        F[Obtain available patient details from ambulance team]
        G[Create or update digital patient record]
    end

    subgraph Nurse["Nurse"]
        H[Receive patient and support immediate care]
        I[Provide ongoing nursing care]
    end

    subgraph HMS["Hospital Management System"]
        J[Record or assign emergency admission to ER]
        K[Check General Ward bed availability]
        L[Automatically assign non-emergency admission to General Ward]
        M[Make updated patient information available to authorised staff]
    end

    subgraph GeneralWard["General Ward"]
        N[Receive non-emergency inpatient]
        O[Provide initial inpatient care]
    end

    subgraph Doctor["Doctor / medical professional"]
        P[Consult and assess patient]
        Q{Specialist referral required?}
        R[Determine appropriate specialist department]
        S[Review latest available patient information]
    end

    subgraph Specialist["Specialist department"]
        T[Receive referred patient]
        U[Provide specialist care]
    end

    subgraph Discharge
        V[Discharge process]
        W[Inpatient episode completed]
        V --> W
    end

    A --> B --> D
    D --> E
    D --> F
    E --> H --> I
    F --> G --> M
    E --> J
    C --> K --> L --> N --> O
    I --> P
    O --> P
    P --> Q
    Q -->|Yes| R --> T --> U
    Q -->|No| S
    U --> S
    M --> S
    S -->|When inpatient stay ends| V
```

The Medical Records Team lane reflects the confirmed responsibility for collecting patient information and creating or updating the initial inpatient record. The emergency arrival, ambulance handover, concurrent attention and information capture, and non-emergency General Ward route reflect the contributor's account. The diagram does not prescribe clinical decisions, discharge criteria, clinical documentation fields, user permissions or technical security controls that have not been verified. Other lanes describe functional responsibilities rather than unverified staff job titles.

## Information and workflow considerations

- Emergency patients commonly arrive by ambulance and are taken directly to the ER.
- The Nurse and Medical Records Team receive emergency patients; available details are obtained from the ambulance team.
- Immediate patient attention and record capture occur concurrently.
- The Hospital Management System records or assigns emergency admissions to the ER.
- Non-emergency walk-in or referred admissions are automatically assigned to the General Ward, with bed allocation informed by occupied and available bed counts.
- Medical consultation determines whether specialist referral is required.
- Updated patient information is made available to authorised staff for ongoing care and ward rounds.
- Discharge marks the end of the inpatient journey represented here.
