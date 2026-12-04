# CAMC — Integrated System Design

**Software engineering case study | Academic project | 2026**

A conceptual digital transformation proposal for CAMC (Honey and Chia Food Supply Chain), a fictional family-run agricultural and food manufacturing startup. The project addresses fragmented operational records, disconnected customer support channels and limited product traceability.

## Project overview

The proposed solution combines a centralized CRM, security and auditing controls, a network connecting the honey processing laboratory and energy bar factory, a consumer feedback interface, and server/storage architecture.

## Deliverables

| Area | Deliverable |
| --- | --- |
| Integrated case study | [English project report (PDF)](docs/integrated-project.pdf) |
| Requirements engineering | [Product backlog](requirements/product-backlog.md) |
| Project planning evidence | [Trello board](requirements/trello-board.png) · [RF03 ticket detail](requirements/trello-rf03.png) |
| Security and auditing | [Security plan (PDF)](docs/security-plan.pdf) · [Markdown version](docs/security-plan.md) |
| Network infrastructure | [Network design](architecture/network-design.md) · [English topology](architecture/network-topology.png) |
| Computer architecture | [Server architecture](architecture/server-architecture.md) |
| UI/UX | [Feedback interface design](design/feedback-design.md) · [English wireframe](design/feedback-wireframe.png) |
| Academic source | [Original academic report (Portuguese)](docs/original-academic-report-pt-br.pdf) |

## Network topology

![Proposed network topology: two local networks connected over an IPsec site-to-site VPN](architecture/network-topology.png)

## Consumer feedback wireframe

![Conceptual consumer feedback interface](design/feedback-wireframe.png)

## Tools and methods

- Trello — product backlog, priority labels and Kanban-style workflow.
- diagrams.net — conceptual network topology.
- Figma — low-fidelity consumer feedback wireframe.
- GitHub — portfolio and technical documentation.

## Status and limitations

Requirements specification and conceptual design completed for the academic case study. No production application, deployed infrastructure, penetration testing, network simulation, usability test or performance benchmark is claimed. Hardware sizing, access rules, recovery targets and interaction behavior are design proposals requiring validation. The English diagrams are portfolio adaptations; original Portuguese tool screenshots are retained separately as evidence. The Trello board screenshot displays a scrollable list with 12 cards; the requirements document lists all 12.

## Academic background

Author: Diogo Lima do Nascimento. Developed as an interdisciplinary academic project in the Systems Analysis and Development degree program at Anhanguera, Brazil, in 2026. This English portfolio edition is adapted from the original Portuguese report; it is not a certified or line-by-line translation. The case is academic, not a commissioned production system.
