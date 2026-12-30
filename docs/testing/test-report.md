# Software Testing and Quality Assurance Report

## 1. Project Information

| Field | Details |
|---|---|
| Project | AI-Powered IT Helpdesk Automation |
| Developed By | Rakshana L |
| Testing Completion Date | 30 December 2026 |
| Environment | Local Docker Environment |
| Automation Platform | n8n 3.7.6 |
| AI Model | gemini-3.5-flash-lite |
| Test Data | Synthetic Employee Complaints |
| Testing Approach | Manual, Functional, Integration, and Validation Testing |

## 2. Testing Objectives

The testing process was conducted to evaluate:

- Correct ticket creation and persistence.
- Employee input validation.
- AI response processing and validation.
- Knowledge base integration.
- Priority enforcement.
- Support team routing.
- Escalation logic.
- Email notification delivery.
- Incident detection.
- Error handler integration.
- Management reporting.
- Data quality auditing.
- Empty dataset handling.
- Repository export integrity.

## 3. Testing Environment

The application was tested in a locally hosted n8n instance
running inside Docker Desktop on Windows.

The application was accessible through:

```text

http://localhost:5678

```

The container port was restricted to:

```text

127.0.0.1:5678

```

Google Gemini was used for complaint analysis and Gmail SMTP
was used for test email delivery.

Testing was performed using synthetic development records.

## 4. Testing Methodology

### Functional Testing

Individual workflow features were executed to verify their
expected inputs, outputs, and business logic.

### Integration Testing

Interactions between multiple components were evaluated,
including:

- Form submission and Data Tables.
- Knowledge base retrieval and AI analysis.
- AI response validation and ticket routing.
- Ticket routing and email notifications.
- Workflow failures and centralized error handling.

### Negative Testing

Invalid input and malformed AI response scenarios were used
to evaluate validation behavior.

### Edge Case Testing

Empty datasets, incomplete ticket records, duplicate
complaints, and repeated outage alerts were evaluated.

### Regression Testing

Previously tested functionality was executed again after
workflow modifications to verify continued operation.

## 5. Functional Test Cases

The following test cases summarize the observed development
and final QA results.

### Ticket Submission and Processing

| Test ID | Test Scenario | Expected Result | Observed Status |
|---|---|---|---|
| TS-01 | Valid form submission | Ticket request accepted | Pass |
| TS-02 | Oversized employee name | Validation rejects input | Pass |
| TS-03 | Ticket ID generation | Ticket ID is generated | Pass |
| TS-04 | Ticket persistence | Record stored in Data Table | Pass |
| TS-05 | Knowledge base retrieval | Reference articles retrieved | Pass |
| TS-06 | Gemini complaint analysis | Structured analysis generated | Pass |
| TS-07 | High-impact ticket | High priority enforced | Pass |
| TS-08 | Normal support request | Ticket assigned to support team | Pass |
| TS-09 | High-priority support request | Ticket escalated | Pass |
| TS-10 | Database update | AI results and routing stored | Pass |

### AI Response Validation

| Test ID | Test Scenario | Expected Result | Observed Status |
|---|---|---|---|
| AI-01 | Valid structured response | Response accepted | Pass |
| AI-02 | Invalid JSON | Response rejected | Pass |
| AI-03 | Null response | Response rejected | Pass |
| AI-04 | Array instead of object | Response rejected | Pass |
| AI-05 | Missing summary | Response rejected | Pass |
| AI-06 | Invalid priority | Response rejected | Pass |
| AI-07 | Invalid Boolean value | Response rejected | Pass |
| AI-08 | Invalid list field | Response rejected | Pass |
| AI-09 | Low AI priority with completely blocked work | Minimum High priority enforced | Pass |

The validation scenarios were evaluated using controlled
response fixtures.

These tests evaluate response structure and business rules.
They do not establish AI classification accuracy.

### Email Notifications

| Test ID | Test Scenario | Expected Result | Observed Status |
|---|---|---|---|
| EM-01 | SMTP email test | Email delivered | Pass |
| EM-02 | Employee acknowledgement | Acknowledgement delivered | Pass |
| EM-03 | Support team assignment | Assignment notification delivered | Pass |
| EM-04 | High-priority escalation | Escalation email delivered | Pass with observation |
| EM-05 | Management report | HTML report delivered | Pass |
| EM-06 | Administrator error notification | Error alert delivered | Pass |

Observation:

The final QA escalation email was delivered to the spam folder.
The acknowledgement and support team notification were
visible in the inbox.

Successful SMTP execution does not guarantee inbox placement.

### Incident Monitoring

| Test ID | Test Scenario | Expected Result | Observed Status |
|---|---|---|---|
| IM-01 | Duplicate ticket fixture | Duplicate detected | Pass |
| IM-02 | Multiple related network complaints | Potential outage detected | Pass |
| IM-03 | Existing recent outage alert | Repeated alert suppressed | Pass |
| IM-04 | Empty ticket dataset | Zero tickets checked | Pass |
| IM-05 | Normal dataset below outage threshold | No outage detected | Pass |

### Reports and Analytics

| Test ID | Test Scenario | Expected Result | Observed Status |
|---|---|---|---|
| RA-01 | Stored ticket retrieval | Ticket records returned | Pass |
| RA-02 | Ticket statistics calculation | Summary generated | Pass |
| RA-03 | AI completion rate | Percentage calculated | Pass |
| RA-04 | Empty dataset | Zero-safe statistics generated | Pass |
| RA-05 | HTML report generation | Management email content generated | Pass |

### Data Quality Audit

| Test ID | Test Scenario | Expected Result | Observed Status |
|---|---|---|---|
| DQ-01 | Existing ticket audit | Records evaluated | Pass |
| DQ-02 | Incomplete AI analysis | Warning generated | Pass |
| DQ-03 | Inconsistent escalation status | Error generated | Pass |
| DQ-04 | Empty dataset | Zero findings returned | Pass |
| DQ-05 | Read-only validation | Ticket records not modified | Pass |

### Centralized Error Handling

| Test ID | Test Scenario | Expected Result | Observed Status |
|---|---|---|---|
| EH-01 | Simulated workflow failure | Failure captured | Pass |
| EH-02 | Error classification | Error type identified | Pass |
| EH-03 | Error log persistence | Error record stored | Pass |
| EH-04 | Administrator notification | Error email delivered | Pass |
| EH-05 | Automatic error workflow integration | Handler executes after controlled failure | Pass |

## 6. Final End-to-End QA Test

### Test Case: Network Connectivity Failure

On 30 December 2026, a synthetic employee complaint was
submitted through the IT helpdesk support form.

| Field | Value |
|---|---|
| Ticket ID | IT-86 |
| Employee | Final QA Employee |
| Department | Operations |
| Issue Category | Network |
| Issue Title | Unable to connect to office Wi-Fi |
| Business Impact | Work completely blocked |

### Complaint Description

The employee could not connect their laptop to the office
Wi-Fi despite restarting the device. Other employees were
able to connect normally.

### Expected Result

- Successful ticket creation.
- Relevant knowledge base context retrieval.
- AI complaint analysis.
- High priority classification.
- Network Support assignment.
- Escalation required.
- Persistent ticket update.
- Required email notifications.

### Actual Result

| Result Field | Observed Value |
|---|---|
| Ticket ID | IT-86 |
| Database Row ID | 11 |
| AI Analyzed | True |
| AI Category | Network |
| Priority | High |
| Assigned Team | Network Support |
| Escalation Required | True |
| Status | Escalated |
| Knowledge Base Found | True |
| Knowledge Base Article | KB-001 |
| Employee Acknowledgement | Delivered |
| Team Assignment Email | Delivered |
| Escalation Alert | Delivered to spam folder |

### Test Result

PASS with email inbox-placement observation.

The case demonstrates successful integration of the
ticket submission, database, knowledge base, AI analysis,
validation, routing, escalation, and email components.

## 7. Final Management Statistics

After the final QA ticket was stored, the management
reporting workflow was executed again.

| Metric | Observed Value |
|---|---:|
| Total tickets | 11 |
| Resolved tickets | 0 |
| Not marked resolved | 11 |
| AI-analyzed tickets | 7 |
| Tickets not AI-analyzed | 4 |
| AI analysis completion rate | 63.64% |
| Escalation required | 4 |

### Status Breakdown

| Status | Count |
|---|---:|
| Open | 6 |
| Escalated | 3 |
| Assigned | 2 |

### Priority Breakdown

| Priority | Count |
|---|---:|
| Pending | 4 |
| Low | 3 |
| High | 4 |

### Category Breakdown

| Category | Count |
|---|---:|
| Network | 4 |
| Email | 5 |
| Printer | 2 |

### Department Breakdown

| Department | Count |
|---|---:|
| Finance | 5 |
| Operations | 4 |
| Sales | 1 |
| HR | 1 |

The dataset includes earlier development and test records.

The AI analysis completion rate is calculated as:

```text

AI-analyzed tickets / Total tickets x 100



7 / 11 x 100 = 63.64%

```

This is an operational completion metric, not an AI
accuracy measurement.

## 8. Final Data Quality Audit Results

| Metric | Observed Value |
|---|---:|
| Total tickets checked | 11 |
| Tickets with findings | 5 |
| Total findings | 5 |
| Errors | 1 |
| Warnings | 4 |
| Audit mode | Read-only |

### Identified Findings

| Ticket ID | Severity | Finding |
|---|---|---|
| IT-3 | Warning | AI analysis not completed |
| IT-4 | Warning | AI analysis not completed |
| IT-12 | Warning | AI analysis not completed |
| IT-14 | Warning | AI analysis not completed |
| IT-18 | Error | Escalation required but status is not Escalated |

These findings relate to earlier development records.

The records were preserved to demonstrate the data
quality audit functionality.

No additional audit finding was reported for the final
QA ticket IT-86.

The discrepancy between four escalation-required tickets
and three escalated tickets is consistent with the
identified IT-18 status inconsistency.

## 9. Final Incident Monitoring Results

| Metric | Observed Value |
|---|---|
| Total tickets | 11 |
| Tickets checked | 11 |
| Tickets skipped | 0 |
| Detection window | 30 minutes |
| Duplicates detected | False |
| Duplicate count | 0 |
| Outage threshold | 3 |
| Recent network tickets | 1 |
| Potential outage detected | False |
| Potential outage count | 0 |

The monitoring workflow correctly returned no alert
condition for the evaluated dataset.

Separate controlled fixtures were used to validate
positive duplicate and outage detection scenarios.

## 10. Error Handler Integration Test

A dedicated testing workflow was used to generate an
intentional workflow failure.

| Field | Result |
|---|---|
| Failed execution ID | 73 |
| Error handler execution ID | 74 |
| Error log row ID | 3 |
| Execution mode | Webhook |
| Test data flag | True |
| Error record stored | Yes |
| Administrator email delivered | Yes |

The intentionally failing workflow was unpublished after
the controlled integration test.

This demonstrates automatic error handler integration
under the tested configuration.

## 11. Repository Export Verification

The original nine workflow files were exported and
sanitized before public repository preparation.

| Verification | Result |
|---|---:|
| Workflow files preserved | 9 |
| Workflow nodes preserved | 51 |
| Credential references removed | 8 |
| Email nodes sanitized | 7 |
| Data Table references sanitized | 12 |
| Error workflow associations removed | 5 |
| Workflow structural checks passed | 9/9 |

Additional checks confirmed:

- Original connection structures were preserved.
- Node logic and JavaScript were preserved, except for
&#x20; intentional configuration sanitization.
- No pinned data was present.
- Exported workflows were inactive.
- Non-example email addresses were not detected.
- Selected common secret patterns were not detected.

These checks do not constitute a comprehensive security audit.

The sanitized exports have not yet been runtime-tested
in a separate fresh n8n instance.

## 12. Observations and Known Limitations

| ID | Observation | Current Status |
|---|---|---|
| OBS-01 | Escalation email reached spam folder | Email delivery verified; inbox placement not guaranteed |
| OBS-02 | Four historical tickets lack AI analysis | Preserved and detected by audit |
| OBS-03 | Historical escalation status inconsistency | Preserved and detected by audit |
| OBS-04 | No formal AI accuracy benchmark | Future evaluation |
| OBS-05 | No large-scale load testing | Not performed |
| OBS-06 | No independent fresh-instance import test | Pending |
| OBS-07 | Production authentication and authorization | Not implemented |
| OBS-08 | Full disaster recovery and restore validation | Not performed |

## 13. Future Testing Recommendations

- Comprehensive testing of every input validation rule.
- Broader AI classification benchmark with labelled tickets.
- Prompt injection resistance testing.
- Concurrent ticket submission testing.
- Load and stress testing.
- Email delivery reliability testing.
- Authentication and authorization testing.
- Fresh-instance workflow import testing.
- Database backup and recovery testing.
- Long-running incident monitoring evaluation.

## 14. Final Testing Conclusion

The original AI-Powered IT Helpdesk Automation implementation
successfully demonstrated its core functional capabilities
during local development and controlled QA testing.

The final QA ticket confirmed the integration of major
automation components, and the reporting, audit, monitoring,
and error handling workflows produced the expected results
for the evaluated scenarios.

The application is suitable for a local portfolio demonstration
and further development.

The testing results do not establish production readiness,
enterprise scalability, guaranteed email delivery, or
quantified AI classification accuracy.

## 15. Test Evidence

Test evidence was reviewed through:

- n8n workflow execution results.
- Data Table records.
- AI analysis JSON output.
- Email notification results.
- Management report output.
- Audit and incident monitoring output.
- PowerShell and Python export verification results.

Only sanitized screenshots and synthetic data should be
included in the public repository.
