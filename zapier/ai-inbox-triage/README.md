# AI Inbox Triage & Routing

**Platform:** Zapier  
**Tools:** Webhooks by Zapier, Groq, Paths, Slack

Labels each incoming message as Sales, Support, or Spam, then uses Paths to draft a reply and post it to Slack. Spam skips the reply step entirely.

**Result:** Same cost split as the other versions, built with Zapier's Paths

## Before

- Every message had to be opened before anyone knew if it mattered
- Sales inquiries sat in the same pile as promotional spam
- There was no way to see how much of the AI budget went to messages that didn't need a reply

## After

- Paths send each message down the right branch based on its label
- Only Sales and Support messages get a drafted reply
- Spam is logged without any AI cost

## How I built it

The first Groq step has one job: read the sender, subject, and message, and reply with a single word, Sales, Support, or Spam. Its output is capped at 60 tokens, so the label stays clean enough for Paths to match without any cleanup. Sales and Support each get their own Groq step that drafts a reply, and Spam goes straight to a short Slack note with no AI call at all. Every message ends up in one Slack channel, so the team sees the label and the draft side by side in one place.

## Screenshots

![AI Inbox Triage & Routing](screenshots/workflow.png)

## Files

Zapier doesn't export Zaps as a reusable file, so this build is documented with screenshots.

---

Built by Ian Kennedy Gabriel, IKG Digital. See the full portfolio at [ikgdigital.com](https://www.ikgdigital.com).
