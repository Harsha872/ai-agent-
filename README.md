# 💓 Heartbeat Agent

An AI-powered business digest that runs every 30 minutes and tells a non-technical founder exactly what needs attention — and what doesn't.

Built for Livo AI. No dashboards, no logs, no noise.

---

## What it does

Every 30 minutes, the agent:

1. **Pulls data** from Gmail, WhatsApp (Sinch), HubSpot CRM, and Notion — in parallel
2. **Scores every item** using a deterministic urgency formula: `impact × time_sensitivity × sentiment × client_priority`
3. **Sends items to Claude/GPT** for sentiment analysis, intent detection, summarization, and auto-draft replies
4. **Prints a clean digest** to the terminal — urgent at top, low at bottom
5. **Fires desktop notifications** for urgent items only

---

## Project structure

```
heartbeat-agent/
├── config/
│   └── index.js              # All config in one place — reads from .env
├── data/
│   └── mockData.js           # Realistic mock data for all 4 integrations
├── src/
│   ├── main.js               # Entry point — orchestrates the full pipeline
│   ├── ai/
│   │   ├── llmClient.js      # Unified LLM client (Anthropic + OpenAI)
│   │   ├── analyzer.js       # Sentiment, intent, summary, auto-draft
│   │   └── digestFormatter.js # Formats final output for terminal
│   ├── services/
│   │   ├── gmailService.js   # Gmail API (mock + real OAuth2)
│   │   ├── whatsappService.js # Sinch WhatsApp API (mock + real)
│   │   ├── crmService.js     # HubSpot CRM (mock + real)
│   │   └── taskService.js    # Notion tasks (mock + real)
│   ├── utils/
│   │   ├── dataCollector.js  # Parallel fetch + normalization
│   │   ├── urgencyScorer.js  # Core scoring algorithm
│   │   └── logger.js         # Colored terminal logger
│   └── notifications/
│       └── desktopNotifier.js # macOS/Windows/Linux notifications
├── .env.example              # All env vars documented
├── package.json
└── README.md
```

---

## Urgency scoring formula

```
urgency = (impact × 0.35) + (timeSensitivity × 0.30) + (sentiment × 0.15) + (clientPriority × 0.20)
```

Scaled to 0–10. Three tiers:

| Score | Tier   | Behavior                                      |
|-------|--------|-----------------------------------------------|
| 7–10  | URGENT | Desktop notification + top of digest          |
| 4–6.9 | MEDIUM | Included in digest, no notification           |
| 0–3.9 | LOW    | Single-line footnote only                     |

### Factor breakdown

**Impact (35%)** — derived from:
- Channel: WhatsApp from client > Gmail > internal
- Unanswered client email (>24h no reply)
- Task that blocks a client deliverable
- Deal marked at-risk in CRM
- Deal value (normalized to ₹5L baseline)
- Keyword signals: "urgent", "EOD", "contract", "board", "cancel", etc.

**Time sensitivity (30%)** — decays from 1.0 at <30 min to 0.15 at >24h. For tasks, uses deadline proximity instead.

**Sentiment (15%)** — from AI analysis. Negative sentiment increases urgency score. Alarming sentiment maxes this factor.

**Client priority (20%)** — from CRM tier:
- Tier 1 clients: 1.0 weight
- Tier 2 clients: 0.7 weight
- Tier 3 / unknown: 0.2–0.4 weight

---

## Quick start

### 1. Clone and install

```bash
git clone <repo>
cd heartbeat-agent
npm install
```

### 2. Set up environment

```bash
cp .env.example .env
```

Open `.env` and set at minimum:

```env
ANTHROPIC_API_KEY=sk-ant-your-key-here
LLM_PROVIDER=anthropic
FOUNDER_NAME=Sarah
COMPANY_NAME=Livo AI
```

Everything else defaults to mock mode — no other API keys needed to run.

### 3. Run once (test mode)

```bash
node src/main.js --once
```

### 4. Run with scheduler (every 30 minutes)

```bash
node src/main.js
```

### 5. Dev mode (auto-restart on file changes)

```bash
npm run dev
```

---

## Activating real integrations

Each integration is a single env var flip. No code changes.

### Gmail

```env
USE_REAL_GMAIL=true
GMAIL_CLIENT_ID=your_client_id
GMAIL_CLIENT_SECRET=your_client_secret
GMAIL_REFRESH_TOKEN=your_refresh_token
GMAIL_USER_EMAIL=founder@yourcompany.com
```

Get credentials: [Google Cloud Console](https://console.cloud.google.com) → APIs → Gmail API → OAuth2 credentials.
Get refresh token: Use [OAuth Playground](https://developers.google.com/oauthplayground) with `gmail.readonly` scope.

### WhatsApp (Sinch)

```env
USE_REAL_WHATSAPP=true
SINCH_SERVICE_PLAN_ID=your_plan_id
SINCH_API_TOKEN=your_token
SINCH_WHATSAPP_NUMBER=+91xxxxxxxxxx
```

### HubSpot CRM

```env
USE_REAL_HUBSPOT=true
HUBSPOT_API_KEY=your_private_app_token
```

Create a Private App in HubSpot with `crm.objects.deals.read` scope.

### Notion Tasks

```env
USE_REAL_NOTION=true
NOTION_API_KEY=secret_your_integration_token
NOTION_DATABASE_ID=your_database_id
```

---

## Switching LLM provider

```env
# Use Anthropic Claude (default)
LLM_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...
LLM_MODEL=claude-sonnet-4-20250514

# Switch to OpenAI GPT-4o — zero code change
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-...
```

---

## Sample output

```
╔══════════════════════════════════════════════════════════════╗
║  💓  HEARTBEAT DIGEST                                       ║
║  Wed, 25 Mar, 01:07 pm                                      ║
║  3 urgent · 4 medium · 2 low                                ║
╚══════════════════════════════════════════════════════════════╝

  🔴  URGENT — Needs your attention now
  ────────────────────────────────────────────────────────

  🔴  [8.8]  Vikram (InsureCo) says he'll pull the plug Friday if pipeline isn't fixed
        Why it matters: Active ₹2.4L project at risk of cancellation before weekend
        → Action: Call Vikram now, confirm Dev's fix goes live by Thursday night
        Source: Vikram Nanda (InsureCo) via WHATSAPP

        ✉  Draft reply:
        ┌──────────────────────────────────────────────────────
        │ Hi Vikram, absolutely understand the urgency. Our team
        │ has the fix in staging right now — targeting production
        │ by tonight. I'll personally confirm once it's live.
        │ Can we do a quick call at 5 PM to walk you through it?
        └──────────────────────────────────────────────────────

  🔴  [8.7]  PharmaLogix contract renewal due today — legal deadline at 6 PM
        Why it matters: ₹4.8L renewal lapses if unsigned today
        → Action: Send countersigned contract to Rajesh before 5:30 PM
        Source: PharmaLogix renewal task via NOTION

  🟡  MEDIUM — Keep an eye on these
  ────────────────────────────────────────────────────────

  🟡  [6.2]  GreenLeaf NGO loved the demo and wants to move forward
        Why it matters: Warm lead ready to discuss pricing — don't let it go cold
        → Action: Reply to Priya today, propose a call slot this week
        Source: Priya Nair via GMAIL

  🟢  2 low-priority item(s) — nothing urgent
        • AWS March bill is ₹1,847 — auto-charged April 1st
        • Website case studies update in progress

──────────────────────────────────────────────────────────────
  Next digest in 30 minutes. Stay focused. 🙌
──────────────────────────────────────────────────────────────
```

---

## Scaling to production

### Run as a background service (macOS)

Create `/Library/LaunchAgents/com.livoai.heartbeat.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "...">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.livoai.heartbeat</string>
  <key>ProgramArguments</key>
  <array>
    <string>/usr/local/bin/node</string>
    <string>/path/to/heartbeat-agent/src/main.js</string>
  </array>
  <key>StartInterval</key>
  <integer>1800</integer>
  <key>RunAtLoad</key>
  <true/>
  <key>StandardOutPath</key>
  <string>/tmp/heartbeat.log</string>
  <key>StandardErrorPath</key>
  <string>/tmp/heartbeat.err</string>
</dict>
</plist>
```

Load it: `launchctl load ~/Library/LaunchAgents/com.livoai.heartbeat.plist`

### Run on a server (PM2)

```bash
npm install -g pm2
pm2 start src/main.js --name heartbeat --cron "*/30 * * * *" --no-autorestart
pm2 save
pm2 startup
```

### Output to Slack or email instead of console

In `digestFormatter.js`, replace `console.log` with a Slack webhook POST or SendGrid email call. The formatter returns a string — wire it anywhere.

### Add more data sources

Each source follows the same pattern:
1. Create `src/services/newSourceService.js` with `fetchX()` function
2. Return array of normalized items with `{ id, source, timestamp, ... }`
3. Add to `dataCollector.js` in the `Promise.allSettled` block
4. Add mock data to `data/mockData.js`

### Persistent state (avoid re-alerting)

Add a lightweight SQLite or JSON file store to track which item IDs have already been surfaced. Check before scoring — skip already-seen items that haven't changed.

---

## Key design decisions

**Why deterministic scoring instead of ML?**
Easier to debug, explain to a client, and tune. When the founder asks "why did this appear as urgent?" — there's a clear answer.

**Why batch all items into one LLM call?**
Fewer API calls = lower cost + lower latency. One call for 10 items is always faster than 10 separate calls.

**Why `Promise.allSettled` instead of `Promise.all`?**
If Gmail is down, WhatsApp and CRM should still work. `allSettled` never throws — each source fails independently.

**Why cap digest at 6 urgent items max?**
Attention is a finite resource. If everything is urgent, nothing is. The cap forces the scoring to do real work.
