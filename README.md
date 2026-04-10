# Gratitude Notes

A full-stack serverless web app for sharing daily gratitude notes. Built as a personal project, now used daily by real users.

**Live app:** [gratitude-on.vercel.app](https://gratitude-on.vercel.app)

---

## What It Does

- Write one gratitude note per day on a shared board
- Daily email reminders at your chosen time and timezone
- Google OAuth sign-in
- Mobile-first responsive design (PWA-ready)
- Notes auto-archive nightly via scheduled workflows

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React + TypeScript, Vite, Tailwind CSS |
| **Auth** | Google OAuth 2.0, JWT sessions |
| **API** | AWS API Gateway (REST) + Lambda (Python 3.13) |
| **Database** | Amazon DynamoDB (single-table design) |
| **Email** | Amazon SES (custom domain with SPF/DKIM/DMARC) |
| **Scheduling** | Amazon EventBridge Scheduler (per-user cron) |
| **Orchestration** | AWS Step Functions (nightly archive pipeline) |
| **Infrastructure** | AWS SAM (CloudFormation), Infrastructure as Code |
| **Hosting** | Vercel (frontend), AWS (backend) |
| **DNS** | Cloudflare |

## Architecture

```
Browser (React SPA)
    |
    v
Vercel (static hosting)
    |
    v
API Gateway (REST)
    |
    +---> Lambda: Auth (Google OAuth -> JWT)
    +---> Lambda: CRUD Notes (DynamoDB)
    +---> Lambda: User Preferences
    +---> Lambda: Feedback (Airtable)
    |
EventBridge Scheduler
    +---> Lambda: Send Email Reminder (SES) -- per-user schedule
    |
Step Functions
    +---> Nightly Archive Pipeline (delete + record events)
```

## Key Technical Decisions

**Per-user EventBridge schedules** -- Each user gets their own cron schedule in EventBridge Scheduler when they set a reminder time. This avoids polling and scales to thousands of users without a central scheduler.

**Email-first reminders** -- Started with web push notifications, switched to email via SES for reliability. Push notifications require browser permission, don't work consistently across platforms, and users ignore them. Emails have near-100% delivery with proper DNS authentication.

**Single-table DynamoDB** -- All entities (users, notes, subscriptions) share one table with composite keys. Keeps costs at zero for low traffic and simplifies the SAM template.

**Nightly Step Functions pipeline** -- Notes auto-archive at 23:00 in the user's timezone. Step Functions orchestrates the delete + event recording so partial failures don't lose data.

**JWT in sessionStorage** -- Tokens live only for the browser session. No refresh tokens, no persistent login. Simple and secure for a low-stakes app.

## What I Learned

- AWS SAM deployment gotchas (Lambda ARN suffixes, dependency bundling, parameter override persistence)
- SES domain authentication (SPF/DKIM/DMARC) and the journey from sandbox to production
- Building accessible mobile UIs (WCAG AA touch targets, responsive typography)
- Debugging production issues with CloudWatch Logs across 13+ Lambda functions
- The gap between "works locally" and "works for real users"

## Status

This is a live product with active users. The source code is in a private repository.

---

*Built by [Leon Rudnitsky](https://github.com/Leon-Rud)*
