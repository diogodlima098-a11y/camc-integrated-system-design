# Server and storage architecture

## Proposed baseline

The central server will host the CRM and logistics applications and database, supporting future production and inventory integrations. The following is an initial sizing proposal, not a benchmarked minimum.

| Component | Specification | Rationale |
| --- | --- | --- |
| CPU | Server-class, 8 cores / 16 threads | Concurrent application and database workloads |
| RAM | 32 GB ECC | Concurrent services; detect and correct certain memory errors |
| OS drive | SSD, 480 GB or larger | Operating system and service startup |
| Data drives | 2 x 2 TB enterprise SSDs | Redundant operational data storage |
| RAID | RAID 1 | Disk mirroring; tolerates failure of one data drive |
| Network | Gigabit Ethernet or faster | LAN connectivity |
| Power | UPS | Power protection and controlled shutdown |
| Operating system | Linux Server | Application and database hosting |
| Backup | NAS plus off-site storage | Incident recovery |

## RAID 1

Two 2 TB data SSDs provide 4 TB of physical capacity and approximately 2 TB nominal usable capacity before filesystem overhead. Mirroring permits continued data access after a single data-drive failure if the other components remain operational. RAID 1 is not a backup: deletion, corruption and malicious changes may propagate to both drives. Follow the separate [security and backup plan](../docs/security-plan.md).

## Resilience and growth

Monitor CPU, memory, storage, temperature and service availability. Expand capacity according to actual demand. The single server and OS drive remain failure points; a future higher-availability design could add OS-drive redundancy, a second server and database replication. Validate sizing against actual concurrent users, data volume and performance tests before procurement.
