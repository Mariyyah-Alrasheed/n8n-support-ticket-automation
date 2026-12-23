# Support Ticket Automation (n8n)

An n8n workflow that automates support ticket intake: it receives a new ticket, alerts the support team by email, logs the ticket in an Excel sheet, and confirms receipt to the sender with a ticket ID.

I built this workflow as a hands-on example for the Agentic AI bootcamp I delivered with atomcamp Arabia, to show how a manual support process can be automated without code.

![The workflow in n8n](n8n-workflow.png)

```mermaid
flowchart LR
    A[New ticket<br/>Webhook POST] --> B[Prepare ticket data<br/>ID, priority, timestamp]
    B --> C[Email alert<br/>to support team]
    C --> D[Log ticket<br/>in Excel]
    D --> E[Confirm to sender<br/>with ticket ID]
```

## How it works

| Step | Node | What it does |
|---|---|---|
| 1 | Webhook | Receives the ticket as a `POST` request on `/support-ticket` (from a web form, another app, or any HTTP client). |
| 2 | Edit Fields (Set) | Cleans the input and adds a ticket ID (`TCK-yyyyMMddHHmmss`), a normalized priority and a timestamp. |
| 3 | Send Email | Sends an HTML alert to the support team, with the priority in the subject line. |
| 4 | Microsoft Excel 365 | Appends the ticket as a new row in an Excel worksheet, so the team has a running log. |
| 5 | Respond to Webhook | Returns `{ "status": "received", "ticketId": "..." }` to the sender. |

## Try it

1. In n8n, go to **Workflows → Import from File** and choose `support-ticket-automation.json`.
2. Add your credentials:
   - **Send Email** node: an SMTP account, and set the `From` / `To` addresses.
   - **Microsoft Excel 365** node: a Microsoft account, then pick a workbook and worksheet whose first row has these headers:
     `ticketId, createdAt, name, email, subject, priority, description`
3. Click **Test workflow** and send a request to the test URL:

```bash
curl -X POST "https://<your-n8n>/webhook-test/support-ticket" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Sara Ahmed",
        "email": "sara@example.com",
        "subject": "Cannot log in to the portal",
        "priority": "High",
        "description": "I get an error message after entering my password."
      }'
```

Response:

```json
{ "status": "received", "ticketId": "TCK-20261223154500" }
```

## Ideas to extend it

- Route **high** priority tickets to a separate channel (Slack / Teams) with an **If** node.
- Add an AI step (OpenAI or Gemini node) to classify the ticket category and suggest a first reply.
- Send an automatic acknowledgement email to the customer.
