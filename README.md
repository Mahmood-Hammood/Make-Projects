# Make.com Automation Projects

A collection of practical business automation scenarios built with Make.com. These workflows form a connected lead-management system, from initial inquiry to daily follow-up.

## 1. Lead Capture & Qualification

Captures inquiries from Google Forms, extracts website URLs, checks for existing contacts by email, and creates or updates the corresponding Google Sheets row. Qualified leads trigger an internal Gmail notification based on their budget.

**Tools:** Google Forms, Google Sheets, Gmail, Text Parser, Router, Aggregators and Filters.

![Lead Capture & Qualification](Lead%20Capture%20%26%20Qualification.png)

## 2. Daily Lead Follow-up Reminder

Reads the shared lead database, filters inquiries from the current day that have not been contacted, and aggregates their details into one Slack report. Empty reports are suppressed.

**Tools:** Google Sheets, Slack, Make Tools, Text Aggregator and Filters.

![Daily Lead Follow-up Reminder](Daily%20Lead%20Follow-up%20Reminder.png)

## 3. Webhook Lead Intake & CRM Integration

Receives lead submissions from Jotform through a custom webhook, parses the raw JSON payload, and validates the phone number using the Veriphone REST API. A filter allows only leads with valid phone numbers to reach HubSpot CRM, where the workflow is configured to create a contact with the mapped first name, last name, email and phone number.

**Tools:** Jotform, Make.com Webhooks, JSON Parser, HTTP Requests (GET/POST), Veriphone Phone Validation API, HubSpot CRM API, API key authentication and Filters.

**Workflow:** Jotform → Custom Webhook → Parse JSON → Validate Phone → Filter → Create HubSpot Contact.

![Webhook Lead Intake & CRM Integration](Webhook%20Lead%20Intake%20%26%20HTTP%20API%20Integration.png)

## Skills demonstrated

- Workflow design, data mapping and transformation
- Conditional routing, deduplication and filtering
- API integrations and automated notifications
- Execution-log debugging and sample-data testing

