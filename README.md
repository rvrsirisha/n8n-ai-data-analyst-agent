# AI Data Analyst Agent (n8n)

A chat-based AI agent that reads data from Google Sheets, analyzes it on request, and emails the findings as a formatted HTML report. Built in [n8n](https://n8n.io) with OpenAI, Google Sheets and Gmail.

![Workflow architecture]<img width="801" height="357" alt="Screenshot 2026-12-29 224149" src="https://github.com/user-attachments/assets/d829456d-3e03-428c-af5a-704fc265fb4b" />


## Features

- Ask questions about spreadsheet data in plain English
- Reads the latest rows from Google Sheets before answering
- Keeps short-term conversation context for follow-up questions
- Emails summaries and reports through Gmail on request, formatted in HTML

## How it works

| Node | Role |
|---|---|
| When chat message received | Starts the workflow from a chat message |
| AI Agent | Interprets the request and decides which tool to use |
| OpenAI Chat Model | Language model behind the agent (`gpt-5.4-mini`) |
| Simple Memory | Keeps a window of recent conversation (length 10) |
| getData (Google Sheets) | Tool that reads data from Google Sheets |
| Send a message (Gmail) | Tool that sends the HTML report |

Flow: **Chat message → AI Agent → read sheet → analyze → reply in chat → email report (if asked)**

## Sample output

A city-wise report of unique customers and total revenue, generated and emailed by the agent:

![Emailed report]<img width="826" height="645" alt="Screenshot 2026-12-29 224254" src="https://github.com/user-attachments/assets/a942b6ce-aada-40cd-834c-8abc28971f7b" />


## Example prompts

- "Show unique customers and total revenue by city, and email it to me."
- "Which city has the highest revenue?"
- "Summarize the key insights from the sheet."

## Setup

1. In n8n, create a new workflow and import `workflow/ai-data-analyst-agent.json`.
2. Add your own credentials for OpenAI, Google Sheets (OAuth2) and Gmail (OAuth2).
3. In the `getData` node, replace `YOUR_GOOGLE_SHEET_URL` and select your sheet.
4. In the Gmail node, set the recipient. The agent writes the subject and body.
5. Check that the AI Agent's system message matches [`prompts/system-prompt.md`](prompts/system-prompt.md).
6. Open the chat panel in n8n and ask a question.

## Project structure

```
├── README.md
├── images/       # Workflow and report screenshots
├── prompts/      # Agent system message
└── workflow/     # Exported n8n workflow (JSON)
```

## Limitations

- Calculations are done by the language model, so totals should be verified before business use.
- Conversation memory is short-term only.
- The email recipient is fixed in the Gmail node.

## Possible improvements

- Compute aggregations in a code or database step for reliable numbers
- Add scheduled reports
- Add charts to the emailed report

## Author

**R V R Sirisha** · [LinkedIn](https://www.linkedin.com/in/sirisha-r-v-r-451958248) · [GitHub](https://github.com/rvrsirisha)
