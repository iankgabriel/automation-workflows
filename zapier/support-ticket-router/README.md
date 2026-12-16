# Multi-Path Support Ticket Router

**Platform:** Zapier  
**Tools:** Filter, Code by Zapier, Paths, Webhooks by Zapier, Slack, Google Sheets

Filters out unsubscribe requests, scores each remaining ticket for urgency and topic, posts High and Medium tickets to Slack, and logs Low ones to a Google Sheet.

**Result:** Keyword rules handle all the sorting, with no AI model involved

## Before

- Every ticket was treated the same, urgent or not
- Unsubscribe requests and other noise still took up space in the queue
- Sorting by topic meant reading every ticket first

## After

- A Filter step removes unsubscribe requests before anything else runs
- A short JavaScript step sets a priority (High, Medium, or Low) and a category (Billing, Technical, or General)
- High and Medium tickets are posted to Slack with their priority and category, and Low ones are logged to a sheet

## How I built it

I built this one to show that good routing doesn't always need AI. A Code by Zapier step checks each ticket against two keyword lists, one for urgency and one for topic, and uses the matches to set a priority and a category. Urgent words like refund or not working make a ticket High, softer ones like question or help make it Medium, and everything else is Low. Before that, a Filter step drops unsubscribe requests. It's the least AI-heavy project here, and I included it on purpose, because knowing when plain logic is enough is part of the job. It's faster, it costs nothing to run, and it's easy to explain.

## Screenshots

![Multi-Path Support Ticket Router](screenshots/workflow.png)

## Files

Zapier doesn't export Zaps as a reusable file, so this build is documented with screenshots.

---

Built by Ian Kennedy Gabriel, IKG Digital. See the full portfolio at [ikgdigital.com](https://www.ikgdigital.com).
