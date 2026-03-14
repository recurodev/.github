# Recuro                                                                                                                                                                                                    
                                                                                                                                                                                                            
**Recuro** is a hosted HTTP job scheduler for developers who need reliable, observable background work — without babysitting a server.                                                                      
                                                                                                                                                                                                            
## The problem with cron                                                                                                                                                                                    
                                                                                                                                                                                                            
Self-hosted cron jobs fail silently. Your job stops running on a Saturday. Your users notice on Monday. You find out when someone files a bug report. Even when it works, you have no answers to the simplest questions: Did it run? What did it return? When was the last success?

Setting one up isn't simple either — SSH into a server, edit a crontab, fight PATH variables and timezone mismatches, redeploy. All that just to call a URL on a schedule.

## What Recuro does

Point Recuro at any URL. Set a cron expression — or trigger via API. Recuro runs it, logs every execution, retries on failure, and alerts you when something breaks.

There's nothing to install or maintain. Just an API and a dashboard.

## Core features

**Cron schedules** — Use any standard cron expression to run recurring HTTP calls. Every execution is logged: timing, status code, response body, and latency.

**On-demand jobs** — `POST` to `/api/jobs` from your code to trigger any URL immediately or with a delay. Webhooks, callbacks, background work — all covered. Queues group related jobs and carry shared retry/alert settings.

**Automatic retries** — Configure retry count and delay per queue. Failed calls are retried automatically so transient errors never become permanent data loss.

**Failure alerts** — Set a consecutive failure threshold. Get alerted when it trips, and notified again when things recover. No more silent failures over a weekend.

**Execution history** — Every run is logged with status code, response, latency, and retry count. A full audit trail so you always know what happened and when.

**Teams** — Invite teammates with admin or member roles. Shared crons, queues, and dashboards with no friction.

## How it works

Scheduling a job takes one API call:

```bash
curl -X POST https://app.recurohq.com/api/jobs \
  -H "Authorization: Bearer $API_TOKEN" \
  -d '{
    "queue": "emails",
    "url": "https://api.yourapp.com/send",
    "payload": { "to": "user@example.com" }
  }'
```

Recuro picks it up, executes it at the right time, and logs the result. If it fails, it retries according to your queue settings. If it keeps failing, it alerts you.

## Who it's for

Recuro is for developers who want reliable scheduled HTTP jobs without the operational overhead. Whether you're triggering report generation, sending transactional emails, syncing data, or running cleanup tasks — if it can be expressed as an HTTP call on a schedule, Recuro handles it.

---

*Recuro is currently in early access. Visit [RecuroHQ.Com](https://recurohq.com) to join the waitlist.*
