# MAGUGA CREATIVO — Agent enquiry protocol (preview)

Version: 0.2

This document describes how an external assistant or agent can prepare an enquiry for MAGUGA CREATIVO.

## Supported enquiry types
- `logo-design`
- `visual-identity`
- `brand-refresh`

## Suggested enquiry payload
```json
{
  "protocol": "maguga-enquiry/0.2",
  "intent": "request_project_review",
  "service": "visual-identity",
  "language": "es",
  "client": {
    "name": "",
    "business": "",
    "industry": "",
    "website": ""
  },
  "project": {
    "background": "",
    "goals": [],
    "target_audience": "",
    "deliverables_requested": [],
    "deadline": "",
    "budget_range": ""
  },
  "contact": {
    "email": ""
  }
}
```

## Current operating status
This is a human-reviewed enquiry format, not a live agent API. An external agent may use the schema to prepare a message to `magugacreativo@gmail.com`. MAGUGA does not currently expose an automated A2A/MCP endpoint, instant quotation, booking, or autonomous acceptance.

## Approval
All scope, pricing, schedules, and project acceptance require explicit human review and approval.
