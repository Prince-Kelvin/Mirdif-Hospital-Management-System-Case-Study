# Store Consumables Management – reconstructed workflow

> **Illustrative reconstruction:** Based on the contributor's recollection; not an original hospital process map.

## Process narrative
1. Relevant clinical stakeholders evaluate consumable options and vendors.
2. The hospital approves suitable consumable brands for use.
3. Procurement orders approved consumables.
4. The central store receives and stocks the items.
5. Hospital departments submit consumable requests through the system.
6. The system provides visibility of stock quantities held by individual departments.
7. Replenishment thresholds help departments identify when another request is due.
8. Consumables are used in patient care and ultimately discarded according to hospital procedures.

## Reconstructed workflow

```mermaid
flowchart TD
    A[Clinical stakeholders evaluate options] --> B[Approved consumable brands identified]
    B --> C[Procurement places order]
    C --> D[Central store receives items]
    D --> E[Items stocked and recorded]
    E --> F[Department submits system request]
    F --> G[Store fulfils request]
    G --> H[Department receives and monitors stock]
    H --> I{At or below replenishment threshold?}
    I -- Yes --> F
    I -- No --> J[Consumable used in patient care]
    J --> K[Item discarded under hospital procedure]
```

## Key business concepts
- Approved consumable brands.
- Central-store stock.
- Departmental stock visibility.
- Departmental requests.
- Replenishment threshold.
- Movement from central store to department and use.

The diagram does not specify approval authorities, stock valuation methods, batch/lot tracking, expiry controls, integrations or exact transaction statuses because those details have not been confirmed.
