# Installation and Configuration Guide

## 1. Overview

This guide describes how to configure and run the AI-Powered IT
Helpdesk Automation project in a local n8n environment.

The original implementation was developed and tested on Windows
using Docker Desktop.

## 2. Prerequisites

- Windows 10/11 or another Docker-compatible operating system.
- Docker Desktop or a compatible Docker environment.
- Internet connectivity.
- Google Gemini API credentials.
- An SMTP-compatible email account.
- A modern web browser.

### Tested Application Versions

| Component | Version |
|---|---|
| n8n | 3.7.6 |
| Gemini | models/gemini-3.5-flash-lite |

API availability, model availability, free-tier limits, and email
provider requirements may vary.

## 3. Download the Project

Download or clone the project repository.

After downloading, navigate to the project directory.

```powershell

cd AI-IT-Helpdesk-Automation

```

The repository contains sanitized workflow JSON files and
documentation.

It does not contain production credentials or a live database backup.

## 4. Set Up n8n Using Docker

The following commands are intended for a fresh local installation.

If an existing n8n container is already configured, do not recreate
or remove it unnecessarily.

### 4.1 Verify Docker

```powershell

docker --version

```

Ensure Docker Desktop is running.

### 4.2 Download n8n

```powershell

docker pull n8nio/n8n:3.7.6

```

This command assumes the matching version tag is available.
If unavailable, use an officially available compatible version
and validate the imported workflows.

### 4.3 Create Persistent Storage

```powershell

docker volume create ai_it_helpdesk_n8n_data

```

The Docker volume preserves n8n data across container restarts.

### 4.4 Create the Container

```powershell
docker run -d `
  --name ai-it-helpdesk-n8n `
  -p 127.0.0.1:5678:5678 `
  -e GENERIC_TIMEZONE=Asia/Kolkata `
  -e TZ=Asia/Kolkata `
  -v ai_it_helpdesk_n8n_data:/home/node/.n8n `
  n8nio/n8n:3.7.6
```

The port is restricted to the loopback interface for local access.

### 4.5 Verify the Container

```powershell

docker ps

```

```powershell

docker port ai-it-helpdesk-n8n

```

Expected port mapping:

```text

5678/tcp -> 127.0.0.1:5678

```

### 4.6 Open n8n

Open the following URL in a browser:

```text

http://localhost:5678

```

Complete the initial account setup if required.

## 5. Create Application Data Tables

Navigate to the Data Tables section in the n8n Personal project.

Create the following four tables.

| Table Name | Custom Fields |
|---|---:|
| it_helpdesk_tickets | 22 |
| it_helpdesk_knowledge_base | 9 |
| it_helpdesk_outage_alerts | 5 |
| it_helpdesk_error_logs | 8 |
| Total | 44 |

Refer to the complete schema:

[Database Schema](../database/database-schema.md)

Use the exact column names and data types specified in the schema.

The internal ID and system timestamps are managed by n8n.

## 6. Configure Google Gemini Credentials

1. Obtain your own Gemini API credentials through Google AI Studio.
2. Open the Credentials section in n8n.
3. Create a Google Gemini API credential.
4. Enter your API key securely.
5. Save and verify the credential.

Suggested credential name:

```text

Gemini - IT Helpdesk

```

Never include the API key in:

- Workflow JavaScript.
- GitHub repositories.
- README files.
- Screenshots.
- Public documentation.

The original AI model configuration uses:

```text

models/gemini-3.5-flash-lite

```

If the model is unavailable, choose a compatible supported model
and repeat the AI validation tests.

## 7. Configure SMTP Credentials

Create an SMTP credential inside n8n.

The original implementation uses Gmail SMTP.

| Configuration | Value |
|---|---|
| SMTP Host | smtp.gmail.com |
| Port | 465 |
| SSL/TLS | Enabled |
| Username | Your email address |
| Password | Your authorized app password |

Suggested credential name:

```text

Gmail - IT Helpdesk

```

Gmail app passwords require an eligible Google account and
appropriate account security settings.

Alternatively, configure another authorized SMTP provider.

Never use or share another person's credentials.

## 8. Import Workflow JSON Files

The repository includes nine workflow exports.

Create new workflows in n8n and import the JSON files using the
Import JSON option.

Do not import into existing production workflows unintentionally.

### Recommended Import Order

| Order | Workflow File |
|---:|---|
| 1 | workflows/setup/knowledge-base-setup.json |
| 2 | workflows/core/centralized-error-handler.json |
| 3 | workflows/core/ticket-submission.json |
| 4 | workflows/core/incident-monitoring.json |
| 5 | workflows/core/reports-and-analytics.json |
| 6 | workflows/core/data-quality-audit.json |
| 7 | workflows/testing/ai-validation-tests.json |
| 8 | workflows/testing/email-test.json |
| 9 | workflows/testing/error-handler-integration-test.json |

All exported workflows are intentionally inactive.

Importing a workflow does not complete its configuration.

## 9. Reconnect Data Table References

Instance-specific Data Table references were removed during
repository sanitization.

Open each listed node and select the appropriate local Data Table.

### Ticket Submission Workflow

| Node | Data Table |
|---|---|
| Store Ticket | it_helpdesk_tickets |
| Update Ticket with AI Analysis | it_helpdesk_tickets |
| Retrieve Knowledge Base | it_helpdesk_knowledge_base |
| Save Escalated Ticket | it_helpdesk_tickets |
| Save Assigned Ticket | it_helpdesk_tickets |

### Incident Monitoring Workflow

| Node | Data Table |
|---|---|
| Retrieve Existing Tickets | it_helpdesk_tickets |
| Retrieve Previous Outage Alerts | it_helpdesk_outage_alerts |
| Save Outage Alert History | it_helpdesk_outage_alerts |

### Other Workflows

| Workflow | Node | Data Table |
|---|---|---|
| Centralized Error Handler | Save Error Log | it_helpdesk_error_logs |
| Reports and Analytics | Retrieve All Tickets | it_helpdesk_tickets |
| Data Quality Audit | Retrieve Tickets for Audit | it_helpdesk_tickets |
| Knowledge Base Setup | Store Knowledge Base Articles | it_helpdesk_knowledge_base |

Total Data Table references to reconnect: 12.

After selecting a table, verify that its operations, column mappings,
filters, and expressions match the exported workflow configuration.

## 10. Initialize the Knowledge Base

Open:

```text

IT Helpdesk - Knowledge Base Setup

```

Configure the knowledge base Data Table reference and execute
the workflow manually.

Verify that the knowledge base contains seven articles.

| Article ID | Category | Support Team |
|---|---|---|
| KB-001 | Network | Network Support |
| KB-002 | Hardware | Hardware Support |
| KB-003 | Software | Application Support |
| KB-004 | Email | IT Helpdesk |
| KB-005 | Account and Access | Identity and Access Management |
| KB-006 | Printer | Hardware Support |
| KB-007 | Other | Security Team |

Check that the required articles are marked active.

## 11. Reconnect AI Credentials

Open the Ticket Submission workflow.

Select the Google Gemini Chat Model node.

Configure:

- Your Gemini credential.
- The supported Gemini model.
- Existing model options.

Preserve the complaint analysis prompt and AI response validation
logic.

## 12. Configure Email Notification Nodes

Connect your SMTP credential to all seven email nodes.

| Workflow | Node |
|---|---|
| Ticket Submission | Send Employee Acknowledgement |
| Ticket Submission | Notify Support Team |
| Ticket Submission | Send Escalation Alert |
| Incident Monitoring | Send Outage Alert |
| Reports and Analytics | Send Management Report |
| Centralized Error Handler | Send Admin Error Alert |
| Email Test | Send an Email |

The repository uses example addresses:

```text

sender@example.com

recipient@example.com

```

Replace these placeholders with your own authorized sender and
recipient addresses.

During development, route all notifications to a controlled test
mailbox.

Keep the TEST labels until real notification routing is designed,
authorized, configured, and validated.

## 13. Configure Centralized Error Handling

Complete the Data Table and SMTP configuration of:

```text

IT Helpdesk - Centralized Error Handler

```

Configure this workflow as the error workflow in the settings
of the following workflows:

1. Ticket Submission.
2. Incident Monitoring.
3. Reports and Analytics.
4. Data Quality Audit.
5. Error Handler Integration Test.

Save the configurations.

Publish the centralized error handler as appropriate for the
local test environment.

Manual execution failures should not be relied upon to trigger
the automatic error workflow.

Use the controlled integration test to validate automatic error
handling, and unpublish the test workflow afterward.

## 14. Validate the Installation

### Test 1: Email Delivery

Execute the Email Test workflow manually.

Expected result:

- Successful SMTP execution.
- Test email received in the configured mailbox.

Check the spam folder if the message does not appear in the inbox.

### Test 2: AI Response Validation

Execute the AI Validation Tests workflow.

Expected result:

- Valid AI responses are accepted.
- Invalid AI responses are rejected.
- Business priority safeguards are enforced.

### Test 3: Ticket Submission

Open the Ticket Submission workflow and start a test form execution.

Use synthetic employee data.

Example:

| Field | Test Value |
|---|---|
| Employee Name | Demo Employee |
| Employee Email | employee@example.com |
| Department | Operations |
| Issue Title | Unable to connect to office Wi-Fi |
| Issue Category | Network |
| Issue Description | Laptop cannot connect to the office Wi-Fi after restarting. Other employees can connect normally. |
| Business Impact | Work completely blocked |

Expected result:

- A new ticket is stored.
- AI analysis completes.
- Priority is High.
- Escalation is required.
- Ticket status becomes Escalated.
- Network Support is recommended and assigned.
- Test email notifications are generated.

### Test 4: Reports and Analytics

Execute the reporting workflow manually.

Expected result:

- Stored tickets are retrieved.
- Ticket statistics are calculated.
- A management report is generated.
- The report is delivered to the configured test mailbox.

### Test 5: Data Quality Audit

Execute the audit workflow manually.

Expected result:

- Ticket records are checked.
- Errors and warnings are reported where applicable.
- Existing ticket records are not modified.

### Test 6: Incident Monitoring

Execute the monitoring workflow manually.

Expected result:

- Duplicate ticket conditions are evaluated.
- Recent network-related tickets are checked.
- Potential outage conditions are evaluated.
- Alerts are generated only when applicable.

The original monitoring configuration uses a 30-minute window
and a threshold of three affected employees.

### Test 7: Centralized Error Handling

Use the dedicated Error Handler Integration Test workflow
to generate a controlled failure.

Expected result:

- The error handler executes.
- A sanitized error record is stored.
- An administrator test email is generated.

Do not leave deliberately failing test workflows published.

## 15. Docker Container Management

### Start the Existing Container

```powershell

docker start ai-it-helpdesk-n8n

```

### Stop the Container

```powershell

docker stop ai-it-helpdesk-n8n

```

### View Container Logs

```powershell

docker logs --tail 50 ai-it-helpdesk-n8n

```

### Verify n8n Version

```powershell

docker exec ai-it-helpdesk-n8n n8n --version

```

Stopping and starting the existing container preserves the
configured persistent volume.

Do not delete the Docker volume unless its contents are no
longer required and an appropriate backup exists.

## 16. Troubleshooting

| Problem | Recommended Check |
|---|---|
| n8n unavailable | Docker status and port mapping |
| Data Table error | Table references, fields, and column mappings |
| Gemini error | API credentials, model availability, and quotas |
| Email failure | SMTP settings, account permissions, and spam filtering |
| Workflow validation error | Node parameters and required input fields |
| Error handler not triggered | Error workflow association and execution mode |
| No knowledge base results | Article records and active status |
| Unexpected ticket statistics | Stored dataset and workflow input |

## 17. Security Recommendations

- Use synthetic data during testing.
- Do not expose the local n8n instance to the public internet.
- Never commit passwords, API keys, or personal data.
- Keep original unsanitized exports outside the public repository.
- Review execution history storage and retention.
- Validate AI-generated recommendations before sensitive actions.
- Keep human oversight for escalation and ticket resolution.
- Configure access control before any organizational deployment.

## 18. Backup and Recovery

Workflow JSON exports preserve workflow definitions but do not
constitute a complete application backup.

A complete recovery strategy must also account for:

- Persistent n8n database data.
- Data Table records.
- Credential encryption configuration.
- Application settings.
- Workflow activation and publication state.

Store backups securely outside public repositories.

Validate restoration separately before relying on them.

## 19. Installation Completion Checklist

- [ ] Docker is running.
- [ ] n8n is accessible locally.
- [ ] Four Data Tables are created.
- [ ] Nine workflows are imported.
- [ ] Twelve Data Table references are reconnected.
- [ ] Gemini credentials are configured.
- [ ] Seven SMTP nodes are configured.
- [ ] Seven knowledge base articles are available.
- [ ] Five error workflow associations are restored.
- [ ] Controlled functional tests are completed.
- [ ] Sensitive information is excluded from public files.

## 20. Deployment Status

The original implementation was functionally tested in its local
Docker environment.

The sanitized repository exports have passed structural and
security-related checks but have not yet been independently
runtime-tested in a fresh n8n environment.

This guide is intended for local development and demonstration,
not production deployment.
