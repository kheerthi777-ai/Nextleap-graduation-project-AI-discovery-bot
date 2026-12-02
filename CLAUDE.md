# CLAUDE.md

Context for Claude sessions on this repo, including ones started from the Claude mobile app.

## Project

NextLeap PM Fellowship graduation project (Nov 2026). Role: PM on Urban Company's Consumer Growth team.

- **Metric:** % of customers who complete another booking within 90 days of a completed core-category booking (InstaHelp, redos, warranty claims and refunded bookings excluded).
- **Constraint:** no discounts, coupons, memberships, pricing changes, or changes to how professionals are paid or managed. Solutions work from the customer's side.
- **This repo:** Part 1, the **AI Discovery Engine**. It analyses public customer feedback to find why customers do or don't book again.
- **Deadline:** 13 Dec 2026, 3:59 PM IST.

## Where things live

- **Notion (main docs, roadmap, databases):** [NextLeap Grad Project](https://app.notion.com/p/422ac0e1f7f280998ed7f0449ebfecce)
  - Full brief: Assignment Brief subpage
  - Roadmap, Data Sources, Discovery Questions, Themes & Opportunities, User Interviews, Decisions & Updates: databases on the main page
  - AI Evidence Log subpage (a graded deliverable): Golden Set + AI Corrections databases
- **This repo:** code, n8n workflows, setup docs.

When work changes a decision or finishes a task, update the matching Notion database row (Decisions & Updates, Project Roadmap, Data Sources) as well as the repo.

## Decisions so far

| Decision | Choice |
|---|---|
| Workflow tool | n8n, self-hosted with Docker Compose |
| AI provider | Google Gemini API, free tier (Groq as backup). Claude and OpenAI APIs have no free tier. |
| First source | Google Play Store reviews |
| Reddit | Data API needs approval (Responsible Builder Policy), so it's sampled by hand. Do not scrape it. |

## Layout

```
docker-compose.yml               n8n + playstore-reviews service
services/playstore-reviews/      Node HTTP service: GET /reviews?appId=...&count=... (public review fields only)
workflows/                       exported n8n workflows (import via n8n UI)
  01-playstore-reviews-gemini.json   fetch → clean → batch → Gemini tags → CSVs in /data
docs/setup-n8n.md                setup guide
data/                            collector output CSVs (git-ignored)
```

## Rules

- Public, permitted sources only. Never scrape logged-in Urban Company pages or the app.
- Never commit API keys. Gemini key lives in an n8n Header Auth credential (`x-goog-api-key`).
- Don't collect personal data: reviewer names/avatars are dropped; interview notes never go through the Gemini free tier.
- After editing a workflow in n8n, export it back into `workflows/` (credentials stripped).
- The `jsCode` in workflow JSON is real JavaScript: run `node --check` on it after edits.

## Working from the cloud / phone

- Cloud sessions use the **Nextleap-graduation-project-AI-discovery-bot** environment. Its setup script installs the reviews service's npm packages, and its network allows `play.google.com`.
- n8n itself runs on the user's own machine or server, not in cloud sessions. From a cloud session you can edit workflows, docs and code, push them, and update Notion. The user then re-imports changed workflows into their n8n.
