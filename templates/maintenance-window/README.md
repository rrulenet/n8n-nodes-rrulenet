# Send regional maintenance reminders and recovery emails with rrule.net and Brevo

Set one maintenance window for all your customers. Event Window schedules two
reminders per region at 09:00 local time, seven days and one day before the
window. At the planned end, n8n checks your service and sends a recovery email
through Brevo only when it receives the expected HTTP status.

## Import and preview

1. Install `@rrulenet/n8n-nodes-rrulenet` **0.2.0 or later** on self-hosted n8n.
   Follow the [community node installation guide](https://docs.n8n.io/integrations/community-nodes/installation-and-management/).
2. Import [maintenance-window.workflow.json](./maintenance-window.workflow.json)
   using **Import → From file** in a new workflow.
3. With the workflow unpublished, open the trigger menu next to **Execute** and
   select **Run manual preview**. Open **Show planned actions** to see four sample
   reminders and two simulated health outcomes. Preview requires no credentials.

The export was imported and its manual preview ran on n8n **2.48.8** with
`@rrulenet/n8n-nodes-rrulenet` **0.2.0**. The sample window spans the March 2027
clock change in Paris. Each reminder uses the calendar date of the start in its
own region. In New York the window starts on the previous local date.

## Configure live delivery

1. In **Schedule the maintenance window**, add an rrule.net API credential.
   Set **Window Start** and **Window End** to **Expression** and enter the
   timestamps as quoted ISO values with a UTC offset. For example, use
   `{{ '2027-03-28T00:30:00Z' }}` for the start. Expression mode preserves the
   offset required by Event Window when you edit a date in n8n.
   Choose a window far enough in the future that each configured reminder
   still has an upcoming occurrence. The production webhook must be reachable
   by rrule.net over public HTTPS.
2. In **Send emails with Brevo**, select a **Brevo** credential with a
   transactional API key. Use a verified sender.
3. Set these fields in **Configure notices**.

   | Field | Value |
   | --- | --- |
   | `service_name` | Customer-facing name used in the email subject and body. |
   | `sender_email` | Verified Brevo sender address. |
   | `regional_recipients` | Object mapping each audience ID to an array of email addresses. An empty array skips that audience. |
   | `health_url` | Service health endpoint reachable from n8n. |
   | `healthy_status` | Exact expected HTTP 2xx status, typically `200`. |
   | `brevo_sandbox` | Leave enabled for your first test. Brevo validates the requests without delivering mail. |
   | `enable_live_actions` | Enable after configuration. Until then, scheduled occurrences produce previews. |

4. Publish a test copy with Brevo sandbox enabled and a test recipient list.
   For a quick test, keep one audience and one reminder. Set the reminder's
   **Days Before** to zero and choose a local time between now and the start
   of the test window. Check for `sandbox-accepted` in the output of **Verify
   Brevo acceptance**. Then test delivery with your own mailbox and sandbox
   off before adding customer recipients. [Brevo sandbox behavior](https://developers.brevo.com/docs/using-sandbox-mode)

Reminder emails display the maintenance window in the recipient's time zone.
Audience metadata can include a `locale` field. The message text supports
French, Japanese, and English, which is the default. Edit **Build Brevo emails**
to change the copy. Recovery emails go to the combined recipient list, with
one email per address per occurrence.

## Recovery and retries

The planned end runs a fresh health check. An unexpected status, a redirect,
or an unreachable endpoint fails the execution before Brevo sends a recovery
email. After restoring service, redeliver the original end occurrence to the
production webhook to run a fresh check.

Every email request has a stable idempotency key based on the occurrence,
recipient, and sandbox setting. Brevo can skip a replay during its
[idempotency window](https://developers.brevo.com/changelog/2021/11/10). A replay
after that window can send another email.

## Workflow canvas

![The n8n workflow with the schedule and manual trigger on the left, Preview above, service health below, and Brevo delivery on the right](./workflow-canvas.png)
