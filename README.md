# Expense Management

n8n workflow export for a Telegram-based expense management assistant.

## Workflow

- `Expense Management OutDate (1).json` - Telegram-triggered workflow that parses expense messages with an AI model, stores structured entries in Google Sheets, aggregates recent spending, and sends summaries back through Telegram.

## Stack

- n8n
- Telegram nodes
- OpenAI nodes
- Google Sheets nodes
- JavaScript code nodes

## Import

1. Open n8n.
2. Import `Expense Management OutDate (1).json`.
3. Reconnect Telegram, OpenAI, and Google Sheets credentials.
4. Replace placeholder Google Sheet IDs and sheet names with your own expense sheet.
5. Test with a private Telegram chat before activating the workflow.

## Privacy Notes

The exported workflow in this repository is sanitized for public GitHub use. Credential references, webhook IDs, Google Sheet URLs, and private sheet identifiers were removed or replaced with placeholders.
