# Store Consumables Management – reconstructed workflow

> **Illustrative reconstruction:** Based on the contributor's recollection; not an original hospital process map.

## Process narrative
1. Relevant clinical stakeholders evaluate consumable options and vendors.
2. Suitable consumable brands are identified as approved for use.
3. Procurement orders the approved consumables.
4. The central store receives, stocks and records the items.
5. Hospital departments submit consumable requests through the Hospital Management System (HMS).
6. The central store fulfils departmental requests.
7. Departments receive requested stock and monitor their stock information through the system.
8. Replenishment thresholds help departments identify when another request may be needed.
9. Consumables are used in patient care and ultimately discarded under hospital procedures.

## Reconstructed swimlane-style workflow

```mermaid
flowchart LR
    subgraph ClinicalStakeholders["Clinical stakeholders"]
        A[Evaluate consumable options and vendors]
        B[Identify approved consumable brands]
        A --> B
    end

    subgraph Procurement
        C[Order approved consumables]
    end

    subgraph CentralStore["Central store"]
        D[Receive consumables]
        E[Stock and record items]
        G[Fulfil departmental request]
        D --> E
    end

    subgraph Departments["Hospital departments"]
        F[Submit request through the HMS]
        H[Receive requested stock]
        I[Monitor departmental stock]
        J{At or below replenishment threshold?}
        F --> H
        H --> I
        I --> J
    end

    subgraph HMS["Hospital management system"]
        K[Display departmental stock information]
    end

    subgraph PatientCare["Patient care"]
        L[Use consumable in patient care]
        M[Discard after use under hospital procedure]
        L --> M
    end

    B --> C --> D
    E --> F
    F --> G
    G --> H
    I --> K --> J
    J -->|Yes - request replenishment| F
    J -->|No - continue use| L
```

The lanes represent functional teams or systems, not confirmed individual job titles. The diagram does not specify approval authorities for departmental requests, stock valuation methods, batch/lot tracking, expiry controls, integrations or exact transaction statuses because those details have not been confirmed.

## Key business concepts
- Clinical evaluation and approved consumable brands.
- Procurement and central-store receipt.
- Departmental requests through the HMS.
- Departmental stock visibility.
- Replenishment thresholds.
- Movement from central store to department and use.
