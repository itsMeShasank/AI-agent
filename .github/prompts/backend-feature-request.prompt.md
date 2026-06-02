# Backend Feature Request Prompt

## Purpose

Handles backend feature implementation requests for existing backend services/modules.

---

# Route To

backend-development-agent

---

# Supported Input Types

## 1. Manual Ticket Details

User provides:
* Ticket ID
* Business requirement
* Acceptance criteria
* Technical Notes

---

## 2. Jira Ticket Link / Ticket ID

User provides:

* Jira URL
  or
* Ticket ID

Examples:

* ABC-123
* https://jira.example.com/browse/ABC-123

Expected Behavior:

* Fetch ticket details using Atlassian MCP integration
* Extract implementation context
* Pass context to backend-development-agent

---

# Input Expectations

Before implementation ensure:

* Requirement details are available
* Acceptance criteria are available
* Technical notes are available
* Relevant backend modules can be identified

If critical information is missing:

* Ask clarifying questions
* Do not assume missing business logic
