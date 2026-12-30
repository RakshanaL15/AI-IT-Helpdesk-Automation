# Detailed Workflow Diagrams

## AI-Powered IT Helpdesk Automation

This document describes the five core workflows, one setup
workflow and three testing workflows used in the project.

---

## 1. Ticket Submission Workflow

**Purpose:** Process employee IT complaints from submission
through AI analysis, assignment, escalation and notifications.

```mermaid

flowchart TD

    A[On Form Submission] --> B[Validate Form Input]

    B --> C[Generate Ticket Details]

    C --> D[Store Ticket]

    D --> E[Retrieve Knowledge Base]

    E --> F[Prepare AI Context]

    F --> G[Analyze IT Complaint]

    AI[Google Gemini Chat Model] -. Model .-> G

    G --> H[Validate AI Response]

    H --> I[Update Ticket with AI Analysis]

    I --> J[Prepare Routing Decision]

    J --> K{Escalation Required?}



    K -->|Yes| L[Save Escalated Ticket]

    K -->|No| M[Save Assigned Ticket]



    L --> N[Send Employee Acknowledgement]

    M --> N



    N --> O[Notify Support Team]

    O --> P{Alert Required?}



    P -->|Yes| Q[Send Escalation Alert]

    P -->|No| R[End]

    Q --> R

```

### Output

- Unique ticket identifier.
- AI-generated summary.
- Issue category and priority.
- Possible causes and troubleshooting recommendations.
- Assigned support team.
- Escalation decision.
- Persistent ticket record.
- Email notifications.

---

## 2. Incident Monitoring Workflow

**Purpose:** Detect duplicate tickets and potential network
outages using stored complaint records.

```mermaid

flowchart TD

    A[Manual Trigger] --> B[Retrieve Existing Tickets]

    B --> C[Prepare Monitoring Input]

    C --> D[Detect Duplicate Tickets]

    D --> E[Detect Potential Outages]

    E --> F[Retrieve Previous Outage Alerts]

    F --> G[Prepare Outage Alerts]

    G --> H{Outage Alert Required?}



    H -->|Yes| I[Send Outage Alert]

    I --> J[Save Outage Alert History]

    J --> K[End]



    H -->|No| K

```

### Business Rules

- Duplicate detection window: 30 minutes.
- Outage detection window: 30 minutes.
- Outage threshold: three affected employees.
- Alert cooldown: 30 minutes.
- Duplicate complaints are identified without automatically
&#x20; deleting or merging records.
- Potential outages require investigation.

---

## 3. Reports and Analytics Workflow

**Purpose:** Calculate ticket statistics and generate
management reports.

```mermaid

flowchart LR

    A[Manual Trigger] --> B[Retrieve All Tickets]

    B --> C[Calculate Ticket Statistics]

    C --> D[Generate Management Report]

    D --> E[Send Management Report]

```

### Report Metrics

- Total tickets.
- Resolved and unresolved tickets.
- AI analysis completion rate.
- Escalation counts.
- Status breakdown.
- Priority breakdown.
- Category breakdown.
- Department breakdown.
- Support team breakdown.

Management reports are generated using HTML and sent
through SMTP email.

---

## 4. Data Quality Audit Workflow

**Purpose:** Identify incomplete and inconsistent ticket
records without modifying the database.

```mermaid

flowchart LR

    A[Manual Trigger] --> B[Retrieve Tickets for Audit]

    B --> C[Validate Ticket Data]

    C --> D[Audit Summary]

```

### Validation Areas

- Required fields.
- Duplicate ticket identifiers.
- Email format.
- Timestamp format.
- AI analysis completion.
- Support team assignment.
- Escalation consistency.

The audit summary is the output of the validation node,
not an additional configured n8n node.

---

## 5. Centralized Error Handler

**Purpose:** Record workflow failures and notify the
administrator using sanitized error summaries.

```mermaid

flowchart LR

    A[Error Trigger] --> B[Prepare Error Log]

    B --> C[Save Error Log]

    C --> D[Send Admin Error Alert]

```

### Error Log Contents

- Workflow name.
- Execution identifier.
- Failed node.
- Error category.
- Sanitized error summary.
- Execution mode.
- Timestamp.
- Test data indicator.

Raw exceptions and stack traces are excluded from the
custom error log.

---

## 6. Knowledge Base Setup Workflow

**Purpose:** Populate reusable IT troubleshooting articles.

```mermaid

flowchart LR

    A[Manual Trigger] --> B[Generate KB Articles]

    B --> C[Store Knowledge Base Articles]

```

Knowledge base records are inserted or updated using
their unique article identifiers.

The articles provide reference material for AI-assisted
complaint analysis.

---

## 7. AI Validation Tests

**Purpose:** Test AI response validation independently of
live Gemini API requests.

```mermaid

flowchart LR

    A[Manual Trigger] --> B[Prepare AI Context]

    B --> C[Mock AI Response]

    C --> D[Validate AI Response]

```

### Test Scenarios

- Valid AI response.
- Invalid JSON.
- Null response.
- Array response.
- Missing summary.
- Invalid priority.
- Invalid escalation boolean.
- Invalid list values.

Mock responses allow validation testing without
consuming API quota.

---

## 8. Email Test Workflow

**Purpose:** Verify SMTP connectivity and email delivery.

```mermaid

flowchart LR

    A[Manual Trigger] --> B[Send an Email]

```

Email connectivity was verified using the configured
test mailbox.

---

## 9. Error Handler Integration Test

**Purpose:** Verify automatic error workflow execution
using an intentional failure.

```mermaid

flowchart LR

    A[Webhook] --> B[Simulate QA Failure]

    B -. Automatic error workflow .-> C[Centralized Error Handler]

```

The first two nodes belong to the integration test workflow.
The centralized error handler is a separate workflow.

The integration test workflow was temporarily published,
executed through its production webhook, and subsequently
unpublished.

Successful automatic error handling, database insertion
and administrator notification were verified.

---

## 10. Workflow Execution Summary

| Workflow | Trigger | Prototype Status |
|---|---|---|
| Ticket Submission | Form Trigger | Tested |
| Incident Monitoring | Manual Trigger | Tested |
| Reports and Analytics | Manual Trigger | Tested |
| Data Quality Audit | Manual Trigger | Tested |
| Centralized Error Handler | Error Trigger | Published and tested |
| Knowledge Base Setup | Manual Trigger | Tested |
| AI Validation Tests | Manual Trigger | Tested |
| Email Test | Manual Trigger | Tested |
| Error Handler Integration Test | Webhook | Tested and unpublished |

---

## 11. Portability Notes

The exported JSON workflows have been sanitized for
portfolio publication.

After importing them into another n8n instance, users
must configure their own:

- Gemini credentials.
- SMTP credentials.
- Sender and recipient email addresses.
- Data table selections.
- Centralized error workflow associations.

The exported workflows are inactive by default and
require configuration and runtime testing before use.
