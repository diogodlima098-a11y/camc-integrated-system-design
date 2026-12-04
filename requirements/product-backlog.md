# CRM product backlog

## Problem and scope

Customer requests arrive through WhatsApp, email and telephone, without a centralized record. The CRM is proposed to consolidate customers, purchases, tickets, interactions and feedback.

## Functional requirements

| ID | Functionality | Requirement |
| --- | --- | --- |
| RF01 | Customer registration | Create and update customer name, phone, email and address. |
| RF02 | Customer history | View previous purchases, support requests, complaints and reviews. |
| RF03 | Ticket creation | Record inquiries, complaints, questions or suggestions; assign a unique ticket ID and link it to the customer. |
| RF04 | Ticket classification | Classify tickets by category, priority and assignee. |
| RF05 | Ticket status | Track Open, In Progress, Waiting for Customer and Resolved states. |
| RF06 | Channel tracking | Identify WhatsApp, phone, email or another contact channel. |
| RF07 | Order association | Link a support request to the relevant order and purchased product. |
| RF08 | Interaction history | Record communications throughout a support request. |
| RF09 | Consumer feedback | Store product ratings and comments. |
| RF10 | Customer search | Find customers by name, phone or email. |
| RF11 | Support dashboard | Display counts of open, pending and resolved tickets. |
| RF12 | Reporting | Consolidate complaints, support requests and customer satisfaction indicators. |

## Non-functional requirements (proposed)

| ID | Quality attribute | Requirement |
| --- | --- | --- |
| NFR01 | Security | Individual authentication and role-based access. |
| NFR02 | Usability | Clear and easy-to-learn interfaces. |
| NFR03 | Availability | Access during business operating periods. |
| NFR04 | Integrity | Protection against unauthorized modifications. |
| NFR05 | Scalability | Capacity to extend functionality and resources. |
| NFR06 | Responsiveness | Consumer interfaces adapt to different screen sizes. |

## Workflow

Product Backlog → To Do → In Development → In Testing → Done. All 12 cards were in Product Backlog at the planning stage. Priority labels and descriptions were added in Trello. The CRM ticket lifecycle is separate: Open → In Progress → Waiting for Customer (if necessary) → Resolved.

## RF03 — Ticket creation (documented acceptance criterion)

**Priority:** High. The system must register a customer request, complaint, question or suggestion.

**Data:** customer, subject, description, channel, priority, date and status.

**Acceptance criterion:** when a ticket is saved, the system generates a unique ticket number and associates the request with the customer's history.

## Evidence

![Trello board, original Portuguese interface](trello-board.png)

![RF03 card, original Portuguese interface](trello-rf03.png)

The screenshots document planning, not completed implementation. The board is scrollable; only a subset of cards is visible in the screenshot. Priorities and acceptance criteria should be validated before implementation.
