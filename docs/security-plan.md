# Information security and audit plan

## Objective and scope

Protect production, inventory, financial, logistics and customer records from unauthorized access, loss, unauthorized changes and internal fraud. The proposal uses confidentiality, integrity and availability as guiding principles, aligned with the risk-management approach of NIST CSF 2.0.

## Access control

| Role | Proposed permissions |
| --- | --- |
| Administrator | Manage users, permissions and settings; no routine operational record editing. |
| Management | Review indicators and approve critical corrections according to responsibility. |
| Production | Record planting, harvest, quality, processing, batches and inventory. |
| Finance | Record cash flow, reconciliation and fiscal documents. |
| Logistics | View and update orders, transport and deliveries. |
| Customer support | Manage customers, tickets, interactions and feedback. |
| Auditor | Read records and audit trails; no editing of operational data. |

Apply least privilege, individual accounts, strong passwords, MFA for critical roles, temporary lockout after repeated failures, encrypted communications and access reviews when responsibilities change or staff leave. Require justification and separate approval for critical corrections to production volumes, inventory and financial records. Administrators must not be able to routinely erase audit evidence.

## Backup and recovery

Use a 3-2-1 approach: the original data and two backup copies, on two types of storage, with one copy off-site. Encrypt local NAS and external backups, use versioning and protection against unauthorized deletion. Restrict backup administration.

| Procedure | Frequency or target |
| --- | --- |
| Incremental backup | Daily |
| Full backup | Weekly |
| Backup verification | Daily |
| Restore test | Monthly |
| Daily backup retention | 30 days |
| Recovery point objective (RPO) | Up to 24 hours of data loss |
| Recovery time objective (RTO) | Up to 8 hours to restore essential services |

The RPO and RTO are initial design targets, not demonstrated service levels. Validate with restoration testing and business requirements.

## Audit and traceability

Record user, timestamp, action, record ID, previous and new values, justification and approval. Restrict access to logs, protect their integrity, review them periodically and flag unusual changes. Example (fictional): an employee changes batch MEL-2026-018 from 420 to 390 litres after verification; the correction is logged and awaits approval.

Assign unique batch identifiers linking planting or hive, harvest, quality checks, processing, energy bar production, inventory, orders, transport, delivery and consumer feedback. Maintain financial transaction and reconciliation history. Traceability links allow complaints to be investigated against the original batches.

## Limitations and validation

Proposed controls have not been deployed or tested. Validate access permissions, segregation of duties, recovery objectives, audit retention and monitoring before rollout.

## Reference

NIST. *The NIST Cybersecurity Framework (CSF) 2.0*. 2024. https://doi.org/10.6028/NIST.CSWP.29
