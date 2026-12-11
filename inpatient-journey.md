# Inpatient journey – reconstructed workflow

> **Illustrative reconstruction:** A high-level portfolio diagram based on the contributor's recollection; not an original hospital process map or clinical protocol.

## Process narrative
The analysis followed the patient's journey from admission to discharge. It considered patient information capture, record management, assignment to a department or ward, responsible-doctor assignment and access to updated patient information during clinical reviews and ward rounds.

## Reconstructed workflow

```mermaid
flowchart TD
    A[Patient admitted] --> B[Patient information collected]
    B --> C[Patient record created or updated]
    C --> D[Patient assigned to department or ward]
    D --> E[Responsible doctor assigned]
    E --> F[Inpatient care and ongoing record updates]
    F --> G[Doctor reviews latest available patient information]
    G --> H{Further care required?}
    H -- Yes --> F
    H -- No --> I[Discharge process]
    I --> J[Inpatient episode completed]
```

## Information and workflow considerations
- Patient information must be available to authorised staff involved in care.
- Department/ward assignment and responsible-doctor information support coordination.
- Updated records support clinical review and ward rounds.
- Discharge marks the end of the inpatient journey represented here.

This diagram intentionally avoids prescribing clinical decisions, discharge criteria, clinical documentation fields, user permissions or technical security controls that have not been verified.
