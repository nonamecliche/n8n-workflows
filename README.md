# n8n workflows

Five n8n workflows I built. Exported as JSON so they can be imported into any n8n instance.

All keys, emails, phone numbers and client details are stripped. Every file imports inactive. Before running one, add your own credentials in n8n and replace the placeholders (`YOUR_API_KEY`, `you@example.com`, `YOUR_NOTION_DATABASE_ID`, `REPLACE_ME`).

| File | What it does | Nodes |
| --- | --- | --- |
| `workflows/stock-briefing.json` | Pulls macro and index news from NewsData.io, Alpha Vantage and Marketaux plus recent market emails, removes duplicates, keeps the last 18 hours, has Gemini write a short pre-market brief, and emails it. Runs weekday mornings and evenings. | 11 |
| `workflows/crypto-briefing.json` | Pulls ETH, XRP and UNI prices from Finnhub and crypto news from three sources, removes duplicates, has Gemini write a daily briefing, and emails it. | 12 |
| `workflows/canvas-advisor.json` | A Gemini agent with Canvas LMS API tools (courses and grades, planner deadlines, assignments, modules, recent feedback). Emails a daily school summary: grades, deadlines, new feedback and a breakdown of the top priority assignment. | 10 |
| `workflows/realtor-lead-triage.json` | One webhook takes leads from web forms, Meta DMs and a voice agent. Gemini extracts the details, code rules sort hot leads from general inquiries and spam, and everything is logged to a Notion CRM with SMS alerts through Twilio. Built for a real estate client. | 20 |
| `workflows/realtor-seo-aeo-engine.json` | Daily check of a client site: reads the sitemap, checks each page for schema markup, compares against competitor search snippets, and has Gemini draft an FAQ answer for the biggest gap. | 10 |

## Import
In n8n: Workflows, then Import from File, pick a JSON.

## Notes
- API keys belong in n8n credentials, not in the URL. These exports use a `YOUR_API_KEY` placeholder where a key goes.
- The lead triage workflow has SMS and Gmail trigger nodes that need a registered Twilio sender and your own accounts before they do anything.
