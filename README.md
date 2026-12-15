# nahalabs-bookings-reminders

Manual emergency/test runner for the production NahaLabs Bookings reminder
and email-outbox endpoints.

Scheduled execution is handled by the Cloudflare Cron Worker in
[Naha1981/nahalabs-bookings](https://github.com/Naha1981/nahalabs-bookings/tree/main/reminder-worker).
This repository deliberately has no GitHub Actions schedule, so it cannot
duplicate scheduled reminder delivery or target the old preview project.

To run the workflow manually, configure the GitHub Actions secret
`REMINDER_CRON_KEY` to the same value as the production Pages secret, then use
Actions → reminder-sweep → Run workflow. It calls the production endpoints
using POST + a Bearer token.
