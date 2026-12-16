# Missed Call Text-Back

**Platform:** GoHighLevel  
**Tools:** GoHighLevel Workflows, SMS, Pipelines, Internal Notification, Conditions, Call Details

Texts back every missed call within moments, with different wording during and after business hours, and adds the caller to the pipeline as a new opportunity.

**Result:** Missed calls get a reply, whether it's midday or midnight

## Before

- A missed call got no response at all
- People who called after hours heard nothing until the next day
- There was no record of the call until someone followed up

## After

- Every missed call gets a text back within moments
- The message changes depending on whether the office is open
- The caller is added as an opportunity automatically

## How I built it

Unlike my other two GHL builds, this one branches on the time of day instead of tags. After a missed call, the workflow waits briefly, then a Condition step checks whether the call came in during business hours. Business hours run from 9:00 AM to 5:45 PM. Each branch sends its own text, notifies the team, and creates or updates the opportunity. I also added a fallback branch for any call that doesn't match either time check, so no caller is left without a reply.

## Screenshots

![Missed Call Text-Back](screenshots/workflow.png)

## Files

GoHighLevel workflows can't be exported as a standalone file, so this build is documented with screenshots.

---

Built by Ian Kennedy Gabriel, IKG Digital. See the full portfolio at [ikgdigital.com](https://www.ikgdigital.com).
