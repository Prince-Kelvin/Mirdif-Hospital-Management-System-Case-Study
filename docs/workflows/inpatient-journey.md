# Inpatient journey – reconstructed workflow

> **Illustrative reconstruction:** A high-level portfolio diagram based on the contributor's recollection; not an original hospital process map or clinical protocol.

## Process narrative
The analysis followed the patient's journey from admission to discharge. It considered patient information capture, creation or updating of the digital record, assignment to a department or ward, responsible-doctor assignment and access to updated patient information during clinical reviews and ward rounds.

## Reconstructed swimlane-style workflow

```mermaid
flowchart LR
    subgraph Patient
        A[Patient admitted]
    end

    subgraph MedicalRecords["Medical Records Team"]
        B[Collect patient information]
        C[Create or update digital patient record]
        D[Record ward or department assignment]
        B --> C --> D
    end

    subgraph WardDepartment["Ward or department"]
        E[Receive patient assignment]
        F[Provide inpatient care]
        G[Update patient information during stay]
        E --> F --> G
    end

    subgraph ResponsibleDoctor["Responsible doctor"]
        H[Assign responsible doctor]
        I[Review latest available patient information during ward rounds]
    end

    subgraph HMS["Hospital management system"]
        J[Make updated patient information available to authorised staff]
    end

    subgraph Discharge
        K[Discharge process]
        L[Inpatient episode completed]
        K --> L
    end

    A --> B
    D --> E
    E --> H --> F
    G --> J --> I --> F
    F -->|When inpatient stay ends| K
```

The Medical Records Team lane reflects the confirmed responsibility for collecting patient information and creating or updating the initial inpatient record. Other lanes describe the functional responsibilities represented in the reconstructed workflow; they do not imply unverified staff job titles. The diagram shows the information and coordination flow at a high level; it does not prescribe clinical decisions, discharge criteria, clinical documentation fields, user permissions or technical security controls that have not been verified.

## Information and workflow considerations
- Patient information is captured and maintained in a digital record.
- Ward or department assignment and responsible-doctor assignment support coordination.
- Updated records are made available to authorised staff for clinical review and ward rounds.
- Discharge marks the end of the inpatient journey represented here.
