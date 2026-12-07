# Smart Incident Response Agent

This is AI-based incident response workflow.

It analyses reported incidents, identifies the responsible team, checks previous incidents when relevant and suggests what action to take.

## Git Repo
- https://github.com/keshavsinghal21/NAGP-N8N-Workflow

## Tools Used

- n8n: To build and run the workflow.
- Google Gemini: Chat Model to analyse incidents and suggest actions.
- Google Sheets: Mock data to store team details and previous incident records.

## Google Sheets

The workflow uses a Google Sheet named 'ShopNow Support Data' with two tabs:

- Team Directory: Stores team names, responsibilities, on-call contacts, and escalation channels.
- Incident History: Stores previous incident IDs, symptoms, responsible teams, root causes, and resolutions.

## Workflow Nodes

| Node | Purpose |
|---|---|
| Manual Trigger | Starts the workflow manually. |
| Prepare | Provides the incident details for testing. |
| Code in JavaScript | Removes sensitive information such as emails, phone numbers, and long numbers. |
| Context Enrichment | Calculates incident severity and urgency using the input details. |
| Incident Routing Agent | Uses Gemini and Google Sheets tools to identify the responsible team and check relevant incident history. |
| Google Gemini Chat Model | Provides the AI model for the agents. |
| Team Directory Lookup | Allows the agent to search team information. |
| Incident History Lookup | Allows the agent to search previous incidents when relevant. |
| Team Directory Validation Data | Gets team records for output checking. |
| Incident History Validation Data | Gets incident records for output checking. |
| Output Validation | Checks the team, contact, escalation channel, severity, and historical incident ID. |
| Prepare Retry 1 / Retry Agent 1 | Prepares feedback and asks the agent to correct an invalid response. |
| Retry 1 Validation | Checks the first retry response. |
| Prepare Retry 2 / Retry Agent 2 | Gives the agent one final chance to correct the response. |
| Output Validation1 | Checks the second retry response. |
| Decision Validation | Checks whether the first action and customer message match the incident severity and urgency. |
| Manual Routing Fallback | Handles incidents when validation still fails. |
| Final Incident Report | Creates the final readable incident report. |
| Manual Review Report | Creates a report for incidents that need human review. |

## Workflow Execution

The workflow follows these steps:

1. Incident details are provided through the Prepare node.
2. Sensitive information is removed.
3. Severity and urgency are calculated.
4. The AI agent identifies the responsible team using the Team Directory.
5. It checks Incident History when a previous incident may be relevant.
6. The AI response is validated.
7. If validation fails, the agent gets up to two retry attempts.
8. If validation still fails, the incident goes to manual review.
9. If all validations pass, the Final Incident Report is generated.

## How to Test

1. Open the workflow in n8n.
2. Open the Prepare node and enter the incident details.
3. Click Execute.
4. Check the Final Incident Report output.
5. Verify the assigned team, severity, urgency, historical incident details, first action, and customer message.

The workflow can be tested with payment incidents, product search issues, and other incident scenarios.