# Database Schema

## AI-Powered IT Helpdesk Automation

The application uses four persistent n8n Data Tables
with a total of 44 custom columns.

The following schemas were extracted and verified
from the exported n8n workflow configurations.

All four tables also contain n8n-managed system fields:

- id: Automatically generated row identifier.
- createdAt: Record creation timestamp.
- updatedAt: Record update timestamp.

Do not manually recreate these system-generated columns.

---

## 1. Ticket Database

Table name: `it_helpdesk_tickets`

Purpose: Store employee complaints, AI-generated analysis,
ticket assignment and escalation information.

| Column | Data Type | Description |
|---|---|---|
| ticket_id | String | Application-generated ticket identifier |
| employee_name | String | Employee name |
| employee_email | String | Employee email address |
| department | String | Employee department |
| issue_title | String | Short complaint title |
| issue_category | String | Submitted issue category |
| issue_description | String | Detailed complaint description |
| business_impact | String | Reported impact on work |
| created_at | String | Ticket submission timestamp |
| status | String | Current ticket status |
| priority | String | Ticket priority |
| assigned_to | String | Assigned IT support team |
| ai_summary | String | AI-generated complaint summary |
| ai_category | String | AI-recommended issue category |
| possible_causes | String | Possible technical causes |
| troubleshooting_steps | String | Recommended troubleshooting steps |
| recommended_team | String | AI-recommended support team |
| escalation_required | Boolean | Whether human escalation is required |
| escalation_reason | String | Reason for escalation |
| ai_analyzed | Boolean | AI analysis completion indicator |
| kb_found | Boolean | Knowledge base match indicator |
| kb_article_ids | String | Referenced knowledge base article identifiers |

Total custom columns: 22

### Ticket Status Values

- Open
- Assigned
- Escalated

The reporting and auditing logic also recognizes
Resolved and Closed records where applicable.

### Priority Values

- Pending
- Low
- Medium
- High
- Critical

Pending is the initial priority before AI analysis.

### Ticket Identifier

The ticket identifier is generated using the n8n execution ID.

Example: IT-86

AI analysis fields may initially be empty until the
ticket processing workflow completes.

---

## 2. Knowledge Base

Table name: `it_helpdesk_knowledge_base`

Purpose: Store reusable IT troubleshooting guidance
for AI-assisted complaint analysis.

| Column | Data Type | Description |
|---|---|---|
| article_id | String | Knowledge base article identifier |
| category | String | Technical issue category |
| issue_title | String | Article title |
| symptoms | String | Common issue symptoms |
| possible_causes | String | Potential technical causes |
| troubleshooting_steps | String | Recommended resolution guidance |
| recommended_team | String | Responsible support team |
| escalation_guidelines | String | Conditions for human escalation |
| is_active | Boolean | Article availability indicator |

Total custom columns: 9

### Initial Knowledge Base

| Article ID | Category | Topic |
|---|---|---|
| KB-001 | Network | Wi-Fi connectivity |
| KB-002 | Hardware | Laptop hardware issues |
| KB-003 | Software | Application problems |
| KB-004 | Email | Email delivery issues |
| KB-005 | Account and Access | Account access issues |
| KB-006 | Printer | Printer problems |
| KB-007 | Other | Suspected phishing |

The Knowledge Base Setup workflow populates these
reference articles.

---

## 3. Outage Alert History

Table name: `it_helpdesk_outage_alerts`

Purpose: Record previously issued outage notifications
and support repeated-alert suppression.

| Column | Data Type | Description |
|---|---|---|
| incident_key | String | Application-generated incident grouping key |
| issue_group | String | Network issue grouping |
| ticket_ids | String | Related ticket identifiers |
| last_alert_at | String | Most recent alert timestamp |
| affected_employees | Number | Number of affected employees |

Total custom columns: 5

The incident monitoring workflow uses this table to
check whether an outage alert was recently sent.

The configured cooldown period is 30 minutes.

---

## 4. Centralized Error Logs

Table name: `it_helpdesk_error_logs`

Purpose: Store sanitized information about workflow failures.

| Column | Data Type | Description |
|---|---|---|
| workflow_name | String | Name of the failed workflow |
| execution_id | String | Failed execution identifier |
| failed_node | String | Name of the failed node |
| error_type | String | Classified error category |
| error_summary | String | Predefined sanitized error summary |
| execution_mode | String | Workflow execution mode |
| logged_at | String | Error logging timestamp |
| test_data | Boolean | Identifies test-generated error records |

Total custom columns: 8

The custom error log excludes raw exception messages
and stack traces.

---

## 5. Database Dependency Mapping

After importing the sanitized workflow JSON files,
select the correct Data Table in each node.

| Workflow | Node | Data Table |
|---|---|---|
| Ticket Submission | Store Ticket | it_helpdesk_tickets |
| Ticket Submission | Update Ticket with AI Analysis | it_helpdesk_tickets |
| Ticket Submission | Save Escalated Ticket | it_helpdesk_tickets |
| Ticket Submission | Save Assigned Ticket | it_helpdesk_tickets |
| Ticket Submission | Retrieve Knowledge Base | it_helpdesk_knowledge_base |
| Incident Monitoring | Retrieve Existing Tickets | it_helpdesk_tickets |
| Incident Monitoring | Retrieve Previous Outage Alerts | it_helpdesk_outage_alerts |
| Incident Monitoring | Save Outage Alert History | it_helpdesk_outage_alerts |
| Reports and Analytics | Retrieve All Tickets | it_helpdesk_tickets |
| Data Quality Audit | Retrieve Tickets for Audit | it_helpdesk_tickets |
| Knowledge Base Setup | Store Knowledge Base Articles | it_helpdesk_knowledge_base |
| Centralized Error Handler | Save Error Log | it_helpdesk_error_logs |

Total Data Table references: 12

---

## 6. Data Storage Conventions

- Application timestamps are stored as strings.
- AI-generated lists are converted into readable strings.
- Boolean fields represent processing and escalation flags.
- Numeric fields represent affected employee counts.
- Ticket and article associations use application identifiers.
- Database operations are managed through n8n Data Table nodes.

These schemas do not define database-enforced foreign keys.
Relationships and selected consistency rules are managed
by workflow logic.

---

## 7. Database Privacy

The public repository contains schema documentation and
sanitized workflow definitions.

Private database files, credentials and existing employee
records must not be committed to the repository.

Use synthetic complaint data when reproducing the project.

---

## 8. Schema Summary

| Table | Custom Columns |
|---|---:|
| it_helpdesk_tickets | 22 |
| it_helpdesk_knowledge_base | 9 |
| it_helpdesk_outage_alerts | 5 |
| it_helpdesk_error_logs | 8 |
| Total | 44 |
