# AI-Native CSM Toolkit

A working customer-success operating system built around [Browse AI](https://www.browse.ai) — robots and monitors inside the Browse AI workspace doing the watching, a thin orchestration layer (n8n, self-hosted) turning their events into **which-account-do-I-call-first** decisions.

Built by [Eli Agbodovie](https://www.linkedin.com/in/eli-agbodovie) as the day-one blueprint for an AI-native Customer Success role: agents on the operational layer, human time on judgment, relationships, and growth.

## Quick start (5 minutes, no coding)

1. Get an n8n instance — [n8n.cloud](https://n8n.io) free trial, or self-host with one command: `docker run -it --rm -p 5678:5678 n8nio/n8n`
2. In n8n: **Workflows → Import from File** — import each JSON from [`workflows/`](workflows/). That's it; they appear as visual flowcharts you can read node by node.
3. Replace `YOUR_NTFY_TOPIC` with a topic name of your choice and install the free [ntfy](https://ntfy.sh) app to receive alerts (or swap the last node for Slack/email).
4. In Browse AI: any robot → **Integrate → Webhooks** → paste the monitor-feed workflow's webhook URL.

If you'd rather just look: the [README below](#the-idea) and the diagram explain the whole system without running anything.

## The idea

Most CS functions are reactive: churn is discovered at the 11th hour, renewals get attention when the calendar forces it, and nobody hears about a data-quality issue until the customer is already angry. Every one of those failures is a **detection problem** — and detection is exactly what robots are good at.

```mermaid
flowchart LR
  subgraph BrowseAI["Browse AI workspace (the eyes)"]
    R1[Market watch robot<br/>Capterra category: our rating + competitors]
    R2[Account robots<br/>careers pages · news · job postings]
    M[Monitors<br/>scheduled runs + change detection]
    GS[Google Sheets sync<br/>live spreadsheet]
  end
  subgraph Orchestration["Orchestration layer (the reflexes)"]
    W1[Robot Monitor Feed<br/>webhook intake]
    W2[Account Signal Radar<br/>daily sweep + diff]
    W3[Cadence Engine<br/>touch tracking · 3-day call escalation]
    W4[Usage Signal Intake<br/>PostHog-ready · power-user detection]
  end
  subgraph Human["CSM (the judgment)"]
    D[Morning digest:<br/>who to call first, and why]
  end
  R1 --> M --> W1
  R2 --> M
  M --> GS
  W1 --> D
  W2 --> D
  W3 --> D
  W4 --> D
```

## What runs where

**Inside the Browse AI workspace** (robots + monitors + integrations, no code):
- A **market watch robot** on our software category (Capterra): our own rating and review count plus every competitor's, weekly monitor, syncing to a live Google Sheet. Rating drops and competitor moves surface before they show up in a renewal call.
- **Account signal robots** (careers pages, news pages, job postings): a team that's hiring for roles our product serves is an expansion signal; a leadership change is a churn signal — both visible months before usage data moves.
- **Webhooks integration** pushing robot events (task success, captured-data changed) to the orchestration layer.

**In this repo** (n8n workflow exports, import-ready):
| Workflow | What it does |
|---|---|
| [`workflows/robot-monitor-feed.json`](workflows/robot-monitor-feed.json) | Receives Browse AI webhook events, normalizes them, pushes phone alerts |
| [`workflows/account-signal-radar.json`](workflows/account-signal-radar.json) | Weekday-morning sweep: Reddit brand mentions + configurable account pages, hash-diffed against yesterday, "N signals" digest |
| [`workflows/csm-cadence-engine.json`](workflows/csm-cadence-engine.json) | The month-1-contact promise, encoded: tracks last touch per account, ranks urgency (R/Y/G), and escalates *email → 3-day no-reply → phone call* |
| [`workflows/csm-usage-signal-intake.json`](workflows/csm-usage-signal-intake.json) | PostHog-ready usage intake: R/Y/G by active-seats ratio, power-user detection, auto-drafted outreach invite |

**The account book** ([`account-book/csm-account-book-template.csv`](account-book/csm-account-book-template.csv)): one row per account — ARR, renewal date, last touch, urgency, robot targets (careers/news URLs), usage trend, power users, next action. Example rows use companies from Browse AI's public logo wall as stand-ins; day one, this becomes the Premium book.

## Day-one connectors (built empty, ready to fill)

The workflows are written for Browse AI's actual internal stack:
- **Attio (CRM):** the cadence engine's state syncs from Attio records — last touch, notes, phone numbers — replacing the manual log endpoint. Connector stub is in the workflow; add a workspace API key.
- **PostHog (usage):** the usage intake webhook accepts PostHog event exports as-is. Point a destination at it and the R/Y/G scoring and power-user detection light up.
- **Customer.io (lifecycle):** urgency transitions (GREEN→YELLOW→RED) are the natural trigger points for lifecycle campaigns.

## The methodology these encode

1. **Everyone gets contact in month one.** No account goes untouched; "never contacted" is permanent RED.
2. **90/60/30 renewal runway, but the usage conversation starts at 6 months** — by the time renewal emails go out, the usage problem is already solved.
3. **Churn is drift, not a decision.** Drift is detectable: usage slopes, quiet champions, career-page changes at the account. Instrument for it.
4. **Never sell into pain.** Signals route to a conversation, not a pitch. Expansion talk is earned after the account is healthy.
5. **Automate the operational layer, supervise the agents, spend human time on judgment** — the point of the whole system.

## Setup

1. Import the four JSON files into any n8n instance (self-hosted or cloud).
2. Replace `YOUR_NTFY_TOPIC` with your own [ntfy.sh](https://ntfy.sh) topic (or swap the notification nodes for Slack/email).
3. In Browse AI: robot → Integrate → Webhooks → point `taskFinishedSuccessfully` and `taskCapturedDataChanged` at the monitor-feed webhook URL.
4. Fill the account book, point the radar's target list at your accounts' pages, and add robots per account as coverage grows.

---

*No credentials, tokens, or customer data in this repo. Example accounts are public logo-wall companies used as configuration stand-ins.*
