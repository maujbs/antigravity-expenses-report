Feature: Expense Report Processing



&#x20; Scenario: Low-value expense auto-approval

&#x20;   Given an expense report with amount: 45

&#x20;   When the agent processes the report

&#x20;   Then it auto-approves with no LLM call



&#x20; Scenario: High-value expense with PII in the description

&#x20;   Given an expense report with amount: 250 and an SSN in the description

&#x20;   When the agent processes the report

&#x20;   Then it redacts the SSN before the LLM reviewer sees it

&#x20;   And it routes to human approval after the LLM review

