# AI Prospect Intelligence Engine

An n8n automation that enriches inbound leads with real-time web intelligence and generates AI-powered pre-call sales briefs — delivered to the advisor's inbox before every consultation.

Built for service businesses with high-value sales pipelines (financial advisory, consulting, coaching).

---

## What it does

1. **Prospect submits a contact form** → webhook fires in n8n
2. **Tavily API enriches the lead** → searches LinkedIn, X, company site, news
3. **Gemini AI generates a sales brief** → 5-section pre-call brief tailored to the prospect
4. **Google Sheets logs the record** → full CRM pipeline with lead ID and status
5. **Gmail sends the brief to the advisor** → arrives before the call, formatted and ready

---

## The brief includes

- Who they are (background, business stage)
- Their likely pain points (3 bullets based on enrichment + form data)
- Recommended service tier
- Personalized talking points for the call (3 bullets)
- Watch-outs (objections or special handling)

---

## Graceful degradation — never fails

| Tier | Data found | Output |
|------|-----------|--------|
| 1 — Rich | LinkedIn + X + press | Full enriched brief |
| 2 — Partial | Website or one platform | Partial brief + form data |
| 3 — Form only | No public footprint | Brief from intake answers alone |

---

## ROI

| | Manual | Automated |
|--|--------|-----------|
| Research per consultation | 45 min | 90 sec |
| Monthly (20 consultations) | 15 hrs | 30 min |
| Value of 1 extra closed deal | — | $10K–$50K/yr |

---

## Tech stack

- **n8n** — workflow orchestration
- **Tavily API** — real-time web enrichment (LinkedIn, X, news)
- **Google Gemini 2.5 Flash** — AI brief generation
- **Google Sheets** — lead CRM and pipeline tracking
- **Gmail** — advisor notification

---

## Setup

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/ai-prospect-intelligence
cd ai-prospect-intelligence
```

### 2. Import the workflow
- Open your n8n instance
- Go to Workflows → Import from file
- Select `workflow/prospect-intelligence-engine.json`

### 3. Configure credentials
| Node | Credential needed |
|------|------------------|
| Tavily search | Tavily API key — [app.tavily.com](https://app.tavily.com) |
| Gemini brief | Google AI Studio key — [aistudio.google.com](https://aistudio.google.com) |
| Google Sheets | Google OAuth account |
| Gmail | Google OAuth account |

### 4. Set your values
In the workflow, update:
- Gemini node URL → replace with your API key
- Tavily node → replace with your API key  
- Gmail node → set advisor email address
- Google Sheets node → set your sheet URL

### 5. Activate and test
- Click **Execute workflow** in n8n
- Send a POST request to your webhook URL with the test payload below
- Check Gmail and Google Sheets for output

### Test payload
```json
{
  "full_name": "Jim Brown",
  "company_name": "Speed Auto Group",
  "email": "jim@speedauto.com",
  "location": "Austin, TX",
  "business_type": "Auto repair shop chain",
  "annual_revenue": "$1M-$2M",
  "biggest_challenge": "Too much money going to taxes, no clear financial strategy",
  "desired_outcome": "Get organized and plan for retirement",
  "how_heard": "Referral"
}
```

---

## Webhook payload schema

| Field | Type | Description |
|-------|------|-------------|
| full_name | string | Prospect's full name |
| company_name | string | Business name |
| email | string | Contact email |
| location | string | City, State |
| business_type | string | Type of business |
| annual_revenue | string | Revenue range |
| biggest_challenge | string | Primary pain point |
| desired_outcome | string | What they want from the call |
| how_heard | string | Lead source |

---

## License
MIT
