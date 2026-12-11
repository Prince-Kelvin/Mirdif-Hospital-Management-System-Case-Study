# Store Consumables Management – illustrative requirements

> **Portfolio reconstruction:** These examples are derived from the described business process. They are not copied from the original BRD/FRD and must not be represented as approved production requirements.

## Business objective
Improve visibility and control of consumables as they move from procurement and central-store receipt to departmental requests and usage.

## Illustrative functional requirements

| ID | Requirement |
|---|---|
| SCM-FR-01 | The system should support recording consumables received into the central store. |
| SCM-FR-02 | The system should support recording the movement of consumables from the central store to requesting departments. |
| SCM-FR-03 | An authorised department user should be able to submit a consumables request through the system. |
| SCM-FR-04 | Department users should be able to view stock quantities available to their department, subject to access rights. |
| SCM-FR-05 | The system should support a replenishment threshold for departmental consumable stock. |
| SCM-FR-06 | The system should identify when departmental stock reaches or falls below its configured replenishment threshold. |
| SCM-FR-07 | The system should support visibility of approved consumable brands where this information is maintained. |

## Illustrative business rules
1. Consumable options are evaluated by relevant clinical stakeholders before approved brands are selected.
2. Procurement orders approved consumables.
3. The central store records receipt and stocking.
4. Departments request supplies through the system.
5. Replenishment thresholds signal when departments may need additional stock.

## Assumptions requiring validation
- Whether stock quantities update immediately or in batches.
- Whether requests require approval and, if so, by whom.
- Whether thresholds are configured centrally or by each department.
- Whether the system tracks expiry dates, batches or lot numbers.
- Whether the system integrates directly with procurement.
