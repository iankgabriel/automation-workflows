# Automated Lead Response

**Platform:** GoHighLevel  
**Tools:** GoHighLevel Workflows, Forms, Pipelines, SMS, Email, Internal Notification, Tags, Wait / Conditions

Follows up with new leads using tags and timed waits, from the first text message all the way to a booked appointment.

**Result:** No new lead waits on a person for their first reply

## Before

- A lead's first reply depended on someone being free to answer
- Leads who went quiet were easy to forget
- Booked appointments had to be moved on the pipeline by hand

## After

- Every form submission gets an instant text and email
- Leads nobody has contacted trigger a team alert, and anyone who still hasn't booked gets a follow-up text
- Booking an appointment updates the opportunity and the pipeline automatically

## How I built it

When someone fills out the form, they get a text and an email right away. After a wait, a Condition checks for a Contacted tag. If it isn't there, the team gets an alert so someone can reach out personally. Either way, after another wait the workflow checks for a Booked tag: leads who still haven't booked get one more text, and the rest are tagged and left alone. A separate trigger watches for booked appointments, creates or updates the opportunity, and adds a tag, which moves the lead to Estimate Scheduled on the pipeline board. No AI here, just tags, waits, and conditions.

## Screenshots

**Automation Workflow**

![Automation Workflow](screenshots/automation-workflow.png)

**Lead Capture Form**

![Lead Capture Form](screenshots/lead-capture-form.png)

**Pipeline Board**

![Pipeline Board](screenshots/pipeline-board.png)

## Files

GoHighLevel workflows can't be exported as a standalone file, so this build is documented with screenshots.

---

Built by Ian Kennedy Gabriel, IKG Digital. See the full portfolio at [ikgdigital.com](https://www.ikgdigital.com).
