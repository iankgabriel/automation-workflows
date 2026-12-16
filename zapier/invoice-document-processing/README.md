# Invoice/Document Processing & Validation

**Platform:** Zapier  
**Tools:** Webhooks by Zapier, Google Sheets, Code by Zapier, Paths, Slack

Checks each invoice against a Google Sheets record and routes it as approved, mismatched, or missing, using simple logic with no AI involved.

**Result:** No AI needed here. A lookup and a comparison handle the whole job

## Before

- Someone compared every invoice to its PO by hand
- Mismatches were only caught if someone happened to notice
- There was no record of what got approved or when

## After

- Every invoice is checked against the sheet as soon as it arrives
- Mismatches are flagged in Slack right away
- Approved invoices are logged to a sheet and confirmed in Slack

## How I built it

A Google Sheets lookup finds the PO, then a short Code by Zapier step does the comparison and returns one status. If the PO has no expected amount, the status is missing. If the amounts differ by more than one cent, it's a discrepancy. Otherwise it's valid. Each Path only has to check that single status, so the rules live in one place instead of being repeated in every branch. Valid invoices are added to an approved sheet and confirmed in Slack, and mismatches and missing POs each get their own Slack alert.

## Screenshots

![Invoice/Document Processing & Validation](screenshots/workflow.png)

## Files

Zapier doesn't export Zaps as a reusable file, so this build is documented with screenshots.

---

Built by Ian Kennedy Gabriel, IKG Digital. See the full portfolio at [ikgdigital.com](https://www.ikgdigital.com).
