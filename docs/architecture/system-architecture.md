# System Architecture

## AI-Powered IT Helpdesk Automation

**Developer:** Rakshana L  
**Project Type:** AI-powered workflow automation  
**Deployment:** Local, self-hosted prototype  
**Platform:** n8n and Docker

---

## 1. Architecture Overview

AI-Powered IT Helpdesk Automation is a modular system designed
to streamline IT complaint submission, ticket classification,
prioritization, support team assignment, escalation,
incident detection, error handling and management reporting.

The system combines AI-assisted decision-making with
deterministic business rules and human escalation.

The application consists of nine workflows containing
51 nodes and four persistent data tables.

---

## 2. High-Level Architecture

```mermaid

flowchart TD

    U[Employee] --> F[IT Helpdesk Form]



    subgraph LOCAL["Local n8n Instance - Docker"]

        F --> V[Input Validation]

        V --> T[Ticket Creation]

        T --> DB[(Ticket Database)]

        T --> K[Knowledge Base Retrieval]

        KB[(Knowledge Base)] --> K

        K --> A[AI Complaint Analysis]

        A --> AV[AI Response Validation]

        AV --> R[Ticket Routing and Escalation]

        R --> DB

        R --> N[Email Notifications]



        DB --> M[Incident Monitoring]

        DB --> P[Reports and Analytics]

        DB --> Q[Data Quality Audit]



        M <--> OH[(Outage Alert History)]

        M --> N

        P --> N



        E[Centralized Error Handler]

        E --> EL[(Error Logs)]

        E --> N



        T -. Configured error handling .-> E

        M -. Configured error handling .-> E

        P -. Configured error handling .-> E

        Q -. Configured error handling .-> E

    end



    A <--> G[Google Gemini API]

    N --> S[Gmail SMTP]

    S --> EMP[Employee]

    S --> TEAM[IT Support Team]

    S --> ADMIN[Administrator and Management]



    classDef ai fill:#ede9fe,stroke:#7c3aed,color:#333

    classDef database fill:#ffedd5,stroke:#ea580c,color:#333

    classDef process fill:#dbeafe,stroke:#2563eb,color:#333

    classDef error fill:#fee2e2,stroke:#dc2626,color:#333



    class A,G,AV ai

    class DB,KB,OH,EL database

    class F,V,T,K,R,M,P,Q,N process

    class E error

```

The dashed connections represent configured error workflow
associations. Automatic error handling was verified through
a dedicated webhook-triggered failure test. Manual workflow
executions do not provide the same automatic error-trigger
behavior.

---

## 3. Architecture Layers

| Layer | Responsibility |
|---|---|
| Presentation | Employee complaint submission form |
| Validation | Required fields, input lengths and allowed values |
| Orchestration | Workflow execution and node coordination |
| Data Storage | Persistent tickets, knowledge base and logs |
| AI Processing | Complaint analysis and troubleshooting guidance |
| Business Rules | Priority enforcement, routing and escalation |
| Communication | Employee, support and administrator notifications |
| Monitoring | Duplicate ticket and potential outage detection |
| Analytics | Ticket statistics and management reports |
| Quality Assurance | Read-only data audits and validation tests |
| Error Handling | Sanitized error logging and administrator alerts |

---

## 4. Workflow Architecture

### Core Workflows

| Workflow | Nodes | Purpose |
|---|---:|---|
| Ticket Submission | 18 | End-to-end complaint processing |
| Incident Monitoring | 10 | Duplicate and potential outage detection |
| Reports and Analytics | 5 | Management statistics and HTML reports |
| Data Quality Audit | 3 | Read-only ticket validation |
| Centralized Error Handler | 4 | Error classification, logging and alerts |

### Setup Workflow

| Workflow | Nodes | Purpose |
|---|---:|---|
| Knowledge Base Setup | 3 | Populate reference articles |

### Testing Workflows

| Workflow | Nodes | Purpose |
|---|---:|---|
| AI Validation Tests | 4 | Validate simulated AI responses |
| Email Test | 2 | Verify SMTP email delivery |
| Error Handler Integration Test | 2 | Verify automatic error handling |

**Total workflows:** 9  
**Total nodes:** 51

---

## 5. Database Architecture

The system uses four n8n Data Tables.

| Table | Purpose |
|---|---|
| it_helpdesk_tickets | Complaint details, AI analysis and ticket status |
| it_helpdesk_knowledge_base | Technical reference articles |
| it_helpdesk_outage_alerts | Previously generated outage alerts |
| it_helpdesk_error_logs | Sanitized workflow failure information |

n8n uses its local SQLite database backend with a persistent
Docker volume.

The workflows access these records through n8n Data Table
nodes rather than direct SQL queries.

---

## 6. Ticket Processing Data Flow

1. An employee submits an IT complaint.
2. JavaScript validates the submitted input.
3. A unique ticket identifier is generated.
4. The initial ticket is stored in the database.
5. Relevant knowledge base context is prepared.
6. Google Gemini analyzes the technical complaint.
7. The AI response is validated against expected fields and types.
8. Deterministic rules enforce priority and escalation requirements.
9. The ticket is updated with analysis and routing details.
10. The appropriate IT support team is selected.
11. Employee and support team notifications are sent.
12. High-priority or otherwise qualifying issues generate
&#x20;   escalation alerts.

The system does not automatically resolve or close tickets.

---

## 7. Incident Monitoring

The monitoring workflow analyzes stored ticket records to:

- Identify potential duplicate complaints.
- Detect clusters of recent network-related complaints.
- Identify potential outages using a configured threshold.
- Prevent repeated outage notifications during a cooldown period.

The configured detection window is 30 minutes.
The outage threshold is three affected employees.

Incident monitoring is currently executed manually.
Scheduled execution is a future enhancement.

---

## 8. Reporting and Data Quality

The reporting workflow calculates:

- Total tickets.
- Resolved and unresolved ticket counts.
- AI-analyzed and non-analyzed ticket counts.
- AI analysis completion rate.
- Escalation counts.
- Status, priority, category, department and team breakdowns.

The resulting statistics can be formatted as an HTML management
report and delivered using email.

The data quality audit independently checks ticket completeness,
duplicate identifiers, email and timestamp formats, and selected
business-rule consistency.

The audit is read-only and does not automatically modify records.

---

## 9. Centralized Error Handling

The centralized error handler performs the following operations:

1. Receive workflow failure information.
2. Identify the failed workflow and node.
3. Classify the failure.
4. Generate a predefined, sanitized error summary.
5. Store the failure in the error log table.
6. Notify the administrator.

Supported error classifications include:

- Input Validation Error
- AI Validation Error
- AI Processing Error
- Database Error
- Notification Error
- General Workflow Error

The custom error log excludes raw error messages and stack traces.

---

## 10. External Integrations

### Google Gemini

Gemini assists with:

- Technical complaint summarization.
- Issue category identification.
- Priority recommendation.
- Possible cause identification.
- Troubleshooting suggestions.
- Support team recommendations.
- Escalation recommendations.

AI-generated responses are checked using JavaScript before
being used for business decisions.

### Gmail SMTP

SMTP email notifications support:

- Employee acknowledgements.
- Support team assignments.
- Escalation alerts.
- Potential outage alerts.
- Management reports.
- Administrator error notifications.

During prototype testing, notifications are routed to a
configured test mailbox.

---

## 11. Security and Privacy

The prototype implements:

- Localhost-bound Docker port configuration.
- n8n-managed service credentials.
- Form input validation.
- AI response structure validation.
- Prompt-level instructions for handling untrusted complaint data.
- Form privacy notices.
- AI request data minimization.
- Sanitized custom error summaries.
- Read-only data quality auditing.
- Sanitized workflow exports.

Direct employee name and email fields are not explicitly
included in the Gemini prompt.

However, information entered into free-text complaint fields
could still contain sensitive data.

Exported workflows exclude configured credential references
and private email fields. Database and error workflow
references require reconfiguration after import.

---

## 12. Deployment Architecture

```mermaid

flowchart LR

    subgraph HOST["Local Computer"]

        B[Web Browser]



        subgraph DOCKER["Docker Container"]

            N[n8n]

            D[(Persistent n8n Data)]

        end



        B -->|localhost port 5678| N

        N <--> D

    end



    N <-->|API requests| G[Google Gemini]

    N -->|SMTP email| S[Gmail]

```

The local n8n port is bound to:

127.0.0.1:5678

Application data is retained using a Docker volume.

---

## 13. Current Limitations

This project is a locally hosted functional prototype,
not a production-certified enterprise helpdesk.

Current limitations include:

- No organization-wide authentication or role-based access control.
- No comprehensive automatic sensitive-data redaction.
- Incident monitoring and reporting are manually triggered.
- AI recommendations require human judgment when appropriate.
- No automated ticket resolution or closure.
- Internal n8n execution history may retain original data.
- Email inbox placement is not guaranteed.
- Imported and sanitized workflows require configuration
&#x20; and runtime verification.
- Five historical data quality findings remain in development records.

---

## 14. Future Enhancements

- Employee and administrator authentication.
- Role-based access control.
- Scheduled incident monitoring.
- Automated reporting schedules.
- Interactive helpdesk dashboard.
- Ticket resolution and lifecycle management.
- SLA monitoring.
- Sensitive-data detection and redaction.
- Improved incident correlation.
- Production deployment and backup recovery testing.

---

## 15. Architecture Summary

The system demonstrates the integration of AI-assisted complaint
analysis, deterministic workflow automation, persistent data
storage, notification services, incident monitoring and
quality assurance within a modular n8n architecture.
