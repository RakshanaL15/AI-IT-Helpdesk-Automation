# AI-Powered IT Helpdesk Automation

An intelligent IT support workflow automation system built using n8n,
Google Gemini AI, JavaScript, and Docker.

The system automates IT complaint analysis, ticket prioritization,
knowledge base retrieval, support team assignment, escalation,
incident monitoring, management reporting, and data quality auditing.

## Project Overview

Traditional IT helpdesk operations often involve manual complaint
classification, prioritization, ticket assignment, and reporting.

This project demonstrates how artificial intelligence and workflow
automation can reduce repetitive support activities while maintaining
human oversight of important technical decisions.

The application is implemented as a locally hosted, integrated
IT helpdesk automation prototype.

## Project Highlights

| Component | Count |
|---|---:|
| Total workflows | 9 |
| Workflow nodes | 51 |
| Core automation workflows | 5 |
| Setup workflows | 1 |
| Testing workflows | 3 |
| Database tables | 4 |
| Custom database fields | 44 |
| Knowledge base articles | 7 |

## Problems Addressed

| Traditional IT Helpdesk | Proposed Automation System |
|---|---|
| Manual complaint analysis | AI-powered complaint analysis |
| Manual priority assignment | Automated priority recommendations and safeguards |
| Delayed ticket routing | Automated support team assignment |
| Repetitive troubleshooting | Knowledge base-assisted recommendations |
| Missed urgent complaints | Rule-based escalation |
| Repeated network complaints | Potential outage detection |
| Manual report preparation | Automated management reporting |
| Inconsistent ticket records | Data quality auditing |
| Untracked workflow failures | Centralized error handling |

## Key Features

### 1. Automated Ticket Submission

- Employee-friendly IT support request form.
- Required field validation and input length restrictions.
- Automatic ticket ID generation.
- Persistent ticket storage.
- Employee acknowledgement notifications.

### 2. AI-Powered Complaint Analysis

- Google Gemini integration.
- Natural language complaint summarization.
- Issue classification and priority recommendation.
- Possible cause identification.
- Safe troubleshooting recommendations.
- Structured JSON response validation.

### 3. Knowledge Base Integration

- Seven predefined IT support knowledge base articles.
- Retrieval of active reference articles.
- Context-aware troubleshooting recommendations.
- Human review when relevant guidance is unavailable.

### 4. Intelligent Ticket Routing and Escalation

- Automated support team assignment.
- Business-impact-based priority safeguards.
- Escalation of High and Critical priority tickets.
- Security-related escalation.
- Employee, support team, and escalation notifications.
- Human-controlled final ticket resolution.

### 5. Incident Monitoring

- Duplicate ticket detection.
- Potential network outage detection.
- Configurable incident detection window.
- Repeated outage alert suppression.
- Persistent outage alert history.

### 6. Reports and Analytics

- Total ticket statistics.
- Ticket status and priority breakdowns.
- AI analysis completion rate.
- Escalation statistics.
- Department, category, and support team breakdowns.
- HTML management report generation.

### 7. Data Quality Auditing

- Required field validation.
- Duplicate ticket ID detection.
- Incomplete AI analysis detection.
- Escalation consistency checks.
- Read-only auditing with errors and warnings.

### 8. Centralized Error Handling

- Workflow failure monitoring.
- Error classification.
- Persistent error logs.
- Administrator email notifications.
- Sanitized error summaries.
- Controlled workflow failure testing.

## System Architecture

```mermaid

flowchart TD

    A[Employee Support Request] --> B[Input Validation]

    B --> C[Ticket Generation]

    C --> D[(Ticket Database)]

    D --> E[Knowledge Base Retrieval]

    K[(Knowledge Base)] --> E

    E --> F[Google Gemini AI]

    F --> G[AI Response Validation]

    G --> H[Ticket Update and Routing]

    H --> I{Escalation Required?}

    I -->|Yes| J[Escalated Ticket]

    I -->|No| L[Assigned Ticket]

    J --> M[Email Notifications]

    L --> M

    D --> N[Incident Monitoring]

    D --> O[Reports and Analytics]

    D --> P[Data Quality Audit]

    Q[Centralized Error Handler] --> R[(Error Logs)]

    Q --> S[Administrator Notification]

    N --> T[(Outage Alert History)]

```

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n 3.7.6 | Workflow orchestration and automation |
| Google Gemini 3.5 Flash-Lite | AI-powered complaint analysis |
| JavaScript | Validation, processing, and business rules |
| n8n Data Tables | Persistent application data storage |
| SQLite | Local n8n backend database |
| Docker | Containerized local deployment |
| Gmail SMTP | Email notification delivery |
| JSON | Structured data exchange and workflow exports |
| Mermaid | Architecture and workflow diagrams |
| Markdown | Technical documentation |
| Python | Workflow export sanitization and verification |

## Workflow Inventory

| Workflow | Type | Nodes |
|---|---|---:|
| Ticket Submission | Core | 18 |
| Incident Monitoring | Core | 10 |
| Centralized Error Handler | Core | 4 |
| Reports and Analytics | Core | 5 |
| Data Quality Audit | Core | 3 |
| Knowledge Base Setup | Setup | 3 |
| AI Validation Tests | Testing | 4 |
| Email Test | Testing | 2 |
| Error Handler Integration Test | Testing | 2 |
| Total | | 51 |

## Ticket Processing Workflow

1. An employee submits an IT complaint.
2. The system validates the submitted information.
3. A ticket is generated and stored.
4. Knowledge base articles are retrieved.
5. Gemini analyzes the complaint using the reference context.
6. The AI response is validated.
7. Business rules determine the routing and escalation decision.
8. The ticket record is updated.
9. Relevant email notifications are sent.
10. Human IT support personnel handle the final resolution.

## Ticket Priority Rules

| Priority | Business Impact |
|---|---|
| Low | Minor inconvenience |
| Medium | Work partially blocked |
| High | Work completely blocked |
| Critical | Major organization-wide outage |

High and Critical priority tickets require escalation.

Multiple-employee impact is handled with a minimum High priority
safeguard.

The system combines AI recommendations with deterministic
business rules rather than relying entirely on AI decisions.

## Support Teams

| Support Team | Responsibility |
|---|---|
| IT Helpdesk | General technical support |
| Network Support | Wi-Fi and network connectivity |
| Hardware Support | Devices and printer issues |
| Application Support | Software and application issues |
| Identity and Access Management | Account and access problems |
| Security Team | Security-related complaints |

## Database Design

The application uses four n8n Data Tables:

| Table | Custom Fields | Purpose |
|---|---:|---|
| it_helpdesk_tickets | 22 | Employee complaints and AI analysis |
| it_helpdesk_knowledge_base | 9 | Technical support reference articles |
| it_helpdesk_outage_alerts | 5 | Incident alert history |
| it_helpdesk_error_logs | 8 | Workflow error records |
| Total | 44 | |

See [Database Schema](database/database-schema.md) for column
definitions and data types.

## Repository Structure

```text

AI-IT-Helpdesk-Automation/

├── README.md

├── workflows/

│   ├── core/

│   │   ├── ticket-submission.json

│   │   ├── incident-monitoring.json

│   │   ├── centralized-error-handler.json

│   │   ├── reports-and-analytics.json

│   │   └── data-quality-audit.json

│   ├── setup/

│   │   └── knowledge-base-setup.json

│   └── testing/

│       ├── ai-validation-tests.json

│       ├── email-test.json

│       └── error-handler-integration-test.json

├── database/

│   └── database-schema.md

├── docs/

│   ├── installation-guide.md

│   ├── technical-implementation.md

│   ├── architecture/

│   │   ├── system-architecture.md

│   │   └── workflow-diagrams.md

│   └── testing/

│       └── test-report.md

├── screenshots/

└── demo/

```

## Installation Requirements

- Docker Desktop or a compatible Docker environment.
- n8n.
- Google Gemini API credentials.
- An SMTP email account.
- A modern web browser.
- Internet connectivity.

The tested local environment uses n8n version 3.7.6 and the
Gemini model `models/gemini-3.5-flash-lite`.

The exported workflows are intentionally inactive and sanitized.

Before running them in another n8n instance:

1. Create the required Data Tables.
2. Import the workflow JSON files.
3. Configure your own Gemini and SMTP credentials.
4. Reconnect the Data Table references.
5. Configure notification email addresses.
6. Restore centralized error workflow associations.
7. Execute controlled tests before publishing any workflow.

For detailed instructions, refer to the
[Installation Guide](docs/installation-guide.md).

The sanitized exports require local configuration and have not yet
been independently runtime-tested in a fresh n8n instance.

## Testing and Validation

The original local implementation was tested using synthetic
employee complaints and controlled workflow failures.

Validated scenarios include:

- Successful ticket submission and persistence.
- Invalid form input handling.
- AI response validation.
- Priority enforcement.
- Support team assignment.
- High-priority ticket escalation.
- Email notification delivery.
- Duplicate ticket and potential outage detection.
- Repeated outage alert suppression.
- Management report generation.
- Data quality auditing.
- Empty dataset handling.
- Centralized error handler integration.

### Final End-to-End QA Test

| Field | Result |
|---|---|
| Ticket ID | IT-86 |
| Issue | Unable to connect to office Wi-Fi |
| Business Impact | Work completely blocked |
| AI Analysis | Completed |
| Priority | High |
| Category | Network |
| Assigned Team | Network Support |
| Knowledge Base Article | KB-001 |
| Escalation Required | Yes |
| Ticket Status | Escalated |
| Database Persistence | Successful |
| Employee Notification | Delivered |
| Team Notification | Delivered |
| Escalation Notification | Delivered to spam folder |

The final QA test demonstrated successful integration of the
ticket processing, knowledge base, AI, database, routing,
escalation, and notification components.

### Final QA Dataset Statistics

| Metric | Result |
|---|---:|
| Total stored tickets | 11 |
| AI-analyzed tickets | 7 |
| AI analysis completion rate | 63.64% |
| Tickets requiring escalation | 4 |
| Tickets marked resolved | 0 |
| Data audit findings | 5 |
| Audit errors | 1 |
| Audit warnings | 4 |

These results represent a mixed synthetic development and
testing dataset, including earlier incomplete records.

The AI analysis completion rate is not an AI classification
accuracy measurement.

### Repository Verification

| Verification | Result |
|---|---:|
| Workflow files verified | 9/9 |
| Workflow nodes preserved | 51/51 |
| Credential references removed | 8 |
| Email nodes sanitized | 7 |
| Data Table references sanitized | 12 |
| Error workflow associations removed | 5 |

The original workflow connection structures and business
logic were preserved during sanitization.

Refer to the [Software Testing Report](docs/testing/test-report.md)
for detailed testing results and limitations.

## Security and Privacy

- Local n8n access restricted to the loopback interface.
- Credentials managed within n8n.
- Credential references removed from exported workflows.
- Personal notification addresses replaced with example addresses.
- Instance-specific Data Table references removed.
- Exported workflows inactive by default.
- Explicit privacy warning on the complaint form.
- Complaint fields treated as untrusted data in the AI prompt.
- No automatic ticket closure.
- No password requests in AI troubleshooting instructions.
- Sanitized error summaries instead of raw error messages in
&#x20; application error logs.

The privacy warning does not guarantee that sensitive content
is never submitted.

Production deployment would require additional privacy controls,
authentication, access management, and retention policies.

Repository sanitization checks do not constitute a comprehensive
security audit.

## Use Cases

The system demonstrates automation applicable to:

- Corporate IT support departments.
- Educational institutions.
- Small and medium-sized businesses.
- Internal technical support teams.
- IT service management prototypes.
- Workflow automation and AI integration demonstrations.

## Limitations

- Designed and tested as a local prototype.
- Requires internet access for Gemini and SMTP services.
- AI-generated recommendations require human review.
- Production-grade authentication and authorization are not
&#x20; implemented.
- Incident detection identifies potential outages rather than
&#x20; confirming infrastructure failures.
- Email delivery is subject to provider filtering and quotas.
- Automated ticket resolution is intentionally excluded.
- Continuous production monitoring schedules have not been
&#x20; established.
- No formal AI accuracy or large-scale performance benchmark
&#x20; has been conducted.
- Fresh-instance import testing remains pending.
- Production deployment and disaster recovery validation remain
&#x20; future work.

## Future Enhancements

- Dedicated employee and administrator dashboards.
- Role-based access control.
- SLA tracking and breach notifications.
- Full ticket lifecycle management.
- Employee feedback and satisfaction tracking.
- Automatic ticket recovery and retry mechanisms.
- Semantic knowledge base retrieval.
- Integration with enterprise IT service management platforms.
- Infrastructure monitoring integration.
- Automated regression testing.
- Secure production deployment.

## Documentation

| Document | Description |
|---|---|
| [Installation Guide](docs/installation-guide.md) | Setup and configuration instructions |
| [System Architecture](docs/architecture/system-architecture.md) | System design and component interactions |
| [Workflow Diagrams](docs/architecture/workflow-diagrams.md) | Individual workflow processing diagrams |
| [Database Schema](database/database-schema.md) | Data tables, fields, and data types |
| [Technical Implementation](docs/technical-implementation.md) | Business logic, AI integration, and engineering decisions |
| [Software Testing Report](docs/testing/test-report.md) | Functional testing, integration testing, and QA results |

## Learning Outcomes

This project demonstrates practical experience in:

- Workflow automation.
- API and AI model integration.
- Prompt engineering.
- JavaScript business logic.
- Structured JSON validation.
- Database design and data persistence.
- Conditional routing and escalation.
- Email service integration.
- Error handling and incident monitoring.
- Software testing and quality assurance.
- Python-based workflow export verification.
- Docker-based deployment.
- Technical documentation and secure workflow exports.

## Author

**Rakshana L**

Artificial Intelligence and Machine Learning Student

GitHub: [RakshanaL15](https://github.com/RakshanaL15)

## Project Status

Implemented and functionally tested as a local IT helpdesk
automation prototype.

Core implementation, local functional testing, and technical
documentation have been completed.

The project demonstrates AI-assisted workflow automation
with deterministic business rules and human oversight.
