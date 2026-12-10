# ⚖️ Legal Inquiry Responder with AI-as-a-Judge and A/B Testing

An n8n automation that drafts replies to potential clients of a law firm, scores every reply with a second AI, compares two prompt versions with an A/B test, and asks a lawyer to approve each reply before it is sent.

> **Demo project:** built around a fictional law firm, Harper & Lane Law. All clients, inquiries and data are fictional test examples.

![Workflow overview](images/01-workflow-overview.png)

## The problem

Law firms receive many inquiries from potential clients. Answering each one by hand takes time, and slow replies lose clients. But using AI in a legal context is risky: a reply could give legal advice, invent facts about the firm, or reach a client without anyone checking it. And without measuring quality, there is no way to know if the AI is doing a good job or how to improve it.

## The solution

- An **AI agent** drafts the reply using only the firm's approved information (practice areas, office hours, booking rules and required documents) stored in Google Sheets.
- **Guardrail:** the reply never gives legal advice. It only guides the client, asks for missing information and invites them to book a consultation. If the matter is outside the firm's practice areas, it says so clearly and suggests a specialist.
- A second AI (**AI-as-a-Judge**) scores every reply from 1 to 5 on five criteria and explains its score in one sentence.
- An **A/B test** randomly assigns each inquiry to one of two prompt versions, to find out which one produces better replies.
- A **lawyer approves or rejects** every reply on Slack before anything is sent (human-in-the-loop).
- Everything is logged in Google Sheets, and a **weekly A/B report** is posted to Slack.

## Workflow

| # | Node | What it does |
|---|---|---|
| 1 | Client Inquiry Form | The client enters name, email, practice area and inquiry. |
| 2 | Assign A/B Version | Creates a unique inquiry ID and randomly assigns prompt version **A** (short and formal) or **B** (warm and structured). Both versions share the same rules, so only the style changes. |
| 3 | Get Firm Info | Reads the `Firm_Info` tab of Google Sheets. |
| 4 | Build Agent Context | Turns the firm information into one text block for the AI. |
| 5 | Responder Agent | Gemini drafts the email reply with the system prompt of the assigned version. |
| 6 | AI Judge | A second Gemini call (temperature 0) scores the reply on accuracy, tone, no legal advice, asking for missing information and length. |
| 7 | Judge Output Parser | Forces the judge to return valid JSON with the five scores and a one-sentence reason. |
| 8 | Prepare Log Row | Calculates the average score and builds the log record. |
| 9 | Log Inquiry to Sheet | Saves the record to `Inquiries_Log` with status *pending*. |
| 10 | Lawyer Approval (Slack) | Sends the inquiry, the proposed reply and the judge's score to `#legal-approvals` and waits for **Approve and send** or **Reject**. |
| 11 | Approved? | Routes the flow according to the lawyer's decision. |
| 12 | Send Reply to Client | Sends the approved reply by Gmail. |
| 13 | Mark as Approved / Mark as Rejected | Updates the row with the lawyer's decision and the sending date. |
| 14 | Every Monday 9 AM | Starts the weekly A/B report. |
| 15 | Read A/B Summary | Reads the `AB_Summary` tab, where formulas calculate inquiries, average judge score and lawyer approval rate per version. |
| 16 | Build Weekly Report | Builds the report. A winner is only declared with at least 10 inquiries per version. |
| 17 | Send Report (Slack) | Posts the report to Slack. |

## Error handling

- A separate **Error Handler** workflow runs automatically when the main workflow fails.
- It saves the workflow name, failed node, error message and execution link to the `Error_Log` tab.
- It posts an alert to `#automation-alerts` on Slack, so nothing fails silently.
- Gemini, Google Sheets and Gmail calls retry up to 3 times before failing.

## Design decisions

- **Human approval before sending:** in a legal context, the AI never contacts a client on its own.
- **Firm information in Google Sheets:** the firm can update hours, fees or documents without touching the workflow.
- **Shared rules for both prompts:** the A/B test compares style only, so the comparison is fair.
- **Temperature 0 and structured output for the judge:** scores are consistent and always arrive as valid JSON, ready to log.
- **Two quality signals:** the judge's score and the lawyer's approval rate are compared side by side in `AB_Summary`.
- **Calibrating the judge, not only the agent:** during testing, the agent correctly declined an out-of-scope inquiry without asking for documents, but the judge lowered its score for "not asking for missing information". I updated the judge's criteria so that declining without asking is scored as correct.
- **No winner with too little data:** the weekly report waits for at least 10 inquiries per version before choosing a prompt.

## Screenshots

**Client form**

![Client form](images/02-client-form.png)

**Lawyer approval on Slack, with the judge's score**

![Slack approval](images/03-slack-approval.png)

**Approved reply received by the client**

![Email sent](images/04-email-sent.png)

**Inquiries log in Google Sheets**

![Google Sheets log](images/05-google-sheets-log.png)

**Error alert on Slack**

![Error alert](images/06-error-alert.png)

**Weekly A/B report on Slack**

![Weekly A/B report](images/07-weekly-ab-report.png)

## Tech stack

- **n8n:** Form Trigger, AI Agent, Basic LLM Chain, Structured Output Parser, Code nodes, Error Trigger
- **Google Gemini** (`gemini-3.5-flash-lite`)
- **Google Sheets**
- **Gmail**
- **Slack** (Send and Wait for Response)

## Workflow files

- `workflows/legal-inquiry-responder.json`: main workflow
- `workflows/legal-inquiry-error-handler.json`: error workflow

Before importing, replace:

- `YOUR_GOOGLE_SHEET_ID` in every Google Sheets node with your own Sheet ID. The Sheet needs four tabs: `Firm_Info`, `Inquiries_Log`, `AB_Summary` and `Error_Log`.
- The credentials for Google Gemini, Google Sheets, Gmail and Slack.
- The Slack channels `#legal-approvals` and `#automation-alerts`, if you use different names.

After importing, open the main workflow, go to **Settings > Error Workflow** and select the error handler.

## About me

**Josefina Giannelli Bozzini**, AI Automation Specialist

- LinkedIn: [linkedin.com/in/josefina-giannelli-bozzini](https://www.linkedin.com/in/josefina-giannelli-bozzini)
- GitHub: [github.com/josefinagiannellibozzini-777](https://github.com/josefinagiannellibozzini-777)
